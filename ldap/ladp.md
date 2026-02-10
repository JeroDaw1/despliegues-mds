# Preparar nuestra LDAP

## Configuración del servidor LDAP

Modificar el archivo `sudo nano /etc/netplan/50-cloud-init.yaml`:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      #dhcp4: true
      addresses:
        - 10.0.2.207/24
      routes:
        - to: default
          via: 10.0.2.2
      nameservers:
        addresses:
          - 10.0.2.207
        search: [jgsdaw.local]
    enp0s8:
      #dhcp4: true
      addresses:
        - 192.168.207.50/24
```

- enp0s3:
  - Addresses: se obtiene con el comando `ip a` en la máquina DNS.
  - Routes/via: se obtiene con el comando `ip route` en la máquina DNS.
    - Da 10.2.1.254 (para named.conf.options) via 10.0.2.2 con DHCP4 = true.
  - Nameservers/addresses: se obtiene con el comando `resolvectl` en la máquina DNS.
- enp0s8:
  - Addresses: se le asigna a la máquina DNS.

Modificar el archivo `sudo nano /etc/bind/named.conf.local`:

```bash
//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

zone "jgsdaw.local" {
        type master;
        file "/etc/bind/zonas/db.jgsdaw.local";
};

zone "207.168.192.in-addr.arpa" {
        type master;
        file "/etc/bind/zonas/db.207.168.192.in-addr.arpa";
};

```

Modificar el archivo `sudo nano /etc/bind/named.conf.options`:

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
        allow-query { localhost; 192.168.207.0/24; };

        forwarders {
                10.2.1.254;
        };

        //========================================================================
        // If BIND logs error messages about the root key being expired,
        // you will need to update your keys.  See https://www.isc.org/bind-keys
        //========================================================================
        dnssec-validation no;

        //listen-on-v6 { any; };
};
```

Comprobación de conexión: `nslookup google.com`

Si no funciona, reiniciar el servicio: `sudo systemctl restart bind9`.
Comprobar estado: `sudo systemctl status bind9`.

Modificar el archivo `sudo nano /etc/bind/zonas/db.jgsdaw.local`:

```bash
;
; BIND data file for local loopback interface
;
$TTL    604800
@       IN      SOA     ns1.jgsdaw.local. root.jgsdaw.local. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.
ns1     IN      A       192.168.207.50
dns     IN      A       192.168.207.50
gitlab  IN      A       192.168.207.100
web     IN      A       192.168.207.150
ftp     IN      A       192.168.207.200
jgscli  IN      A       192.168.207.114
git     IN      CNAME   gitlab
server  IN      CNAME   dns
```

Modificar el archivo `sudo nano /etc/bind/zonas/db.207.168.192.in-addr.arpa`:

```bash
;
; BIND data file for local loopback interface
;
$TTL    604800
@       IN      SOA     ns1.jgsdaw.local. root.jgsdaw.local. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.jgsdaw.local.
50      IN      PTR     dns.jgsdaw.local.
100     IN      PTR     gitlab.jgsdaw.local.
150     IN      PTR     web.jgsdaw.local.
200     IN      PTR     ftp.jgsdaw.local.
114     IN      PTR     emscli.jgsdaw.local.
```

## Configuración del cliente

- Red/Conexiones de red/Conexión cableada/Ajustes de IPv4:
  - Dirección: 192.168.207.114
  - Máscara de red: 24
  - Puerta de enlace: 192.168.207.50
  - Servidores DNS: 192.168.207.50
  - Dominios de búsqueda: jgsdaw.local

Reiniciar la conexión cableada.

## Configurar el hostname

Modificar el archivo `sudo hostnamectl set-hostname ldapserver.jgsdaw.local`.

Modificar el archivo `sudo nano /etc/hosts`:

```bash
127.0.0.1       localhost
127.0.0.1       ldapserver.jgsdaw.local ldapserver
192.168.207.50  ldapserver.jgsdaw.local ldapserver

# The following lines are desirable for IPv6 capable hosts
...
```

## Estructura jerárquica

```bash
└── dc=jgsdaw,dc=local
    ├── ou=departments
    │   ├── cn=system
    │   │   ├── uid=admin1
    │   │   └── uid=admin2
    │   ├── cn=backend
    │   │   └── uid=dev1
    │   ├── cn=frontend
    │   │   └── uid=dev2
    │   └── cn=mobile
    │       └── uid=dev3
    ├── ou=employees
    │   └── cn=sales
    │       └── uid=sales1
    ├── ou=groups
    └── ou=services
        └── cn=operations
            ├── uid=ops1
            └── uid=ops2
```

## Instalar LDAP

Ejecutar los siguientes comandos uno a uno:

```bash
sudo apt update -y && sudo apt upgrade -y && sudo apt dist-upgrade -y
sudo apt install slapd ldap-utils -y
```

Aparece el asistente de instalación de OpenLDAP y nos pedirá una contraseña: `jgsdaw`.
Hay que repetir la contraseña.

Terminar la configuración mencionada arriba pero pidiendo todos los datos:

```bash
sudo dpkg-reconfigure slapd
```

Omit OpenLDAP server configuration? `No`
DNS domain name: `jgsdaw.local`
Organization name: `jgsdaw.local`
Administrator password: `jgsdaw`
Confirm password: `jgsdaw`
Do you want the database to be removed when slapd is purged? `Yes`
Move old database? `Yes`

