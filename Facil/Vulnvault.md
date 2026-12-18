# Vulnvault (DockerLabs) — Writeup

Dificultad: fácil

Esta máquina es el típico escenario donde te confías al ver que todo parece estar en su sitio, pero basta con mirar un poco debajo de la alfombra para encontrar el desastre. Es un ejercicio clásico de web a sistema, ideal para calentar motores sin volverte loco buscando vulnerabilidades de día cero.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

El ataque empieza buscando puntos de entrada en el servidor web, donde una inyección de comandos nos da acceso al sistema como un usuario con privilegios limitados. Una vez dentro, la clave está en mirar qué tareas hace root de fondo para terminar escalando privilegios aprovechando un script mal configurado.

---

## Paso 0: desplegar el laboratorio

```bash
unzip vulnvault.zip
sudo bash auto_deploy.sh vulnvault.tar
```

---

## Paso 1: escaneo de puertos

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

El escaneo devuelve solo dos puertos abiertos: el 22 para SSH y el 80 para un servidor Apache. Es lo justo y necesario para trabajar. No hay servicios extraños escondidos, así que vamos directos a lo que hay en la web.

---

## Paso 2: inyección de comandos y acceso inicial

Entro en la web y encuentro un formulario para generar reportes. Al probar entradas maliciosas, veo que el servidor procesa los comandos que le paso sin filtrar nada. Es un regalo. Mi objetivo es robar la clave privada del usuario samara para entrar por SSH y trabajar más cómodo.

```bash
cat /home/samara/.ssh/id_rsa
```

Copio la clave, le doy los permisos necesarios con chmod 600 y entro en la máquina como samara. Ya estamos dentro, ahora toca ver cómo subir de nivel.

---

## Paso 3: escalada de privilegios

Nada más entrar, me pongo a mirar procesos y tareas programadas. Lo que más me mosquea es un script en `/usr/local/bin/echo.sh` que se ejecuta cada poco tiempo. Compruebo los permisos y resulta que cualquiera puede escribir en él. Esto es básicamente una invitación a escalar privilegios.

```bash
echo "chmod +s /bin/bash" >> /usr/local/bin/echo.sh
```

Espero unos segundos a que el cron haga su trabajo y ejecute el script como root. Ahora que `/bin/bash` tiene el bit SUID activo, solo me queda invocarlo para tener privilegios totales.

```bash
/bin/bash -p
```

---

## Conclusión

Esta máquina es un recordatorio de que por mucho que asegures una aplicación web, si luego dejas scripts en el sistema con permisos de escritura para usuarios sin privilegios, estás muerto. La seguridad no sirve de nada si el administrador olvida vigilar quién puede tocar qué en las carpetas de sistema.

Al final, todo se resume en ser metódico. Enumerar procesos y buscar tareas automatizadas suele darte la llave de la ciudad en entornos tan sencillos como este. Si ves un script ejecutado por root que puedes editar, ya has ganado.

---

Basado en el writeup de noneofyour: https://github.com/setyanoegraha/dockerlabs-writeups/blob/main/vulnvault/vulnvault.md
