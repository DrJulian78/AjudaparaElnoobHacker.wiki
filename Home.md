# Welcome to the AjudaparaElnoobHacker wiki!


Hola a todos desde Argentina, les voy a enseñar las mejores heramientas para el HACKING etico, recuenden amigitos que no hagan cosas malas con mis herramients.

### BUENO VAMOS A EMPEZAR.

## nikton

La manera de ejecutar Nikto es a través de una línea de comando en la terminal. Para los siguientes ejemplos se utilizarán dos opciones; la opción “-h” la cual define la dirección IP o nombre del host a escanear, y la opción “-p” la cual define el número de puerto donde se ejecuta un servidor web.



## owasp

El otro día me había puesto un poco con owasp y de seguro si me sigues en mi instagram te habrás enterado sobre este tema.

Obviamente este método lo escribo en caso de intentar copiar y pegar la URL en la herramienta owasp zap y no logres hacer el escaneo. También quiero aclarar que te vas a encontrar servidores web que tienen protección y te van a llegar a bloquear la IP pero ese lo dejare para otro post si veo que la gente me ayuda a compartir.

Después de haber leído un poco de concepto y de haber conocido un poco de la herramienta, me falto explicar en el anterior post  una linda función de proxy que por default sería la conexión 127.0.0.1 y el puerto 8080-
Ahora vamos a nuestro navegador y vamos a “Preferences > advanced > Network > Settings > Manual Proxy.
Colocamos lo siguiente:

Luego de haber configurado eso podemos abrir owap y fijarte de los puertos en Tools > Options > Local Proxies.
Lograrás encontrar localhost y el numero de puerto.

También no te olvides de configurar, tenes un lindo post aquí.
Ahora tenemos todo listo, y vamos abrir la URL en el navegador y automáticamente en owasp aparecerá la URL deseada, ahora vamos a empezar el escaneo con Attack > spider o Attack > Active Scan.

## DirBuster

Nos permite tener un repositorio donde podemos indicar  la url i luego indicar el archivo que queremos usar para nuestro programa, este programa es bastante facil de usar, pero en su contrar es uno en que tines que invertir mas tiempo y recursos.

## Hydra

XHydra es una aplicación gráfica de usuario (GUI) que permite hacer uso de todas las características que dispone Hydra, es una herramienta que se instala junto con las librerías de hydra y permite entender mucho mejor las opciones disponibles en la herramienta en cada una de las pestañas disponibles en la aplicación

### TARGET

Se declaran los objetivos del ataque, pueden ser de uno a muchos, definiendo las opciones Single Target o Target List

hydra [IP_TARGET] [protocolo: ssh, ssh2, smb, rlogin, postgres, mysql, svn, cvs, socks5, telnet, vnc, ftp, cisco, http-proxy, http-get, http-head, imap, ldap2, ldap3, …] -s puerto

ejem:

hydra 192.168.1.22 ssh -s 22

### PASSWORDS

Hasta este punto el comando puede tener la siguiente estructura:

Usuario Único/Password Único:

hydra {OPCIONES_TAB_TARGET} -l nombreUsuario -p password

ejem:
hydra {OPCIONES_TAB_TARGET} -l admin -p clavesegura

Usuario Único/Listado de Password

hydra {OPCIONES_TAB_TARGET} -l admin -P <DIR_WORDLIST>/file.lst

ejem:
hydra {OPCIONES_TAB_TARGET} -l admin -P /home/wordlistUser.lst

Listado Usuarios/Password Único

hydra {OPCIONES_TAB_TARGET} -L <DIR_WORDLIST>/file.lst -p password

ejem:
hydra {OPCIONES_TAB_TARGET} -L /home/wordlistUser.lst -p clavesegura

Listado Usuarios/Listado Passwords

hydra {OPCIONES_TAB_TARGET} -L /home/wordlistUser.lst -P <DIR_WORDLIST>/file.lst

ejem:
hydra {OPCIONES_TAB_TARGET} -L /home/wordlistUser.lst -P <DIR_WORDLIST>/pass.lst

Fichero separado por comas

hydra {OPCIONES_TAB_TARGET} -C <DIR_WORDLIST>/file.lst

ejem:
hydra {OPCIONES_TAB_TARGET} -C /home/usersandpass.lst

Intentar login como password:

hydra {OPCIONES_TAB_TARGET} {OPCIONES_USER_PASS} -e s

ejem:
hydra {OPCIONES_TAB_TARGET} {OPCIONES_USER_PASS} -e s

Intentar password vació:

hydra {OPCIONES_TAB_TARGET} {OPCIONES_USER_PASS} -e ns

ejem:
hydra {OPCIONES_TAB_TARGET} {OPCIONES_USER_PASS} -e ns

### Ataques de fuerza bruta contra TELNET, HTTPS, SSH

Del mismo modo que con cualquier servicio que requiera autenticación para realizar una conexión, si la maquina objetivo tiene el servicio activo, es susceptible de ataques de fuerza bruta con el fin de obtener un login exitoso en base a un diccionario de usuarios y claves:

ejemplos:

hydra 192.168.1.1 -l 1234 -P /home/adastra/UTILITIES/userPass.lst -t 2 -vV -s 23 telnet

hydra 192.168.1.33 -l adastra -P /home/adastra/UTILITIES/userPass.lst -t 2 -vV -s 4321 ssh

hydra 192.168.1.1 -l 1234 -P /home/adastra/UTILITIES/userPass.lst -t 2 -vV -s 80 http-get -m /passwords.html

### hash-identifier

Esta heramienta es simple pero eficaz, como ver mis videos. 

Siplemente tenemos que idicar este comando y luego indicar el hash que queremos identificar.

hash-identifier


### hashcat

Hashcat es la herramienta de recuperación de contraseñas más rápida del mundo basada en CPU. No tan rápida como sus contrapartes Oclhashcat-plus,oclhashcat-lite, largas listas pueden ser reducidas a la mitad con un buen diccionario y con un poco de familiaridad con los vectores de ataque. El objetivo de esta sección es presentarle todo lo que tiene que saber para poder para comenzar a correr de manera exitosa hashcat.

Usando su interficie grafica podemos usar-la para compara hash de contraseñas.


 


