
# Writeup: Trust — DockerLabs

| Plataforma | Dificultad | IP | Fecha |
|---|---|---|---|
| DockerLabs | Muy fácil | 172.17.0.2 | 17/12/2026 |

## 1. Despliegue

Inicio el contenedor Docker con la máquina después de descomprimir el archivo zip en la carpeta del proyecto.

```bash
sudo bash auto_deploy.sh trust.tar 
```

![Despliegue](img/01-despliegue.png)

La máquina queda accesible en la IP 172.17.0.2.

Compruebo conectividad.

```bash
ping -c 4 172.17.0.2
```

![Ping](img/02-ping.png)
## 2. Reconocimiento

Lanzo un escaneo completo con nmap para identificar todos los puertos abiertos de la máquina, junto con los servicios y versiones que corren en ellos. Guardo la salida en el archivo `nmap`.

```bash
nmap -sCV -p- --open --min-rate 5000 -n -Pn -vvv  172.17.0.2 -oN escaneo/nmap
```

![Nmap](img/03-nmap.png)

El escaneo revela dos puertos abiertos: el **22 (SSH)** y el **80 (HTTP)**.

Al investigar el servicio del puerto 22 identifico **OpenSSH 9.2p1**, que cuenta con el CVE-2024-6387. Sin embargo, tras documentarme compruebo que se trata de una vulnerabilidad **inestable y compleja de explotar de forma fiable**, poco acorde con el nivel de la máquina, por lo que la descarto como vector de entrada.

Decido centrarme en el puerto 80, donde corre un servidor Apache sobre **PHP 5.5**. La web muestra la página por defecto de Apache.  El siguiente paso es la enumeración de rutas y ficheros. 

## 3. Enumeración


Dado que la web muestra la página por defecto de Apache, el contenido real
está oculto. Procedo a enumerar rutas y ficheros con `gobuster`, indicando
las extensiones `php`, `html` y `txt`:

```bash
gobuster dir -u http://172.17.0.2/ \
  -w /usr/share/wordlists/dirb/common.txt \
  -x php,html,txt -t 50
```

Sin embargo, el escaneo se detiene nada más arrancar con el siguiente aviso:

![Gobuster](img/04-gobuster.png)

El servidor presenta una **respuesta comodín (*wildcard*)**: devuelve un código
`200` ante **cualquier** petición, incluso ante una ruta aleatoria inexistente.
Esto invalida el criterio por defecto de gobuster (considerar "existente" todo
lo que no sea `404`), ya que de ese modo todas las palabras del diccionario se
reportarían como válidas.

Todas las respuestas comodín tienen la misma longitud (10701 bytes). Como me sugiere el mensaje anterior filtro por longitud para descartar todas las respuestas comodín y quedarme solo con las de tamaño distinto, que son la que van a corresponder a contenido real.

```bash
gobuster dir -u http://172.17.0.2/ \
  -w /usr/share/wordlists/dirb/common.txt \
  -x php,html,txt -t 50 --exclude-length 10701
```

![Gobuster](img/05-gobuster.png)

Tras aplicar el filtro gobuster encuentra una ruta válida: **`secret.php`**.

Accedo a `http://172.17.0.2/secret.php` y encuentro un mensaje que dice lo siguiente:

![Secret](img/06-secret.png)

Se puede ver un mensaje que dice **_"Hola Mario, Esta web no se puede hackear"_**. No encuentro nada relevante en el código fuente, así que lo único reseñable es que **Mario** podría ser un nombre de usuario válido del sistema.

Antes de pasar a intentar hacer algo con el nombre de Mario pruebo si la página de secret.php admite algún parámetro oculto que modifique su comportamiento. Primero mido la longitud de la respuesta base (sin parámetros):

```bash
curl -s http://172.17.0.2/secret.php | wc -c   # 927 bytes
```

​Ahora fuzzeo nombres de parámetros con ffuf, filtrando esa longitud base para detectar cualquier respuesta distinta.

```bash
ffuf -u 'http://172.17.0.2/secret.php?FUZZ=test' \
  -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
  -fs 927
```

No devuelve ningún resultado, lo que confirma que `secret.php` no tiene lógica dinámica y solo es una trampa.

Ahora voy a probar el nombre de usuario mario que he sacado de la web `secret.php` como usuario de ssh. Con la herramienta hydra voy a hacer un ataque de fuerza bruta con un diccionario de passwords para intentar sacar la correcta.

```bash
hydra -l mario -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2 -t 4
```

Y bingo!

![Hydra](img/07-hydra.png)

## 4. Explotación (acceso inicial)

Una vez tenemos las credenciales vamos a conectarnos por SSH.

```bash
ssh mario@172.17.0.2
```

![ssh](img/08-ssh.png)

Y estamos dentro.
## 5. Escalada de privilegios

Una vez dentro compruebo la identidad.

```bash
id # uid=1000(mario) gid=1000(mario) groups=1000(mario)
```

Miro a ver si hay algún archivo interesante con 

```bash
ls -la
```

Veo un archivo `.bash_history`. Lo leo con cat pero solo aparece un `exit`, nada interesante.

Lo siguiente que busco es que comandos puede ejecutar mario como root mediante `sudo`.

```bash
sudo -l
```

![sudo-l](img/09-sudo-l.png)

En la captura se puede ver que mario puede ejecutar vim como root.
Investigando un poco veo que hay una técnica llamada GTFOBins con la que se puede lanzar una shell como root. Vim no es solo un editor, desde dentro de vim se pueden lanzar comandos del sistema. Y si vim se ejecuta como root cualquier comando lanzado desde dentro de vim también se ejecuta como root.

![Privilegios](img/010-privilegios.png)

Ejecuto el comando `sudo vim -c ':!/bin/bash'`, que abre vim como root y lanza de inmediato una shell bash con esos privilegios. Confirmo el acceso con `id` y `whoami`: el `uid=0(root)` verifica que hemos escalado a **root** con éxito.

## 6. Conclusiones

- **Lo aprendido:**
	- La importancia de seguir una metodología ordenada.
	- Una vez recopilada la información inicial tener claro un orden de prioridad de los vectores que se quieren atacar.
	- El valor de los resultados negativos que permiten pivotar con más seguridad.
	- No siempre se ataca una vulnerabilidad de software. En este caso una simple mala configuración permite el acceso como root.
	
   
- **Mitigación:** 
	- La importancia de contraseñas robustas. En este caso la credencial de mario era muy débil y cae fácilmente en pocos segundos con rockyou.
	- Implementar alguna protección contra ataques de fuerza bruta.
	- Principio de mínimo privilegio. Hay que tener mucho cuidado con los permisos que se conceden. En este caso hay que retirar el permiso sudo sobre vim porque permite escapar una shell con esos privilegios.
	- No exponer información sensible como en este caso la página `secret.php` en la web.
	- Mantenimiento y actualización de todo el sistema.
