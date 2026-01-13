# Instalación Ubuntu Server

Instalación mínima (minimize)

Ver IP:

```bash
ip a
```

Actualizar el equipo:

```bash
sudo apt update && sudo apt dist-upgrade
```

Continue? Yes

```bash
sudo reboot
```

## Instalar SSH:

```bash
sudo apt-get install openssh-server
```

Continue? Yes

Conectarse al servidor a través de SSH con otra terminal.

```bash
ssh jgsserver@XX.XX.XX.XX
```

Instalar las net-tools:

```bash
sudo apt-get install net-tools
```

Instalar Ping:

```bash
sudo apt-get install iputils-ping
```

Instalar editores de texto:

```bash
sudo apt-get install nano
```

```bash
sudo apt-get install vim
```

CLONAR MÁQUINA VIRTUAL PARA GITLAB, WEBSERVER Y FTP

> PARA TODAS LAS MÁQUINAS

Activar el Adaptador de red 2 con red interna en las máquinas clonadas desde VirtualBox.

En máquinas clonadas cambiar nombre del equipo: de jgsser a jgsserDNS, jgsserGitLab, jgsserWebServer y jgsserFTP

```bash
sudo nano /etc/hostname
```

```bash
sudo reboot
```

Configurar el conector enp0s8:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

```bash
network:
  version: 2
    ethernets:
      enp0s3:
        dhcp4: true
      enp0s8:
        addresses:
          - 11.0.100.10/24 # Hasta aquí en el servidor DNS
        nameservers:
          addresses:
            - 11.0.100.10
            - 8.8.8.8
        routes:
          - to: default
          via: 11.0.100.10
```

Traducir la configuración de red a bajo nivel del sistema:
sudo netplan generate

Activar la nueva configuración de red:
sudo netplan apply

Comprobar si se ha realizado la configuración:
ip a

## DNS - ENRUTAMIENTO

Habilitar permanentemente:

```bash
sudo nano /etc/sysctl.conf
```

Descomentar o añadir la siguiente línea:

```bash
net.ipv4.ip_forward=1
```

Aplicar cambios:

```bash
sudo sysctl -p
```

Identificar mis interfaces de red:

```bash
ip addr show
```

Instalar iptables-persistent:

```bash
sudo apt install iptables-persistent -y
```

Suponiendo que aparecen enp0s3 y enp0s8:

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

Permitir tráfico entre las interfaces:

```bash
sudo iptables -A FORWARD -i enp0s8 -o enp0s3 -j ACCEPT
```

```bash
sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

Guardar la configuración permanentemente:

```bash
sudo apt install iptables-persistent -y
```

```bash
sudo netfilter-persistent save
```

```bash
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

Comprobar desde una máquina cliente:

```bash
ping 11.0.7.10 # Ip del servidor DNS
```

```bash
ping 8.8.8.8 # Sale a internet
```

```bash
ping google.com # Resolución DNS
```

## DNS - BIND9

Instalar Bind9

```bash
sudo apt update
```

```bash
sudo apt install bind9 bind9utils -y
```

Editar el archivo de opciones

```bash
sudo nano /etc/bind/named.conf.options
```

Añadir la siguiente configuración (OJO a todos los puntos y comas):

```conf
options {
  directory "/var/cache/bind";

  listen-on {
    127.0.0.1;
    11.0.7.10;
  };

  allow-query {
    any;
  };

  forwarders {
    8.8.8.8;
    8.8.4.4;
  };

  auth-nxdomain no;

  listen-on-v6 {
    none;
  };
};
```

Verificar el archivo de configuración

```bash
sudo named-checkconf
```

Reiniciar el servicio Bind9

```bash
sudo systemctl restart bind9
```

Verificar el estado de Bind9

```bash
sudo systemctl status bind9
```

Comprobar los procesos escuchando

```bash
sudo netstat -tulnp | grep :53
```

Ejemplo de direcciones escuchando en el puerto 53:

