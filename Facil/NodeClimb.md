# NodeClimb (DockerLabs) — Writeup

Dificultad: fácil

Esta máquina nos mete de lleno en el mundo de DockerLabs, una de esas que te curten la piel poco a poco. Aquí vamos a jugar con servicios que todos hemos visto mil veces, pero con ese giro que te hace sudar la gota gorda para encontrar la puerta de atrás. Preparad el café, que esto tiene miga.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

Empezaremos con un escaneo para ver qué hay abierto en la máquina. Luego, vamos a probar suerte con el FTP anónimo a ver si hay algo interesante. Si encontramos un archivo con clave, usaremos fuerza bruta para sacarla. Una vez dentro, buscaremos alguna forma de escalar privilegios, probablemente mirando qué podemos ejecutar con `sudo`.

---

## Paso 0: desplegar el laboratorio

Aquí no hay mucha ciencia, es lo típico para levantar estas máquinas. Si no tienes el `wargame.zip`, te tocará buscarlo, pero una vez lo tengas, esto es pan comido.

```bash
unzip wargame.zip
sudo bash auto_deploy.sh wargame.tar
```

---

## Paso 1: escaneo de puertos

Lo primero es ver qué nos encontramos. Con Nmap, a ver qué servicios están dando la cara y en qué puertos.

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

Esto nos dirá qué tenemos que atacar. En este caso, vemos que el FTP (puerto 21) y el SSH (puerto 22) están abiertos. El FTP anónimo suele ser un buen punto de partida, a ver si hay suerte y nos dejan algo por ahí.

---

## Paso 2: acceso inicial vía FTP

Con el FTP abierto y el acceso anónimo activado, vamos a ver qué nos regalan.

```bash
ftp 172.17.0.2
# user: anonymous
# password: (leave empty)
ls
get secretitopicaron.zip
```

Nos descargamos ese `secretitopicaron.zip`. Tiene pinta de ser un archivo con algo importante dentro, pero claro, está protegido.

---

## Paso 3: cracking de la contraseña ZIP

Para sacar la contraseña del zip, vamos a usar `zip2john` para obtener un hash y luego `john` con un diccionario potente como el `rockyou.txt`. Si no lo tienes, búscalo, es el clásico.

```bash
zip2john secretitopicaron.zip > secret.hash
john --wordlist=/usr/share/wordlists/rockyou.txt secret.hash
```

Esto, si todo va bien, nos soltará la contraseña. Una vez la tengamos, desempaquetamos y buscamos credenciales.

```bash
unzip secretitopicaron.zip
# O si ya sabes la contraseña y no quieres que te la pida:
# unzip -P <contraseña_obtenida> secretitopicaron.zip
cat password.txt
```

Ahí dentro deberíamos encontrar un usuario y una contraseña. Ahora toca probar suerte con SSH.

---

## Paso 4: acceso SSH

Con las credenciales que sacamos del `password.txt`, entramos por SSH.

```bash
ssh mario@172.17.0.2
# Poner la contraseña que encontramos
```

Ya estamos dentro como el usuario `mario`. Ahora la cosa se pone interesante: ¿cómo subimos de nivel?

---

## Paso 5: escalada de privilegios

Lo primero es mirar qué podemos ejecutar como root con `sudo`.

```bash
sudo -l
```

Nos dice que podemos ejecutar `/usr/bin/node` como root sobre un archivo llamado `script.js` en nuestro home. Y lo mejor es que tenemos permisos de escritura sobre ese script. Esto es una invitación directa a inyectar código.

Vamos a modificar ese `script.js` para que, al ejecutarlo con `sudo`, nos dé una shell de root.

```bash
echo 'require("child_process").spawn("sudo", ["-i"], {stdio: [0, 1, 2]})' > script.js
sudo node script.js
```

Esto es lo más bonito. Ejecutamos Node como root sobre nuestro script modificado, y ¡voilà! Tenemos una consola de root.

---

## Conclusión

Esta máquina es un ejemplo perfecto de cómo un servicio aparentemente simple como el FTP anónimo puede ser el primer peldaño para entrar. La clave está en no pasar por alto nada y saber usar las herramientas adecuadas, como `zip2john` y `john`. Una vez dentro, el `sudo -l` es tu mejor amigo. Si ves que puedes ejecutar un binario como root sobre un archivo que controlas, estás a un paso de conseguirlo todo. Estas máquinas te enseñan que la enumeración es el 80% del trabajo, y la explotación es solo la guinda del pastel.

---

Basado en el writeup de IHATEFW: https://github.com/IHATEFW/Writeups/blob/main/DockerLabs-Facil/NodeClimb.md
