# Extraviado (DockerLabs) — Writeup

Dificultad: fácil

Esta máquina es el típico ejemplo de cómo no dejar migas de pan por el camino. A veces nos obsesionamos con exploits complejos y herramientas de la NASA cuando la respuesta está delante de nuestras narices, literalmente escondida en el código fuente o en archivos de texto que nadie se molesta en ocultar bien. Es una lección básica de enumeración que te recuerda que, en esto del hacking, la curiosidad mata al gato pero también te da acceso a root.

IP de laboratorio: `172.17.0.2`

---

## Planteamiento

El ataque sigue una ruta lineal: primero identificamos qué hay abierto en la red para luego saltar a la web. Una vez dentro de la máquina mediante credenciales encontradas en el código fuente, toca rebuscar por el sistema de archivos para escalar privilegios pasando por un usuario intermedio y resolviendo un acertijo bastante absurdo para llegar a root.

---

## Paso 0: desplegar el laboratorio

```bash
unzip extraviado.zip
sudo bash auto_deploy.sh extraviado.tar
```

---

## Paso 1: escaneo de puertos

```bash
sudo nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 172.17.0.2
```

El escaneo devuelve lo básico: el puerto 22 para SSH y el 80 donde corre Apache. Nada raro, es el escenario clásico de una máquina de iniciación. Lo que más me mosquea siempre es ver un servidor web limpio, así que ahí es donde pongo el foco primero.

---

## Paso 2: acceso inicial

Entro en la web y veo la página por defecto de Apache. Lo primero que hago, por pura deformación profesional, es mirar el código fuente. Ahí, entre el HTML, aparece una cadena en base64 que canta demasiado.

```bash
echo "ZGFuielaOmZvY2Fyb2ph" | base64 -d
```

Resultado: daniela:focaroja. Pruebo estas credenciales por SSH y entro a la primera. Ya estamos dentro.

---

## Paso 3: escalada a diego

Dentro de la carpeta de daniela hay un directorio oculto llamado .secreto. Dentro, otro archivo base64 que parece estar esperando a que alguien lo descifre.

```bash
cat .secreto/archivo
echo "YmFsbGVuYW5lZ3Jh" | base64 -d
```

Es ballenanegra. Cambio de usuario a diego usando `su diego` y la contraseña obtenida. Ya tengo acceso al siguiente nivel.

---

## Paso 4: hacia root

Como diego, me pongo a investigar directorios ocultos. En `~/.local/share/` encuentro un archivo que contiene un acertijo sobre un oso de color azul. Es un poco ridículo, pero probando con 'osoazul' como contraseña al ejecutar `su root`, el sistema me deja pasar sin rechistar. Ya soy el dueño de la máquina.

```bash
su root
# contraseña: osoazul
```

---

## Conclusión

Lo que saco de esta máquina es que el almacenamiento de credenciales en texto plano o codificadas en base64 es un suicidio de seguridad. Da igual lo intrincado que sea el acertijo final si antes has dejado las llaves de casa debajo del felpudo.

Al final, la seguridad es solo tan fuerte como el eslabón más flojo, y aquí el eslabón era el sentido común del administrador que dejó las contraseñas a la vista de cualquiera con un mínimo de ganas de mirar. No te fíes de lo que parezca obvio, porque a veces es exactamente lo que necesitas.

---

Basado en el writeup de kaskamilla: https://github.com/kaskamilla/dockerlabs-writeups/blob/main/Extraviado/README.md
