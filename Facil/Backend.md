# Backend (DockerLabs) — Writeup

Dificultad: fácil

Esta máquina es el típico ejemplo de por qué guardar contraseñas en texto plano en la base de datos es una negligencia de primero de carrera. Un formulario de login básico con una inyección SQL y un par de binarios mal configurados con SUID son todo lo que necesitas para tomar el control total del sistema.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

El ataque sigue el camino clásico: explotar una vulnerabilidad de inyección SQL en el panel web para obtener credenciales, entrar vía SSH y abusar de permisos SUID mal gestionados para escalar a root. Es un ejercicio bastante directo para calentar motores.

---

## Paso 0: desplegar el laboratorio

```bash
unzip backend.zip
sudo bash auto_deploy.sh backend.tar
```

---

## Paso 1: escaneo de puertos

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

El escaneo devuelve los puertos 22 (SSH) y 80 (Apache). Nada fuera de lo común, así que el siguiente paso lógico es mirar qué se cuece en la web para buscar ese formulario de login.

---

## Paso 2: explotación de la inyección SQL

Al probar el formulario de login, queda claro que no hay ningún tipo de filtrado. Tirar de sqlmap es lo más rápido para no perder tiempo, dejando que la herramienta se encargue de volcar la tabla de usuarios.

```bash
sqlmap -u "http://172.17.0.2/login.php" --forms --dump -D web -T usuarios
```

Tras extraer las credenciales, obtenemos un usuario llamado pepe y su contraseña en texto plano. Con esto, el acceso por SSH está servido.

```bash
ssh pepe@172.17.0.2
```

---

## Paso 3: escalada de privilegios

Una vez dentro, lo primero que miro siempre son los permisos SUID para ver si el administrador se dejó alguna puerta abierta.

```bash
find / -perm -4000 2>/dev/null
```

Aparecen `ls` y `grep` con permisos especiales. Es gracioso porque con `ls` puedes ver el contenido de carpetas restringidas como `/root`, y con `grep` puedes leer el contenido de cualquier archivo, incluso si no tienes permisos normales. Localizo un archivo sospechoso en `/root/pass.hash` y lo leo.

```bash
/usr/bin/grep "" /root/pass.hash
```

El hash cae rápido en una sesión de John the Ripper en mi máquina. Una vez descifrado, solo queda usar el comando su para saltar al usuario root.

```bash
su root
```

---

## Conclusión

La lección aquí es básica pero vital: nunca, bajo ninguna circunstancia, guardes contraseñas en texto plano. Si alguien llega a la base de datos, has entregado las llaves del reino. Además, poner permisos SUID a binarios como grep o ls es básicamente invitar a cualquiera a que te robe el sistema; si no necesitas esos permisos, quítalos. Al final, los errores de configuración son los que más vidas te cuestan en un entorno real.

---

Basado en el writeup de noneofyour: https://github.com/setyanoegraha/dockerlabs-writeups/blob/main/backend/backend.md
