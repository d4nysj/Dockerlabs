# Reflection (DockerLabs) — Writeup

Dificultad: fácil

Reflection es una de esas máquinas diseñadas para que dejes de lado las herramientas automáticas un segundo y te pongas a trastear con el código que tienes delante. Es un reto curioso porque mezcla un poco de web, algo de lógica de pentesting tradicional y un escalado de privilegios que es un clásico absoluto. Si te gusta sentir que vas desbloqueando el camino paso a paso, esta te va a entretener.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

El ataque empieza dándole cariño al servicio web para extraer credenciales mediante XSS. Una vez dentro por SSH, el camino hacia root se despeja rápidamente gracias a un binario con permisos SUID mal configurado que nos deja escalar sin complicaciones.

---

## Paso 0: desplegar el laboratorio

```bash
unzip reflection.zip
sudo bash auto_deploy.sh reflection.tar
```

---

## Paso 1: escaneo de puertos

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

El escaneo devuelve lo básico: el puerto 22 para SSH y el 80 para el servidor web. Nada raro aquí, así que el plan es entrarle por el navegador y ver qué esconde esa web.

---

## Paso 2: enumeración web y XSS

Al entrar en la web, te encuentras con varios formularios. La clave aquí es que la aplicación es un campo de pruebas para XSS. No es el típico ataque de robar cookies de sesión, sino de ir resolviendo los retos de inyección que propone el sitio para que la lógica de la página nos suelte la información. Tras completar los cuatro ejercicios de XSS que se piden, la web habilita un botón. Al pulsarlo, el sistema nos regala las credenciales del usuario balu.

---

## Paso 3: acceso SSH

Con el usuario y la contraseña en el bolsillo, toca entrar al sistema.

```bash
ssh balu@172.17.0.2
```

Ya dentro, me da por mirar qué privilegios tengo. Ejecuto un `find` rápido para ver qué binarios tienen el bit SUID activado, que es lo primero que miro siempre para no perder el tiempo.

```bash
find / -perm -u=s -type f 2>/dev/null
```

Aparece `/usr/bin/env` con permisos SUID. Esto es un regalo.

---

## Paso 4: escalada de privilegios

Cuando ves `env` con SUID, el movimiento es de libro. Como el binario corre con privilegios de root, podemos forzarlo a ejecutar una shell manteniendo esa identidad.

```bash
/usr/bin/env /bin/bash -p
```

Ya eres root, pero para dejarlo fino y no depender de sesiones raras, lo mejor es editar el archivo `/etc/passwd`. Añadí un usuario nuevo con UID 0, que es lo que identifica al superusuario, y luego simplemente hice un `su` para entrar como ese usuario. Así te aseguras el acceso total sin que se cierre la sesión a la mínima.

---

## Conclusión

Esta máquina es un recordatorio de por qué no deberías dejar binarios con permisos SUID si no es estrictamente necesario, especialmente binarios como env, que te abren la puerta a ejecutar cualquier cosa con privilegios de administrador. A veces nos obsesionamos con exploits de kernel super complejos y luego te encuentras con un fallo de configuración de primero de seguridad.

Lo que más me gusta de estas máquinas es que te obligan a entender la base. Si te saltas el paso de buscar permisos SUID, puedes estar dando vueltas horas. Mantén la cabeza fría, enumera bien y no te compliques si la solución está delante de tus narices.

---

Basado en el writeup de dani_kl: https://github.com/Dani-klnx/Writeups/blob/main/reflection.md
