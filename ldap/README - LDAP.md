# 0. CONFIGURACIÓN PREVIA Y CONSIDERACIONES

Red interna: LAN_AMK

## 0.1. SERVIDOR DNS
### 0.1.1. Configuración /etc/netplan/50-cloud-init.yaml
#### 0.1.1.1. Configuración /etc/netplan/50-cloud-init.yaml
`sudo nano /etc/netplan/50-cloud-init.yaml`

```yaml

network;
	version: 2
	ethernets:
		enp0s3:
			dhcp4: true
#			addresses:
#				- 10.0.2.206/24
#			routes:
#				- to: default
#					via: 10.0.2.2
#			nameservers:
#				addresses:
#					- 10.0.2.206
#				search: [amkdaw.local]
		enp0s8:
			dhcp4: true
#			addresses:
#				- 192.168.206.50/24

```

Aplicar configuración:
`sudo netplan generate`
`sudo netplan apply`

Apuntar ip enp0s33
`ip a`

Apuntar enp0s3 DNS Servers:
`resolvectl`

Apuntar w.x.y.z via w.x.y.z dev enp0s3
`ip route`

### 0.1.2. Configuración /etc/bind/named.conf.options
`sudo nano /etc/bind/named.conf.options`


```yaml

network;
	version: 2
	ethernets:
		enp0s3:
#			dhcp4: true
			addresses:
				- 10.0.2.206/24
			routes:
				- to: default
					via: 10.0.2.2
			nameservers:
				addresses:
					- 10.0.2.206
				search: [amkdaw.local]
		enp0s8:
#			dhcp4: true
			addresses:
				- 192.168.206.50/24

```
Aplicar configuración:
`sudo netplan generate`
`sudo netplan apply`

Comprobar cambios aplicados
`ip a`
Mediante `resolvectl` enps03 >
```bash

Link 2 (enp0s3)
		Current Scopes: DNS
				 Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 10.0.2.206
			 DNS Servers: 10.0.2.206
				DNS Domain: amkdaw.local

```
`ip route`

```bash
options {
	directory "/var/cache/bind";

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	// If your ISP provided one or more IP addresses for stable
	// nameservers, you probably want to use them as forwarders.
	// Uncomment the following block, and insert the addresses replacing
	// the all-0's placeholder.
	listen-on { any; };
	allow-query { localhost; 192.168.206.0/24; };

	forwarders { 10.0.2.3; };

	//========================================================================
	// If BIND logs error messages about the root key being expired,
	// you will need to update your keys.  See https://www.isc.org/bind-keys
	//========================================================================
	dnssec-validation no;

	//listen-on-v6 { any; };
};

```
Comprobar conectividad
`nslookup canonical.com`

SI NO CONECTA: `sudo systemctl restart bind9`, y revisar pasos anteriores (es posible que haya que cambiar 10.0.2.2/10.0.2.3 por 10.2.1.254)

### 0.1.3. Configuración /etc/bind/named.conf.local
`sudo nano /etc/bind/named.conf.local`

```bash

//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

zone "amkdaw.local" {
        type master;
        file "/etc/bind/zonas/db.amkdaw.local";
};

zone "206.168.192.in-addr.arpa" {
        type master;
        file "/etc/bind/zonas/db.206.168.192.in-addr.arpa";
};

```
### 0.1.4. Renombrar archivos

cambiar de nombre el archivo moviendolo al mismo sitio con el mismo nombre
`sudo mv /etc/bind/zonas/db.emsdaw.local /etc/bind/zonas/db.amkdaw.local`
`sudo mv /etc/bind/zonas/db.200.168.192.in-addr.arpa /etc/bind/zonas/db.206.168.192.in-addr.arpa`

### 0.1.5. Configuración /etc/bind/zonas/db.amkdaw.local

`sudo nano /etc/bind/zonas/db.amkdaw.local`

```bash

;
; BIND data file for local loopback interface
;
$TTL    604800
@       IN      SOA     ns1.amkdaw.local. root.amkdaw.local. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.
ns1     IN      A       192.168.206.50
dns     IN      A       192.168.206.50
gitlab  IN      A       192.168.206.100
web     IN      A       192.168.206.150
ftp     IN      A       192.168.206.200
amkcli  IN      A       192.168.206.114
git     IN      CNAME   gitlab
server  IN      CNAME   dns

```

### 0.1.6. Configuración /etc/bind/zonas/db.206.168.192.in-addr.arpa
`sudo nano /etc/bind/zonas/db.206.168.192.in-addr.arpa`

