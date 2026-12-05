# Writeup: First Hacking — DockerLabs

| Plataforma | Dificultad | IP | Fecha |
|---|---|---|---|
| DockerLabs | Muy fácil | 172.17.0.2 | 05/12/2026 |

## Despliegue

Inicio el contenedor Docker con la máquina después de darle los permisos pertinentes.

```bash
sudo bash auto_deploy.sh firsthacking.tar
```

![[Pasted image 20261205185858.png]]

La máquina queda accesible en la IP 172.17.0.2.

Compruebo conectividad .

```bash
ping -c 4 172.17.0.2
```

![[Pasted image 20261205190335.png]]

## 2. Reconocimiento

Lanzo un escaneo completo con nmap para identificar todos los puertos abiertos de la máquina, junto con los servicios y versiones que corren en ellos. Guardo la salida en el archivo `nmap`.

```bash
nmap -sVC -p- -n 172.17.0.2 -oN nmap
```

![[Pasted image 20261205191625.png]]

El escaneo revela un único puerto abierto, el **21 (FTP)**, servido por **vsftpd 2.3.4** sobre un sistema **Unix**. Al tratarse del único punto de entrada, centro aquí toda la enumeración. Me llama especialmente la atención la versión concreta del servicio, que investigo a continuación.

## 3. Enumeración

Utilizo searchsploit para consultar en la base de datos local de Exploit-DB si existe alguna vulnerabilidad conocida para la versión del servicio detectado, vsftpd 2.3.4.

```bash
searchsploit vsftpd 2.3.4
```

![[Pasted image 20261205194917.png]]

Encuentro una vulnerabilidad conocida para esta versión, llamada **"vsftpd 2.3.4 - Backdoor Command Execution"**, que puede explotarse tanto de forma manual como con la herramienta Metasploit.
## 4. Explotación (acceso inicial)
- **Vulnerabilidad:** **"vsftpd 2.3.4 - Backdoor Command Execution"** / CVE-2011-2523
- **La versión 2.3.4 de vsftpd contiene una puerta trasera introducida de forma maliciosa en su código (CVE-2011-2523). El funcionamiento es el siguiente: al conectarse al servicio FTP en el puerto 21 e introducir un usuario cuyo nombre termina en la secuencia `:)`, se activa el backdoor, que abre una shell a la escucha en el puerto 6200. La contraseña es irrelevante.
- Reviso el código del exploit para entender el mecanismo y, en lugar de ejecutarlo directamente, decido reproducirlo de forma manual para comprender cada paso del proceso.
- **Pasos:**
- Primero activo el backdoor conectándome por netcat al puerto 21 e introduzco un usuario terminado en `:)`:

![[Pasted image 20261205201559.png]]

- Con el backdoor activado, me conecto mediante netcat al puerto 6200, que ha quedado abierto a la escucha:

```bash
nc 172.17.0.2 6200
```

## 5. Escalada de privilegios

Una vez dentro compruebo la identidad.

```bash
whoami
id
```

**Resultado:** acceso como root.

![[Pasted image 20261205202124.png]]

## 6. Conclusiones
- **Lo aprendido:**
	- Enumeración de servicios y versiones en los puertos abiertos con nmap.
	- Búsqueda de vulnerabilidades conocidas de un servicio en la base de datos local de Exploit-DB con searchsploit, y análisis del código del exploit para comprender su funcionamiento.
	- Explotación manual de la vulnerabilidad, reproduciendo paso a paso lo que automatiza el exploit.
- **Mitigación:** cómo se habría evitado cada fallo.
	- **Actualizar el servicio**: es la medida principal. La versión 2.3.4 contiene un backdoor malicioso conocido; actualizar a una versión oficial y limpia de vsftpd elimina la vulnerabilidad de raíz.
	- **Exponer solo lo necesario**: si el servicio FTP no es imprescindible, deshabilitarlo o cerrar el puerto 21 reduce la superficie de ataque.
	- **Descargar software de fuentes verificadas**: este caso concreto viene de un servidor comprometido, así que comprobar las firmas o los hashes de los paquetes habría evitado instalar la versión troyanizada.
	- **Segmentación y firewall**: limitar qué equipos pueden alcanzar el servicio y restringir puertos salientes (como el 6200) dificulta que un backdoor así sea aprovechable.
