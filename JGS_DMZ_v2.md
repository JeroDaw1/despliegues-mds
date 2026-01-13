# NOTAS DMZ

## Herramientas básicas comunes

- _nano / vim_
- _openssh-server_
- _net-tools_
- _dnsutils_
- _iputils-ping_

### Configuración adaptadores:

- **Adaptador 1:** _Adaptador puente_ **/** _NAT_ **(AL FINAL)**
- **Adaptador 2:** _Red interna_ **DMZ_XYZ**\_

### Configuración de red (`/etc/netplan/50-cloud-init.yaml`)

```yaml
network:
	version: 2
	ethernets:
		enp0s3: #Internal Network
#			dhcp4: true
			addresses:
				- 192.168.XX.50/24	# dirección propia en la red interna (cambiar XX por la del equipo)
		enp0s8: #NAT
#			dhcp4: true
			addresses:
				- 10.0.3.15/24	# Asignar la que te da por dhcp Y SE SACA POR IP A
			nameservers:
				addresses:
					- 10.0.3.15	# SOLO PARA CLASE!!!
#					- 192.168.18.1	# IMPORTANTE!!! En casa hay que utilizar la ip del router
			routes:
				- to: default
					via: 10.0.3.2	# asignar la que te da por ip route
#		enp0s9:	#Bridged Adapter
#			dhcp4: true
```

```bash
sudo netplan generate
sudo netplan apply
```

---

## Comandos útiles

### ssh

`ssh usuario@w.x.y.z` - permite la conexión remota a otra máquina, mediante usuario y contraseña (requiere del paquete `openssh-server`)

### netplan

`sudo netplan generate` - genera el archivo de configuración red y muestra posibles errores en la configuración de red

`sudo netplan apply` - aplica la configuración de red

### servicios

`sudo systemctl status SERVICIO` / `sudo service SERVICIO status` - muestra el ESTADO del servicio indicado

`sudo systemctl start SERVICIO` / `sudo service SERVICIO start` - INICIA el servicio indicado

`sudo systemctl restart SERVICIO` / `sudo service SERVICIO resstart` - REINICIA el servicio indicado

`sudo systemctl stop SERVICIO` / `sudo service SERVICIO stop` - DETIENE el servicio indicado

### herramientas para red

`ip a` / `ifconfig` - muestra las interfaces de red y las direcciones IPp de de la máquina (`ifconfig` requiere del paquete _net-tools_)

`nslookup URL/IP` - muestra información de resolución DNS para la URL indicada (requiere del paquete _dnsutils_)

`resolvectl` - permite ver el estado de los servidores DNS y el estado de las resoluciones de nombres

`ping URL/IP` - verifica la conectividad con URL/IP indicada (requiere del paquete _iputils-ping_)

---

## Herramientas específicas

### _DNS Server_ `192.168.6.50/24`

- _ufw_
- _bind9, bind9-utils_
- _netfilter-persistent_
- _iptables-persistent_

### _GitLab Server_ `192.168.6.100/24`

- `nada`

### _Web Server_ `192.168.6.150/24`

- _openjdk-17-jdk o superior_
- _tomcat_
- _apache2_

### FTP Server\* `192.168.6.200/24`

- _proftpd_

---

## DNS SERVER

<!-- NO HACER PUTO CASO -->
<!-- ### 0. configuración NAT

opciones avanzadas adaptador: Reenvío de puertos
crear nueva regla `name:SSH rule; protocol:TCP; hostPort:22; guestPort:22;`

```bash
sudo systemctl enable ssh
sudo systemctl start ssh

sudo ss -tlnp | grep ssh
``` -->

```bash
sudo apt install dnsutils iputils-ping -y
```

### 1. **Configurar UFW (Firewall)** y permitir el paso de ssh a través del mismo

```bash
sudo apt install ufw -y

sudo ufw enable

sudo ufw allow ssh

```

### 2. **Instalar y configurar bind9**

```bash
sudo apt-get install bind9 bind9-utils -y

sudo ufw allow bind9
```

#### Configuración de `named.conf.options`

```bash
sudo nano /etc/bind/named.conf.options
```

Agregar lo siguiente:

```bash
listen-on { any; };
allow-query { localhost; 192.168.XX.0/24; };  // 192.168.XX.0/24 (abarca toda la LAN)
forwarders { 10.0.3.2; }; // ip puerta enlace NAT
dnssec-validation no;
// listen-on-v6 { any; };
```

#### Configuración de `named`

```bash
sudo nano /etc/default/named
```

Agregar:

```bash
OPTIONS="-u bind -4"
```

#### Configuración de reenvío de IPs

```bash
sudo nano /etc/sysctl.conf
```

Agregar:

```bash
net.ipv4.ip_forward = 1
```

```bash
sudo sysctl -p
```

#### Configuración de iptables y persistencia

PREVIO: mirar el orden de los adaptadores

- enp0s3: Internal Network (DMZ_XYZ)
- enp0s8: NAT
- enp0s9: Bridged Adapter (descativado una vez instalado lo necesario)

reglas para la configuración anterior.
funcionamiento: LAN[DMZ_XYZ] (enp0s3) → Router/DNS → NAT (enp0s8) → Internet

```bash
sudo apt install iptables-persistent -y

sudo iptables -t nat -A POSTROUTING -o enp0s8 -j MASQUERADE

sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -j ACCEPT

sudo iptables -A FORWARD -i enp0s8 -o enp0s3 -m state --state RELATED,ESTABLISHED -j ACCEPT

sudo netfilter-persistent save

sudo cat /etc/iptables/rules.v4
```

Si te equivocas y tienes que cambiar alguna línea:

```bash
sudo nano /etc/iptables/rules.v4
```

para guardar los cambios

```bash
sudo netfilter-persistent reload
```

---

## GITLAB SERVER

### 0. sudo nano /etc/netplan/50-cloud-init.yaml

```yaml
network:
	version: 2
	ethernets:
		enp0s3: #Internal Network
#			dhcp4: true
			addresses:
				- 192.168.XX.100/24	# dirección propia en la red interna (cambiar XX por la del equipo)
			nameservers:
				addresses:
					- 192.168.XX.50	# ip de DNS
			routes:
				- to: default
					via: 192.168.XX.50	# gateway DNS
```

```bash
sudo apt install dnsutils iputils-ping -y
```

---

## WEB SERVER

### 0. sudo nano /etc/netplan/50-cloud-init.yaml

```yaml
network:
	version: 2
	ethernets:
		enp0s3: #Internal Network
#			dhcp4: true
			addresses:
				- 192.168.XX.150/24	# dirección propia en la red interna (cambiar XX por la del equipo)
			nameservers:
				addresses:
					- 192.168.XX.50	# ip de DNS
			routes:
				- to: default
					via: 192.168.XX.50	# gateway DNS
```

```bash
sudo apt install dnsutils iputils-ping -y
```

### 1. **Instalar Apache2**

```bash
sudo apt install apache2 -y

sudo systemctl enable apache2

```

### 2. **Instalar Tomcat**

```bash
sudo apt install openjdk-17-jdk -y

sudo groupadd tomcat

sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat

sudo wget -O apache-tomcat-11.0.13.tar.gz https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.13/bin/apache-tomcat-11.0.13.tar.gz

sudo mkdir /opt/tomcat

sudo tar -xvzf apache-tomcat-11.0.13.tar.gz -C /opt/tomcat --strip-components=1

sudo chown -R tomcat:tomcat /opt/tomcat

sudo chmod g+x /opt/tomcat/conf
```

#### Configuración de `tomcat-users.xml`

```bash
sudo nano /opt/tomcat/conf/tomcat-users.xml
```

Agregar:

```xml
<role rolename="admin-gui"/>
<user username="jero" password="jero" roles="manager-gui,admin-gui"/>
```

#### Modificar `context.xml` para seguridad

```bash
sudo nano /opt/tomcat/webapps/manager/META-INF/context.xml && sudo nano /opt/tomcat/webapps/host-manager/META-INF/context.xml
```

Comentar la línea:

```xml
<Valve className="org.apache.catalina.valves.RemoteCIDRValve" allow="127.0.0.0/8,::1/128" />
```

#### Verificar la instalación de Java

```bash
sudo update-java-alternatives -l
```

### 3. **Configurar Tomcat como un servicio del sistema**

#### Crear archivo de servicio en systemd

```bash
sudo nano /etc/systemd/system/tomcat.service
```

Agregar lo siguiente:

```ini
[Unit]
Description=Tomcat
After=network.target

[Service]
Type=forking

User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-1.17.0-openjdk-amd64"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"

ExecStart=/opt/tomcat/bin/startup.sh start
ExecStop=/opt/tomcat/bin/shutdown.sh stop

RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Habilitar el servicio

```bash
sudo systemctl daemon-reload

sudo systemctl enable --now tomcat
```

```bash
sudo service tomcat restart
```

---

## FTP SERVER

### 0. sudo nano /etc/netplan/50-cloud-init.yaml

```yaml
network:JGS_DMZ_ver.2
	version: 2
	ethernets:
		enp0s3: #Internal Network
#			dhcp4: true
			addresses:
				- 192.168.XX.200/24	# dirección propia en la red interna (cambiar XX por la del equipo)
			nameservers:
				addresses:
					- 192.168.XX.50	# ip de DNS
			routes:
				- to: default
					via: 192.168.XX.50	# gateway DNS
```

```bash
sudo apt install dnsutils iputils-ping -y
```

```bash
sudo apt install proftpd -y
```

## Linux Mint

IPv4 Settings:
Method: Manual
Address: 192.168.XX.250
Netmask: 24 || 255.255.255.0
Gateway: 192.168.XX.50
DNS Servers: 192.168.XX.50

IPv6:
Method: Disabled

```bash
sudo apt install filezilla -y
```

## Comprobaciones finales desde terminal Mint

_**PREVIO**_

##### Asegurarse de que el servidor DNS esté en modo NAT

#### DNSServer

- nslookup www.google.es
- ping al resto de máquinas

#### GitServer

- nada

#### WebServer

- conexión a Apache (`192.168.XX.150`)
- conexión a Apache Tomcat (`192.168.XX.150:8080`)
- Login a manager apps / host manager
  - usuario: `jero`
  - contraseña: `jero`

#### FTPServer

- conexión al ftp mediante filezilla (requiere instalar paquete `filezilla`)
  - usuario: `uftp`
  - contraseña: `uftp`
- conexión al ftp mediante comando `ftp 192.168.XX.200`
  - usuario: `uftp`
  - contraseña: `uftp`
