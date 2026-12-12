# HiddenCat (DockerLabs) — Writeup

Dificultad: fácil

Esta máquina es el típico caso de estudio donde un componente olvidado, en este caso el protocolo AJP, te abre la puerta de par en par. Apache Tomcat suele ser un dolor de cabeza si no lo mantienes al día, y aquí HiddenCat nos recuerda por qué dejar servicios secundarios corriendo sin necesidad es invitar a alguien a entrar hasta la cocina.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

El ataque sigue el camino clásico de enumerar servicios, explotar una vulnerabilidad conocida en el protocolo AJP para extraer credenciales y terminar escalando privilegios aprovechando un binario con permisos especiales. Es una cadena de errores de configuración bastante común que se resuelve rápido si sabes dónde mirar.

---

## Paso 0: desplegar el laboratorio

```bash
unzip hiddencat.zip
sudo bash auto_deploy.sh hiddencat.tar
```

---

## Paso 1: escaneo de puertos

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

El escaneo nos devuelve tres puertos interesantes: el 22 para SSH, el 8080 que es el estándar de Tomcat, y el 8009 donde corre AJP13. Lo que más me mosquea aquí es precisamente el puerto 8009, porque mucha gente se olvida de que ese protocolo suele ser un coladero si no está bien configurado.

---

## Paso 2: explotación de Ghostcat

Sabemos que Tomcat 9.0.30 es vulnerable a Ghostcat (CVE-2020-1938). Usamos un exploit sencillo para leer archivos del sistema a través del conector AJP. Apuntamos al archivo de configuración o a cualquier rastro que nos dé un nombre de usuario. Al leer los archivos, damos con el usuario Jerry.

```bash
python3 ajp_exploit.py 172.17.0.2 -p 8009 -f WEB-INF/web.xml
```

---

## Paso 3: acceso SSH

Ya tenemos un nombre de usuario, así que toca tirar de fuerza bruta. No hay mucho misterio aquí, es ir a lo directo con Hydra y el rockyou. Después de unos minutos probando combinaciones, la contraseña aparece: chocolate.

```bash
hydra -l jerry -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2
ssh jerry@172.17.0.2
```

---

## Paso 4: escalada de privilegios

Una vez dentro, el comando de rigor es buscar archivos con el bit SUID activo para ver qué privilegios podemos robar. Resulta que `/usr/bin/python3.7` tiene permisos especiales. Es un regalo. Usamos GTFOBins para ejecutar un comando de shell y saltar a root en un segundo.

```bash
find / -perm -u=s -type f 2>/dev/null
/usr/bin/python3.7 -c 'import os; os.execl("/bin/sh", "sh", "-p")'
```

---

## Conclusión

La lección aquí es clara: desactiva lo que no uses. El protocolo AJP ni siquiera debería estar expuesto si no estás haciendo un balanceo de carga específico entre Apache y Tomcat. Si los desarrolladores o administradores se hubieran tomado la molestia de cerrar ese puerto o actualizar la versión de Tomcat, esta máquina habría sido una pérdida de tiempo total para un atacante.

Lo curioso es que, incluso en entornos modernos, sigues encontrando gente que deja estos servicios por defecto. Siempre digo que la mejor seguridad es no tener activado lo que no necesitas, pero parece que la pereza de configurar las cosas bien gana demasiadas veces.

---

Basado en el writeup de FranOvj: https://github.com/francisco-ovejero/Dockerlabs_Writeups/blob/main/easy/hiddencat.md
