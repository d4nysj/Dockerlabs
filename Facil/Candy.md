# Candy (DockerLabs) — Writeup

Dificultad: fácil

Entrar en esta máquina es como encontrarse una caja de bombones abierta en medio de la oficina. A veces te dejas llevar por la complejidad y te olvidas de lo más básico, que es mirar dónde nadie más quiere mirar. Aquí no hay que buscar exploits de día cero ni virguerías, solo ser metódico y tener un poco de sentido común al explorar el sistema.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

El ataque sigue un camino bastante lógico: primero toca exponer las credenciales que alguien dejó olvidadas donde no debía. Con acceso al panel de control, inyectamos código para tomar el control como servidor web, buscamos algún backup que contenga pistas sobre otros usuarios y terminamos aprovechando una configuración absurda de permisos de superusuario.

---

## Paso 0: desplegar el laboratorio

```bash
unzip candy.zip
sudo bash auto_deploy.sh candy.tar
```

---

## Paso 1: escaneo de puertos

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

El escaneo solo devuelve el puerto 80 abierto. Es un servidor Apache, así que la superficie de ataque es mínima. Si esto fuera un entorno real, te pondrías nervioso, pero en estos laboratorios suele significar que la vulnerabilidad está a la vista si sabes buscar.

---

## Paso 2: acceso inicial

Lo primero es mirar el `robots.txt`, porque es el sitio clásico donde los desarrolladores dejan notas o rutas ocultas que creen que nadie va a leer. Efectivamente, ahí están las credenciales del panel de Joomla. Con `admin:sanluis12345` entro al panel sin despeinarme.

Una vez dentro, el editor de plantillas de Joomla es mi mejor amigo. Si puedo editar un archivo `.php` del tema, puedo meter una shell inversa. Cambio el contenido de un archivo existente por una web shell básica y navego hasta ella desde el navegador. Ya estoy dentro como `www-data`.

```bash
# Después de subir la shell al servidor, lanzamos conexión hacia nuestra máquina
nc -lvnp 4444
```

---

## Paso 3: escalada a usuario

Ya dentro del sistema, me pongo a rebuscar. Me llaman la atención los directorios poco comunes en la raíz. En `/var/backups/hidden/` encuentro un archivo llamado `otro_caramelo.txt`. Dentro está la contraseña de `luisillo`. Cambio de usuario y respiro un poco más tranquilo, ya no soy un usuario de sistema limitado.

```bash
su luisillo
# Introduzco la contraseña encontrada
```

---

## Paso 4: escalada a root

Ahora toca buscar cómo subir a root. Reviso los privilegios del usuario con `sudo -l` y veo algo que me hace sonreír: puedo ejecutar `/bin/dd` como sudo. `dd` es una herramienta para copiar datos a bajo nivel. Si puedo usar `dd` con privilegios, puedo sobrescribir el `/etc/passwd` para añadir mi propio usuario sin contraseña.

```bash
# Creo un hash de contraseña sencillo
openssl passwd -1 -salt hack 1234

# Uso dd para añadir el usuario al final del archivo /etc/passwd
echo 'hack:$1$hack$o8lD8i7743l78j56e0.o0/:0:0:root:/root:/bin/bash' | sudo /bin/dd of=/etc/passwd oflag=append conv=notrunc
su hack
```

---

## Conclusión

La lección aquí es sencilla: no importa cuánto esfuerzo pongas en securizar una aplicación web si dejas credenciales en archivos de texto plano o si permites que un usuario normal manipule archivos críticos del sistema usando herramientas de administración.

Lo que más me mosquea de esta máquina es lo fácil que es ignorar archivos de backup por pura pereza. Si no revisas hasta la última carpeta oculta del servidor, te estás perdiendo la mitad de la película. No te fíes de las configuraciones por defecto, porque a veces el problema no es el software, sino la pereza de quien lo configuró.

---

Basado en el writeup de Adrirg86: https://github.com/adrirg86/DockerLabs/blob/main/MaquinasE/CandyAdri.md