```bash
tcp   0   0 127.0.0.1:53    0.0.0.0:* LISTEN  <PID>/named
tcp   0   0 11.0.7.10:53    0.0.0.0:* LISTEN  <PID>/named
tcp   0   0 127.0.0.1:53    0.0.0.0:* <PID>/named
tcp   0   0 11.0.7.10:53    0.0.0.0:* <PID>/named
```

Una vez realizados estos pasos y manteniendo el servidor DNS encendido accedemos a nuestro cliente Linux Mint y, desde la consola comprobamos que haya resolución fuera de nuestra red interna:

```bash
nslookup google.es
```

## WebServer - Apache Tomcat

Instalar Apache:

```bash
sudo apt install apache2
```

```bash
sudo service apache2 start
```

```bash
sudo service apache2 status
```

> En Linux Mint con RED INTERNA

Configurar la conexión de red desde el engranaje:

- IPv6 desactivado
- IPv4:
  - Direcciones:
    - Dirección: 11.0.7.10
    - Máscara de red: 255.255.255.0
    - Puerta de enlace: 11.0.7.10
  - DNS:
    - Servidor: 11.0.7.10
    - Servidor: 8.8.8.8
  - Rutas:
    - Dirección: 11.0.7.10
    - Máscara de red: 255.255.255.0
    - Puerta de enlace: 11.0.7.10

Acceder a `http://11.0.7.10/` para comprobar que Apache está instalado y en funcionamiento.

## Tomcat

Instalar OpenJDK 21:

```bash
sudo apt install openjdk-21-jdk -y
```

Comprobar la versión de Java.

```bash
java -version
```

Crear el grupo y usuario `tomcat`:

```bash
sudo groupadd tomcat
```

```bash
sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
```

Instalar Tomcat

```bash
sudo mkdir /opt/tomcat
```

```bash
cd /tmp
```

```bash
wget https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.13/bin/apache-tomcat-11.0.13.tar.gz
```

```bash
sudo tar -xvzf apache-tomcat-11.0.13.tar.gz -C /opt/tomcat --strip-components=1
```

Asignar la propiedad al usuario

```bash
sudo chown -R tomcat:tomcat /opt/tomcat
```

Otorgar permisos de ejecución al grupo `tomcat`sobre la carpeta de configuración

```bash
sudo chmod g+x /opt/tomcat/conf
```

Eliminar la restricción del `Manager App``

```bash
sudo nano /opt/tomcat/webapps/manager/META-INF/context.xml
```

Comentar la línea que empieza por <Valve...>

```bash
sudo nano /opt/tomcat/webapps/host-manager/META-INF/context.xml
```

Comentar la línea que empieza por <Valve...>

Configurar usuario de gestión

```bash
sudo nano /opt/tomcat/conf/tomcat-users.xml
```

```xml
<role rolename="manager-gui" />
<role rolename="admin-gui" />
<user username="jgsser" password="jgsser" roles="manager-gui,admin-gui" />
```

Obtener la ruta de instalación de Java

```bash
sudo update-java-alternatives -l
```

Crear el archivo de servicio

```bash
sudo nano /etc/systemd/system/tomcat.service
```

Pegar la configuración

```yml
[Unit]
Description=Tomcat
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-1.21.0-openjdk-amd64
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"
ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh
RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```

Recargar y arrancar el servicio

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable --now tomcat
```

Verificar estado de Tomcat

```bash
sudo systemctl status tomcat
```

## FTP

Instalar FTP

```bash
sudo apt install proftpd
```

Comprobar que el servicio está activo

```bash
sudo systemctl status proftpd
```

Editar el archivo de configuración

```bash
sudo nano /etc/proftpd/proftpd.conf
```

Configuración

```conf
ServerName "jgsserFTP"
```

Reiniciar el servicio

```bash
sudo systemctl restart proftpd
```

Instalar FileZilla en Linux Mint

```bash
sudo apt install filezilla
```

Abrir FileZilla gráfico en Linux Mint y conectar a:

- Servidor: 11.0.7.40
- Nombre de usuario: jgsser
- Contraseña: jgsser

Comprobar desde la terminal:

```bash
ftp 11.0.7.40
```
