# Injection (DockerLabs) — Writeup

Dificultad: fácil

Esta es la típica máquina de laboratorio que te recuerda por qué las inyecciones SQL siguen siendo un problema real aunque hablemos de ellas desde hace veinte años. Entras, pruebas lo básico, te salta la seguridad y te das cuenta de que el desarrollador se olvidó de lo más fundamental. Es el escenario perfecto para soltar los nervios si estás empezando.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

El ataque es directo: primero localizamos el servicio web vulnerable, evadimos la pantalla de login mediante una inyección SQL clásica para sacar las credenciales de un usuario y, finalmente, aprovechamos un mal ajuste en los permisos del sistema para escalar privilegios hasta ser root.

---

## Paso 0: desplegar el laboratorio

```bash
unzip injection.zip
sudo bash auto_deploy.sh injection.tar
```

---

## Paso 1: escaneo de puertos

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

El escaneo devuelve tres puertos abiertos: 22 (SSH), 80 (HTTP) y 3306 (MySQL). El puerto 80 es nuestra puerta de entrada lógica porque siempre es más fácil intentar romper un formulario web que ponerse a pelear con un servicio de base de datos directamente o un SSH sin credenciales.

---

## Paso 2: acceso inicial vía SQLi

Al entrar en la web, veo un login básico. Lanzo un `' or 1=1-- -` en el campo de usuario y la contraseña. Es el payload de toda la vida, pero es que funciona. Me deja entrar y, de paso, me muestra las credenciales del usuario dylan. Ahora ya tengo un usuario y una clave para entrar por SSH.

```bash
ssh dylan@172.17.0.2
```

---

## Paso 3: escalada de privilegios

Ya dentro, toca mirar qué puedo hacer. Lo primero que hago siempre es buscar archivos con permisos SUID, porque si el administrador ha configurado mal algún binario, es casi como si te dejara las llaves de la casa puestas en la puerta.

```bash
find / -perm -4000 2>/dev/null
```

Veo que `/usr/bin/env` tiene el bit SUID activo. Esto es un regalo. Como este binario sirve para ejecutar programas en entornos modificados, puedo usarlo para llamar a una shell manteniendo los permisos de root. Ejecuto el comando y listo, ya soy usuario con privilegios totales.

```bash
/usr/bin/env /bin/sh -p
```

---

## Conclusión

La lección aquí es que no hace falta complicarse la vida con exploits oscuros. El 90% de las veces, el problema es que el código no sanitiza las entradas del usuario o que el administrador de sistemas dejó un binario SUID que no debería estar ahí.

Si eres desarrollador, usa sentencias preparadas y olvídate de concatenar strings en las queries. Y si eres administrador, revisa bien qué archivos tienen el bit SUID activado, porque es la forma más rápida de que alguien pase de ser un usuario sin privilegios a ser el dueño del servidor en cuestión de segundos. A mí lo que más me mosquea de estas máquinas es lo fácil que es cometer errores tan básicos, pero bueno, para eso estamos aquí.

---

Basado en el writeup de javierbautistadev: https://github.com/javierbautistadev/Maquinas-realizadas-Ciberseguridad/blob/main/DockersLabs/Injection.md