```bash

;
; BIND data file for local loopback interface
;
$TTL    604800
@       IN      SOA     ns1.amkdaw.local. root.amkdaw.local. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.amkdaw.local.
50      IN      PTR     dns.amkdaw.local.
100     IN      PTR     gitlab.amkdaw.local.
150     IN      PTR     web.amkdaw.local.
200     IN      PTR     ftp.amkdaw.local.
114     IN      PTR     amkcli.amkdaw.local.

```

## 0.2. CLIENTE

Conexiones de red > Conexión cableada 1 > Ajustes de IPv4
```text
	Médodo: Manual
	Dirección: 192.168.206.114
	Máscara de red: 24
	Puerta de enlace: 192.168.206.50
	Servidores DNS: 192.168.206.50
	Dominios de búsqueda: amkdaw.local
```

comprobar en cliente que se tiene conexión: `nslookup canonical.com`

# 1. INSTALACIÓN Y CONFIGURACIÓN DE OPENLDAP

## ESTO SE HACE EN SERVIDOR

## 1.0. CAMBIO NOMBRES
Cambio de nombre al servidor: `sudo hostnamectl set-hostname ldapserver.amkdaw.local`

Cambio de nombre al host: `sudo nano /etc/hosts`
```bash
127.0.0.1 localhost
127.0.1.1 ldapserver.amkdaw.local ldapserver
192.168.206.50 ldapserver.amkdaw.local ldapserver

```

## 1.2. INSTALACIÓN
(ignorar) Actualizar los repositorios `sudo apt update -y && sudo apt upgrade -y && sudo apt dist-upgrade -y`

Instalación: `sudo apt install slapd ldap-utils -y`

Contraseña administrador: `kitoko`
Confirmar contraseña: `kitoko`

## 1.2. CONFIGURACIÓN

Realizar configuración básica: `sudo dpkg-reconfigure slapd`

Omit OpenLdap server configuration? <No>

DNS Domain name: `amkdaw.local`

Organization name: `amkdaw`

Administrator password: `kitoko`

Confirm password: `kitoko`

Do you want the database to be removed when slapd is purged? <Yes>

Move old database? <Yes>

Si todo ha salido bien debería salir en pantalla:
```bash
Backing uo /etc/ldap/slapd.d ... ... done.
...
Creating initial configuration... done.
Creating LDAP directory... done.
```
Comprobación de instalación: `sudo slapcat`
```bash
dn: dc=amkdaw,dc=local
objectClass: top
objectClass: dcObject
objectClass: organization
o: amkdaw
dc: amkdaw
structuralObjectClass: organization
entryUUID: 16b62930-93d3-1040-88e3-c37566ed9d5f
creatorsName: cn=admin,dc=amkdaw,dc=local
createTimestamp: 20260201160201Z
entryCSN: 20260201160201.290092Z#000000#000#000000
modifiersName: cn=admin,dc=amkdaw,dc=local
modifyTimestamp: 20260201160201Z

```

# 2. ARCHIVOS LDIF
## 2.1. AGREGAR OUs
crear archivo: `sudo nano ou.ldif`
comando: `sudo ldapadd -x -D cn=admin,dc=amkdaw,dc=local -W -f ou.ldif`

## 2.2. AGREGAR GRPs
crear archivo: `sudo nano grp.ldif`
comando: `sudo ldapadd -x -D cn=admin,dc=amkdaw,dc=local -W -f grp.ldif`

## 2.3. AGREGAR USRs
crear contraseña: `sudo slappasswd`
copiar hash: `{SSHA}bAS0TS42S4Z0+iDpCojZlTsWhK+mkpY+`
crear archivo: `sudo nano usr.ldif`
comando: `sudo ldapadd -x -D cn=admin,cd=amkdaw,dc=local -W -f usr.ldif`

## 2.4. MODIFICAR ENTRADAS
comando: `ldapmodify -x -D cn=admin,dc=amkdaw,dc=local -W -f mdf.ldif`

## 2.5. ELIMINAR ENTRADAS
comando: `ldapdelete -x -W -D 'cn=admin,dc=amkdaw,dc=local' "uid=usuario,ou=empleados,dc=amkdaw,dc=local"`

## 2.5. PLANTILLAS

### 2.5.1. UNIDADES ORGANIZATIVAS (OU.LDIF)
```text
dn: ou=empleados,dc=amkdaw,dc=local		#
objectClass: top											#
objectClass: organizationalUnit				#
ou: empleados													#

```
#### 2.5.2. SUB-UNIDAD ORGANIZATIVA (OU)

```text
dn: ou=desarollo,ou=departamentos,dc=amkdaw,dc=local		#
objectClass: top																				#
objectClass: organizationalUnit													#
ou: desarrollo																					#

```