Comprobar instalación:

```bash
sudo slapcat
```

## Iniciar la estructura del directorio

Crear Unidades Organizativas:

```bash
sudo nano 01-estructura-base.ldif
```

```bash
dn: ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: organizationalUnit
ou: departments

dn: ou=employees,dc=jgsdaw,dc=local
objectClass: top
objectClass: organizationalUnit
ou: employees

dn: ou=groups,dc=jgsdaw,dc=local
objectClass: top
objectClass: organizationalUnit
ou: groups

dn: ou=services,dc=jgsdaw,dc=local
objectClass: top
objectClass: organizationalUnit
ou: services
```

Añadir la información a la base de datos OpenLDAP:

```bash
sudo ldapadd -x -D cn=jgsdaw,dc=jgsdaw,dc=local -W -f 01-estructura-base.ldif
```

Contraseña: `jgsdaw`

Comprobar la estructura:

```bash
sudo slapcat
```

## Añadir grupos

Crear grupos:

```bash
sudo nano 02-grupos.ldif
```

```bash
dn: cn=system,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixGroup
gidNumber: 10000
cn: system

dn: cn=backend,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixGroup
gidNumber: 10001
cn: backend

dn: cn=frontend,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixGroup
gidNumber: 10002
cn: frontend

dn: cn=mobile,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixGroup
gidNumber: 10003
cn: mobile

dn: cn=sales,ou=employees,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixGroup
gidNumber: 10004
cn: sales

dn: cn=operations,ou=services,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixGroup
gidNumber: 10005
cn: operations
```

Guardar los grupos:

```bash
sudo ldapadd -x -D cn=jgsdaw,dc=jgsdaw,dc=local -W -f 02-grupos.ldif
```

Contraseña: `jgsdaw`

Comprobar los grupos:

```bash
sudo slapcat
```

## Añadir usuarios

Crear contraseña encriptada para los usuarios:

```bash
sudo slappasswd -s "jgsdaw"
```

Copiar la salida y guardarla.

Crear usuarios:

```bash
sudo nano 03-usuarios.ldif
```

```bash
# Systems - admin1
dn: uid=admin1,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameAdmin1
sn: SurnameAdmin1
givenName: admin1
uid: admin1
mail: admin1@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: departments
uidNumber: 2000
gidNumber: 10000
homeDirectory: /home/admin1
loginShell: /bin/bash

# Systems - admin2
dn: uid=admin2,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameAdmin2
sn: SurnameAdmin2
givenName: admin2
uid: admin2
mail: admin2@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: departments
uidNumber: 2001
gidNumber: 10000
homeDirectory: /home/admin2
loginShell: /bin/bash

# Backend - dev1
dn: uid=dev1,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameDev1
sn: SurnameDev1
givenName: dev1
uid: dev1
mail: dev1@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: departments
uidNumber: 2002
gidNumber: 10001
homeDirectory: /home/dev1
loginShell: /bin/bash

# Frontend - dev2
dn: uid=dev2,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameDev2
sn: SurnameDev2
givenName: dev2
uid: dev2
mail: dev2@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: departments
uidNumber: 2003
gidNumber: 10002
homeDirectory: /home/dev2
loginShell: /bin/bash

# Mobile - dev3
dn: uid=dev3,ou=departments,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameDev3
sn: SurnameDev3
givenName: dev3
uid: dev3
mail: dev3@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: departments
uidNumber: 2004
gidNumber: 10003
homeDirectory: /home/dev3
loginShell: /bin/bash

# Sales - sales1
dn: uid=sales1,ou=employees,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameSales1
sn: SurnameSales1
givenName: sales1
uid: sales1
mail: sales1@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: employees
uidNumber: 2005
gidNumber: 10004
homeDirectory: /home/sales1
loginShell: /bin/bash

# Operations - ops1
dn: uid=ops1,ou=services,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameOps1
sn: SurnameOps1
givenName: ops1
uid: ops1
mail: ops1@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: services
uidNumber: 2006
gidNumber: 10005
homeDirectory: /home/ops1
loginShell: /bin/bash

# Operations - ops2
dn: uid=ops2,ou=services,dc=jgsdaw,dc=local
objectClass: top
objectClass: posixAccount
objectClass: inetOrgPerson
cn: NameOps2
sn: SurnameOps2
givenName: ops2
uid: ops2
mail: ops2@jgsdaw.com
userPassword: {SSHA}TWWnxuBaXt1Hx9ohEXqOJPqXZAgm9lwc
ou: services
uidNumber: 2007
gidNumber: 10005
homeDirectory: /home/ops2
loginShell: /bin/bash
```

Se guardan los usuarios:

```bash
sudo ldapadd -x -D cn=jgsdaw,dc=jgsdaw,dc=local -W -f 03-usuarios.ldif
```

<!-- Puede ser cn=admin -->

Contraseña: `jgsdaw`

Comprobar los usuarios:

```bash
sudo slapcat
```

Búsqueda en el directorio:

```bash
ldapsearch -xLLL -b "dc=jgsdaw,dc=local" uid=ops2 sn givenName cn
```

Muestra:

```bash
dn: uid=ops2,ou=services,dc=jgsdaw,dc=local
cn: NameOps2
sn: SurnameOps2
givenName: ops2
```