### 2.5.3. GRUPOS (GRP.LDIF)
```text
dn: cn=users,ou=groups,dc=amkdaw,dc=local		#
objectClass: top														#
objectClass: posixGroup											#
gidNumber: 10000														#
cn: users																		#

```

### 2.5.4. USUARIOS (USR.LDIF)
```text
dn: uid=usuario,ou=empleados,dc=amkdaw,dc=local												#
objectClass: top																											#
objectClass: posixAccount																							#
objectClass: inetOrgPerson																						#
cn: Nombre Usuario																										#
sn: Usuario																														#
givenName: nomUsu-User																								#
uid: usuario																													#
departmentNumber: ou=desarrollo,ou=departamentos,dc=amkdaw,dc=local		#
uidNumber: 2000																												#
gidNumber: 10000																											#
homeDirectory: /home/usuario																					#
loginShell: /bin/bash																									#
userPassword: {SSHA}bAS0TS42S4Z0+iDpCojZlTsWhK+mkpY+									#
mail: nombre.usuario@amkdaw.local																				#

```

### 2.5.5. MODIFICACIONES(MDF.LDIF)
```text
### MODIFICAR CORREO
dn: uid=usuario,ou=empleados,dc=amkdaw,dc=local
changetype: modify
replace: mail
mail: nuevoNombre.usuario@amkdaw.local

### AGREGAR TELEFONO _ > 111222331
dn: uid=usuario,ou=empleados,dc=amkdaw,dc=local
changetype: modify
add: telephoneNumber
telephoneNumber: 111222331

### AGREGAR DESCRIPCION GRUPO SALES
dn: cn=usuarios,ou=groups,dc=amkdaw,dc=local
changetype: modify
replace: description
description: Nueva descripcion para usuarios

```

# 3. EJEMPLOS CONSULTAS
 ```bash
	## List all users in the development department
ldapsearch -xLLL -b "dc=amkdaw,dc=local" "(departmentNumber=*,ou=desarrollo,ou=departmentos,dc=amkdaw,dc=local)"

## Search users with UID greater than 1000
ldapsearch -xLLL -b "dc=amkdaw,dc=local" "(uidNumber>=1000)"

## Show all system administrators
ldapsearch -xLLL -b "dc=amkdaw,dc=local" "(cn=empleados)"

## Query specific user information
ldapsearch -xLLL -b "dc=amkdaw,dc=local" "(uid=usuario)"

## Count total number of entries in the directory
ldapsearch -xLLL -b "dc=amkdaw,dc=local" dn | grep '^dn:' | wc -l
 ```

# 4. INSTALACIÓN Y CONFIGURACIÓN EN CLIENTE
## SOLO EN CLIENTE

## 4.1. INSTALACIÓN
Instalar paquetes: `sudo apt-get install libnss-ldap libpam-ldap ldap-utils -y`
### IMPORTANTE: la estructura es (ldap://)direccionip(/) dos barras antes de la ip y una barra después
LDAP server Uniform Resource Identifier: `ldap://192.168.206.50/`

Distinguished name of the search base: `dc=amkdaw,dc=local`

LDAP version to use: `3`

Make local root Database admin: <Yes>

Does the LDAP database require login? <No>

LDAP account for root: `cd=admin,dc=amkdaw,dc=local`

LDAP root account password: `kitoko`

De haber algún error o no funcionar, volver a realizar la configuración: `sudo dpkg-reconfigure ldap-auth-config`

## 4.2. CONFIGURACIÓN

Cambiar la configuración de nsswitch: `sudo nano /etc/nsswitch.conf`

```bash
...
passwd:		files	ldap
group:		files	ldap
shadow:		files	ldap
gshadow:	files
...

```

Comprobación para ver si se muestran los usuarios ldap: `sudo getent passwd`
### DE NO SALIR NADA, COMPROBAR EL PASO ANTERIOR (4.1)

agregar línea en common-session: `sudo nano /etc/pam.d/common-session`
```bash
...
session optional       pam_mkhomedir.so
session optional       pam_mkhomedir.so skel=/etc/skel umask=077
# end of pam-auth-update config

```

Comprobar funcionamiento: `ldapsearch -x -H ldap://192.168.206.50 -b "dc=amkdaw,dc=local"`

## 4.3. PASOS FINALES
Activar el inicio de sesión manual desde:
Ventana de inicio de sesión > Usuarios > Lista de usuarios > __Permitir el inicio de sesión manual*__

Identificación con el usuario creado: `sudo su - usuario`
muestra en pantalla:
```bash
cliente@cliente-VirtualBox:~$ sudo su - usuario
Creando directorio «/home/usuario».
usuario@cliente:~$

```