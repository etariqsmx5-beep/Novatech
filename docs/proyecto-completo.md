# NOVATECH – Memoria completa del proyecto

**Curso:** SMX2  
**Proyecto:** NovaTech  
**Tipo de proyecto:** Tienda online de productos informáticos con asistente de recomendación

[← Volver a la página principal y al índice](../README.md#1-índice)

---

## 2. Introducción - ¿Qué estamos haciendo?

NovaTech es una tienda online de productos informáticos donde los usuarios podrán consultar diferentes productos, como ordenadores, componentes, periféricos y otros dispositivos.

El objetivo principal es facilitar la búsqueda y elección de productos, especialmente para las personas que no tienen muchos conocimientos de informática. Para ello, la tienda contará con un asistente de recomendación que ayudará a los usuarios a encontrar productos adecuados a sus necesidades y a su presupuesto.

Además, el proyecto incluye la infraestructura necesaria para su funcionamiento, como una base de datos, un servidor web, una red protegida por un firewall y un sistema de copias de seguridad.


---

[↑ Volver al índice](../README.md#1-índice)

## 3. Briefing de ideas

### 3.1 Idea seleccionada

**Título del proyecto:** NovaTech

NovaTech será una tienda online de productos informáticos. En ella se podrán consultar diferentes productos como ordenadores, componentes, periféricos y otros dispositivos.

Tendrá un asistente de recomendación que ayudará al usuario a encontrar un producto según sus necesidades y su presupuesto.

[↑ Volver al índice](../README.md#1-índice)

### 3.2 Justificación

Hemos elegido esta idea porque muchas personas quieren comprar productos informáticos, pero no entienden bien todas sus características técnicas.

Con NovaTech queremos hacer que la búsqueda y elección de productos sea más sencilla y fácil de entender. Por eso, proponemos una tienda con información clara, categorías organizadas y un asistente que ayude a elegir según las necesidades y el presupuesto de cada usuario

[↑ Volver al índice](../README.md#1-índice)

### 3.3 Objetivos

#### Objetivo principal

Diseñar y desarrollar una tienda online de productos informáticos que facilite la búsqueda y elección de productos, especialmente para personas con pocos conocimientos técnicos.

#### Objetivos específicos

- Organizar los productos informáticos por categorías.

- Incorporar un buscador y filtros para localizar productos.

- Mostrar información clara y comprensible sobre cada producto.

- Diseñar un asistente que recomiende productos según las necesidades y el presupuesto del usuario.

- Diseñar una base de datos para almacenar la información de los productos.

- Planificar la infraestructura de red y los servidores necesarios para el proyecto.

- Aplicar medidas de seguridad y establecer un sistema de copias de seguridad.

[↑ Volver al índice](../README.md#1-índice)

### 3.4 Público objetivo

El proyecto está dirigido principalmente a personas que quieren comprar productos informáticos pero no tienen muchos conocimientos técnicos.

También puede servir a usuarios que saben qué necesitan hacer, pero no saben qué características debe tener el producto que necesitan.

[↑ Volver al índice](../README.md#1-índice)

### 3.5 Módulos del ciclo relacionados

Los módulos de SMX que están relacionados con nuestro proyecto son:

- **Redes Locales:** para diseñar y configurar la red del proyecto.

- **Sistemas Operativos:** para instalar y configurar los sistemas de los servidores y máquinas virtuales.

- **Montaje y mantenimiento de equipos:** para conocer y trabajar con el hardware necesario.

- **Digitalización:** para trabajar con herramientas digitales y la organización del proyecto.

[↑ Volver al índice](../README.md#1-índice)

### 3.6 Materiales físicos

Para realizar el proyecto necesitaremos:

- Ordenadores.
- Servidor o máquinas virtuales.
- Switch.
- Router/firewall.
- Cables de red.
- Discos o almacenamiento para las copias de seguridad.

[↑ Volver al índice](../README.md#1-índice)

### 3.7 Materiales lógicos

Necesitaremos:

- Windows y/o Linux.
- VirtualBox para las máquinas virtuales.
- HTML, CSS y JavaScript.
- PHP.
- MySQL.
- Apache o NGINX.
- DNS y DHCP.
- pfSense para el firewall.
- GitHub para guardar y documentar el proyecto.
- Trello para organizar las tareas.

[↑ Volver al índice](../README.md#1-índice)

### 3.8 Recursos

Para realizar el proyecto utilizaremos diferentes plataformas y recursos relacionados con el desarrollo web, las bases de datos, las redes y la virtualización.

#### Webgrafía

- **MDN Web Docs:** documentación y tutoriales de HTML, CSS y JavaScript.

- **PHP Documentation:** documentación oficial de PHP.

- **MySQL Documentation:** documentación oficial de MySQL.

- **Apache:** documentación del servidor web Apache.

- **VirtualBox:** documentación sobre virtualización y máquinas virtuales.

- **pfSense:** documentación sobre firewall y configuración de redes.

- **GitHub Docs:** documentación para trabajar con GitHub y gestionar el proyecto.

#### Vídeos y tutoriales

También utilizaremos tutoriales y vídeos educativos para aprender y resolver dudas sobre:

- Desarrollo web.
- HTML, CSS y JavaScript.
- PHP y MySQL.
- Redes y configuración de servidores.
- DNS y DHCP.
- Virtualización con VirtualBox.
- Configuración de pfSense.


---

[↑ Volver al índice](../README.md#1-índice)

## 4. Arquitectura del software

### 4.1 Matriz de requisitos y funcionalidades


| ID | Prioridad | Objetivo | Funcionalidad | Disparador | Fecha entrega | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| ID0 | Media | Registrar usuarios | Crear cuentas y permitir el inicio de sesión mediante LDAP | Registrarse/Iniciar sesión | 20/12/2026 | Pendiente |
| ID1 | Alta | Mostrar la tienda  | Mostrar categorías, productos destacados y navegación principal | Entrar en la web  | 23/12/2026 | Pendiente |
| ID2 | Alta | Consultar productos | Mostrar el catálogo con imágenes, nombres, descripciones y precios. | Ver productos | 25/12/2026 | Pendiente |
| ID3 | Alta | Buscar productos | Buscar productos por nombre o categoría | Buscar | 28/12/2026 | Pendiente |
| ID4 | Alta | Filtrar productos | Mostrar productos según la categoría, el presupuesto y las necesidades del cliente | Aplicar filtros | 30/12/2026 | Pendiente |
| ID5 | Media | Ordenar productos | Ordenar productos según la opción elegida | Ordenar por | 05/01/2027 | Pendiente |
| ID6 | Alta | Ver detalles del producto | Mostrar las características, imágenes y precio del producto | Ver producto | 08/01/2027 | Pendiente |
| ID7 | Alta | Ayudar al cliente | Recomendar productos según el uso previsto y el presupuesto | Ver recomendación | 12/01/2027 | Pendiente |
| ID8 | Media | Cambiar las respuestas | Borrar las respuestas del asistente y empezar de nuevo | Reiniciar respuestas | 15/01/2027 | Pendiente|
| ID9 | Alta | Añadir productos | Añadir productos al carrito y comprobar si hay existencias | Añadir al carrito | 18/01/2027 | Pendiente |
| ID10 | Alta | Gestionar el carrito | Cambiar la cantidad de productos o eliminarlos del carrito | Botones +, - y eliminar | 20/01/2027| Pendiente |
| ID11 | Alta | Calcular el precio total | Calcular el precio de los productos, el envío y el total | Modificar el carrito | 22/01/2027 | Pendiente |
| ID12 | Media | Recomendar accesorios | Mostrar accesorios relacionados con el producto | Ver producto | 24/01/2027 | Pendiente |
| ID13 | Media | Guardar direcciones | Guardar las direcciones de envío del cliente | Guardar dirección | 26/01/2027 | Pendiente |
| ID14 | Media | Gestionar pedidos| Guardar el pedido, los productos, las cantidades y el estado | Confirmar pedido | 27/01/2027 | Pendiente |
| ID15 | Media | Gestionar pagos | Guardar el importe, la forma de pago y el estado del pago realizado | Confirmar pago | 01/02/2027 | Pendiente |
| ID16 | Baja | Adaptar la web | Permitir que la web se vea correctamente en distintos dispositivos | Entrar desde otro dispositivo | 04/02/2027 | Pendiente |

[↑ Volver al índice](../README.md#1-índice)

### 4.2 Arquitectura del sistema

**Arquitectura prevista del proyecto.** La tienda seguirá un modelo cliente-servidor:

1. El usuario accederá a NovaTech desde un navegador.
2. El servidor web Apache recibirá las peticiones HTTP/HTTPS.
3. PHP procesará la lógica de la aplicación: búsquedas, filtros, recomendaciones y pedidos.
4. MySQL almacenará los productos, categorías, usuarios, carritos y pedidos.
5. Los servicios de red (AD DS, DNS, DHCP y pfSense) proporcionarán identidad, resolución de nombres, asignación de direcciones y protección de la infraestructura.

En la fase actual se está trabajando en la infraestructura de red. No se debe presentar Apache, PHP, MySQL ni el asistente de recomendación como servicios terminados hasta que estén instalados y probados.

```mermaid
flowchart TD
    U["Usuario / navegador"] --> WEB["Apache - servidor web"]
    WEB --> PHP["PHP - lógica de NovaTech"]
    PHP --> DB[("MySQL - base de datos")]
    PHP --> REC["Filtros y recomendaciones"]
    NET["pfSense + DNS + DHCP + AD DS"] -. "Servicios de infraestructura" .-> WEB
```

[↑ Volver al índice](../README.md#1-índice)


### 4.3 Comunicación entre componentes

La comunicación prevista será la siguiente:

- **Navegador → Apache:** el cliente solicita la página web mediante HTTP o HTTPS.
- **Apache → PHP:** Apache ejecuta el código PHP para procesar la petición.
- **PHP → MySQL:** PHP consulta o actualiza los datos de productos, usuarios, carritos y pedidos.
- **PHP → navegador:** la aplicación devuelve la página o los resultados solicitados.
- **Infraestructura:** DNS permitirá localizar los servidores por nombre; DHCP asignará la configuración IP de los clientes; pfSense controlará el tráfico entre las redes.

Este esquema describe el funcionamiento previsto. Las conexiones se marcarán como implementadas cuando existan pruebas de funcionamiento.

[↑ Volver al índice](../README.md#1-índice)


## 5. Tecnologías a utilizar


| Componente del sistema | Tecnología o framework | Versión | Puerto | Descripción de uso o requisitos | Enlace a documentación |
| --- | --- | --- | --- | --- | --- |
| Hardware | Ordenadores y máquinas virtuales | - | No | Alojar los servidores y clientes | |
| Virtualización | Oracle VirtualBox | 7.x | No | Crear y gestionar máquinas virtuales | [VirtualBox](https://www.virtualbox.org) |
| Sistema operativo del servidor | Ubuntu server | 24.04 LTS | No | Alojar Apache, PHP, MYSQL y el servicio de Backup | [Ubuntu](https://ubuntu.com/server) |
| Sistema operativo del servidor | Windows server | 2022 | No | Instalar ADDS, DNS Y DHCP | [Windows Server](https://learn.microsoft.com/es-es/windows-server/)  |
| Sistema operativo del cliente | Windows| 10 | No | Acceder a la web  realizar pruebas | [Windows](https://www.microsoft.com/windows/) |
| Interfaz de usuario (Frontend) | HTML y CSS | HTML5, CSS3 |  80/443 mediante Apache | Crear el diseño y los elementos interactivos de la web | [MDN](https://developer.mozilla.org/es/) |
| Lógica de negocio (Backend) | PHP | 8.3 | 80/443 mediante Apache | Procesar búsquedas, formularios, recomendaciones y pedidos  | [PHP](https://www.php.net/docs.php) |
| Servidor web |  Apache | 2.4 | TCP 80/443 | Alojar y mostrar la página web de NovaTech | [Apache](https://httpd.apache.org/docs/2.4/) |
| Base de datos | MySQL Server  | 8.0 | TCP 3306 | Almacenar productos, clientes, categorías, pedidos y pagos |  [MySQL](https://dev.mysql.com/doc/) |
| Sistema gestor de base de datos | MYSQL Workbench | 8.0.x | TCP 3306 | Diseñar, administrar y consultar la base de datos |  [Workbench](https://dev.mysql.com/doc/workbench/en/) |



### 5.1 Servicios de red


| Servicio | Tecnología | Versión | Puerto | Descripción de uso | Documentación |
| --- | --- | --- | --- | --- | --- |
| DNS | Windows DNS Server | 2022 | TCP/UDP 53 | Resolver los nombres de dominio en direcciones IP. | [DNS](https://learn.microsoft.com/es-es/windows-server/networking/dns/dns-overview) |
| DHCP | Windows DHCP Server | 2022 | UDP 67/68 | Asignar automáticamente direcciones IP a los clientes. | [DHCP](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server) |
| AD DS | Active Directory | 2022 | 88, 389, 445 y otros | Gestionar los usuarios, grupos y equipos del dominio. | [AD DS](https://learn.microsoft.com/es-es/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) |
| LDAP | Active Directory LDAP/LDAPS | LDAP v3 | TCP 389/636 | Permitir la autenticación de los usuarios mediante el directorio. | [LDAP](https://learn.microsoft.com/es-es/windows-server/identity/ad-ds/configure-ldap-signing-certificates) |
| Firewall | pfSense CE | 2.9.2 | Según servicio | Proteger la red y controlar las conexiones entre las zonas. | [pfSense](https://docs.netgate.com/pfsense/en/latest/) |
| FTPS | vsftpd | 3.0.x | TCP 21 y rango pasivo | Transferir archivos de forma cifrada al servidor. | [vsftpd](https://security.appspot.com/vsftpd.html) |
| SSH | OpenSSH | 9.6.x | TCP 22 | Administrar los servidores Linux remotamente. | [OpenSSH](https://www.openssh.com/) |
| Copias de seguridad | rsync, mysqldump y cron | Según paquete instalado | TCP 22 mediante SSH | Realizar y guardar copias de seguridad de los archivos y de la base de datos. | [rsync](https://rsync.samba.org/) |
| Copias de seguridad | Cobian Reflector y mysqldump | Según versión instalada | TCP 22 (SFTP) | Realizar copias de seguridad automáticas de los archivos de la web y de las exportaciones de la base de datos. | [Cobian Reflector](https://www.cobiansoft.com/) |

[↑ Volver al índice](../README.md#1-índice)

### 5.2 Requisitos de hardware

La tabla distingue entre los valores comprobados mediante capturas y los recursos que siguen siendo una previsión de diseño.

| Máquina virtual | Sistema operativo | Procesador | RAM | Disco duro | Red | Estado de los datos |
|---|---|---:|---:|---:|---|---|
| VM Cliente | Windows 10 | 2 vCPU (previsto) | 4 GB (previsto) | 50 GB (previsto) | CLIENTES | Previsto |
| VM AD DS / DNS | Windows Server 2022 | Por comprobar | 4 GB (previsto) | 50 GB (previsto) | GESTIÓN | VM existente; comprobar recursos reales |
| VM DHCP | Windows Server 2022 | Por comprobar | **2 GB** | **40 GB** | Host-Only / GESTIÓN | RAM y disco observados en VirtualBox |
| VM Base de datos | Ubuntu Server 24.04 | 2 vCPU (previsto) | 2 GB (previsto) | 30 GB (previsto) | GESTIÓN | Previsto |
| VM Servidor web | Ubuntu Server 24.04 | 2 vCPU (previsto) | 2 GB (previsto) | 30 GB (previsto) | DMZ | Previsto |
| VM Backup | Windows Server 2022 | 2 vCPU (previsto) | 4 GB (previsto) | 50 GB + almacenamiento (previsto) | BACKUP | Previsto |
| VM Firewall | pfSense CE 2.9.2 | **1 vCPU** | **1 GB** | **16 GB** | Actualmente NAT + Host-Only GESTIÓN | Valores observados en VirtualBox |

**Nota:** la VM DHCP muestra 2048 MB de RAM y un disco virtual de 40 GB. En la captura no se puede comprobar el número de vCPU, por eso aparece como «Por comprobar». pfSense se documenta con 1 vCPU, 1024 MB y 16 GB según sus capturas. Las demás cifras son recursos previstos, no evidencias de máquinas terminadas.

[↑ Volver al índice](../README.md#1-índice)


## 6. Red

### a. Diagrama de la red

**Diagrama lógico previsto de NovaTech.** En la fase documentada, pfSense ya conecta la WAN de VirtualBox NAT con la red GESTIÓN. Las redes CLIENTES, DMZ y BACKUP forman parte del diseño y se configurarán posteriormente.

```mermaid
flowchart TB
    EXT["Internet / VirtualBox NAT"] --> WAN["WAN pfSense - DHCP"]
    WAN --> FW["NOVATECH_PFSENSE<br/>pfSense CE 2.9.2"]
    FW --> MG["GESTIÓN<br/>192.168.20.0/24"]
    FW -. "Pendiente de configurar" .-> CL["CLIENTES<br/>192.168.10.0/24"]
    FW -. "Pendiente de configurar" .-> DMZ["DMZ<br/>192.168.30.0/24"]
    FW -. "Pendiente de configurar" .-> BK["BACKUP<br/>192.168.40.0/24"]
    MG --> DC["DC01 / AD DS + DNS<br/>192.168.20.11 (previsto)"]
    MG --> DHCP["DHCP01<br/>192.168.20.10"]
    CL --> CLIENT["Equipo cliente (pendiente)"]
    DMZ --> WEB["Servidor web (previsto)"]
    MG --> DB["MySQL (previsto)"]
    BK --> BACK["Servidor de backup (previsto)"]
```

[↑ Volver al índice](../README.md#1-índice)

### b. Mapa físico

La infraestructura se ejecuta en un ordenador físico que utiliza Oracle VirtualBox. Las máquinas virtuales se conectan mediante adaptadores de red virtuales:

- **WAN:** Adaptador 1 de pfSense conectado a NAT de VirtualBox.
- **GESTIÓN:** Adaptador Host-Only compartido por pfSense y los servidores internos.
- **CLIENTES, DMZ y BACKUP:** redes internas previstas para separar los equipos cliente, el servidor web y las copias de seguridad.

En la fase actual se ha comprobado el acceso desde el ordenador físico a pfSense a través del adaptador Host-Only. Las otras redes se deben documentar con capturas cuando se creen y conecten.

[↑ Volver al índice](../README.md#1-índice)

### c. Mapa lógico

| Zona | Red / máscara | Puerta de enlace pfSense | Equipos o servicios | Estado |
|---|---|---|---|---|
| WAN | Dirección dinámica de VirtualBox NAT | Asignada por NAT | Conexión exterior | Configurada |
| GESTIÓN | 192.168.20.0/24 | 192.168.20.1 | DHCP01 .10; DC01/DNS .11 | En configuración |
| CLIENTES | 192.168.10.0/24 | 192.168.10.1 | Equipos cliente | Pendiente |
| DMZ | 192.168.30.0/24 | 192.168.30.1 | Servidor web | Pendiente |
| BACKUP | 192.168.40.0/24 | 192.168.40.1 | Servidor de copias | Pendiente |

Los servidores tendrán direcciones estáticas. El ámbito DHCP de CLIENTES asignará direcciones de **192.168.10.100 a 192.168.10.200**. Como el servidor DHCP está en GESTIÓN y los clientes en otra subred, se necesitará DHCP Relay en pfSense cuando la interfaz CLIENTES esté creada.

Las rutas internas se generarán al configurar las interfaces correspondientes en pfSense. No se indican rutas estáticas adicionales porque todavía no se ha documentado que sean necesarias.

[↑ Volver al índice](../README.md#1-índice)

## 7. Web

### d. Diseño

El diseño visual de NovaTech se ha trabajado en Figma. Se puede consultar el archivo del proyecto desde este enlace:

[Ver el diseño de NovaTech en Figma](https://www.figma.com/design/PxMAjdW4qr5AVm0PDkqlrd/Novatech-proyecto-Bhavit-i-Eeman?node-id=0-1)

Para completar este apartado de la memoria, falta incorporar una breve explicación de la estructura de la página, los colores, la tipografía y los elementos principales del diseño.

[↑ Volver al índice](../README.md#1-índice)

### e. Mockup

[Marco+Board+Bhavit+y+Eeman.pdf](https://github.com/user-attachments/files/35216187/Marco%2BBoard%2BBhavit%2By%2BEeman.pdf)

[↑ Volver al índice](../README.md#1-índice)

### f. Mapa de navegabilidad

**Pendiente de incorporar:** añadir el diagrama que muestre las páginas de NovaTech y las relaciones de navegación entre la página principal, el catálogo, los detalles de producto, el asistente de recomendaciones y el carrito.

[↑ Volver al índice](../README.md#1-índice)

### g. Base de datos

**Pendiente de incorporar:** añadir el diagrama entidad-relación o el modelo de tablas de MySQL, con las entidades principales y sus relaciones. La memoria no debe indicar que la base de datos está implementada hasta que exista una prueba de instalación y consulta.



[↑ Volver al índice](../README.md#1-índice)

## 8. Servicios explicados de forma sencilla

### h. pfSense

#### Guía de uso: pfSense

#### 1. Introducción al servicio

En NovaTech utilizamos pfSense Community Edition como firewall y router para conectar las redes internas y controlar el tráfico entre ellas.

En la primera fase se han configurado la conexión WAN y la interfaz GESTIÓN.

#### 2. ¿Qué es pfSense?

pfSense es un sistema basado en FreeBSD que proporciona funciones de firewall, enrutamiento y servicios de red.

#### 3. ¿Por qué es necesario en NovaTech?

NovaTech tendrá diferentes segmentos de red: GESTIÓN, CLIENTES, DMZ y BACKUP. pfSense permitirá controlar la comunicación entre estas redes y la conexión exterior.

Por ejemplo, los clientes podrán acceder a la web mediante reglas específicas, mientras que la base de datos no deberá estar expuesta directamente a Internet.

#### 4. ¿Dónde hay información oficial?

- [Netgate – Instalar pfSense](https://docs.netgate.com/pfsense/en/latest/install/install-pfsense.html)
- [Netgate – Asistente de instalación](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html)
- [Netgate – Asistente de configuración (Setup Wizard)](https://docs.netgate.com/pfsense/en/latest/config/setup-wizard.html)
- [Netgate – Bloqueo de redes privadas en WAN](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html)
- [Netgate – Modo del DNS Resolver](https://docs.netgate.com/pfsense/en/latest/services/dns/resolver-modes.html)
- [Netgate – Configuración de interfaces](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html)
- [Netgate – Credenciales predeterminadas](https://docs.netgate.com/pfsense/en/latest/usermanager/defaults.html)
- [Netgate – DHCP Relay](https://docs.netgate.com/pfsense/en/latest/services/dhcp/relay.html)

#### 5. Extras

##### 5.1. WAN

WAN es la interfaz que conecta el firewall con la red exterior. En este laboratorio utiliza VirtualBox NAT y recibe la configuración IP automáticamente mediante DHCP.

##### 5.2. LAN

LAN conecta pfSense con la red interna GESTIÓN.

##### 5.3. DHCP

En este diseño, DHCP se ejecutará en un Windows Server independiente. Por eso el servidor DHCP de pfSense está desactivado en la interfaz GESTIÓN.

##### 5.4. DHCP Relay

En una fase posterior, pfSense reenviará las peticiones DHCP de CLIENTES al servidor Windows DHCP01 (**192.168.20.10**) situado en GESTIÓN. Para activar DHCP Relay, el servicio DHCP Server de pfSense debe estar desactivado en todas las interfaces.

#### 6. Instalación

##### 6.1. Detalles reales de la máquina virtual

| Campo | Configuración |
|---|---|
| Nombre en VirtualBox | NOVATECH_PFSENSE |
| Sistema operativo | pfSense CE 2.9.2 |
| RAM | 1024 MB |
| CPU | 1 vCPU |
| Disco virtual | 16 GB |
| Sistema de archivos elegido | ZFS |
| Esquema de particiones | GPT |
| Adaptador 1 | NAT, WAN |
| Adaptador 2 | Host-Only, GESTIÓN |

Los valores se han contrastado con las capturas y la configuración mostrada en VirtualBox. El instalador mostró ZFS y GPT; la documentación refleja la selección real.

##### 6.2. Pasos a seguir

###### Paso 1. Crear o reutilizar la máquina virtual

En VirtualBox crear o reutilizar **NOVATECH_PFSENSE**.

Configurar 1024 MB de RAM y un disco virtual de 16 GB. Seleccionar FreeBSD de 64 bits como tipo de sistema.

###### Paso 2. Configurar los adaptadores

**Adaptador 1:** habilitado, conectado a NAT y con el cable conectado.

**Adaptador 2:** habilitado, conectado a Host-Only, seleccionar el adaptador Host-Only utilizado para GESTIÓN y marcar Cable conectado.

En la instalación inicial solo se habilitaron WAN y GESTIÓN. El Adaptador 3 se habilita posteriormente para la red CLIENTES, siguiendo el apartado 7.

###### Paso 3. Conectar el instalador

Conectar el archivo ISO de Netgate desde **Configuración > Almacenamiento > Unidad óptica**.

Iniciar la VM y seleccionar **Install**.

###### Paso 4. Configurar WAN

Asignar como WAN la interfaz que corresponde al Adaptador 1 de VirtualBox.

Seleccionar **DHCP (client)** para que VirtualBox NAT entregue la IP, gateway y DNS automáticamente.

No configurar PPPoE ni introducir credenciales de usuario.

###### Paso 5. Configurar GESTIÓN / LAN

Asignar como LAN la interfaz que corresponde al Adaptador 2.

- Modo: STATIC.
- Dirección: **192.168.20.1/24**.
- DHCPD Enabled: **false**.
- VLAN: desactivada.

La puerta de enlace de GESTIÓN será **192.168.20.1**.

###### Paso 6. Instalar Community Edition

Cuando el instalador indique que no hay una suscripción Plus activa, seleccionar **Install CE**.

Seleccionar **pfSense CE 2.9.2 (current)** en la pantalla de versiones.

###### Paso 7. Seleccionar disco y particiones

Seleccionar únicamente el disco virtual de 16 GB de NOVATECH_PFSENSE.

En el laboratorio se seleccionó:

- Sistema de archivos: ZFS.
- Esquema de particiones: GPT.

Confirmar el disco virtual y dejar finalizar la instalación.

###### Paso 8. Comprobar el primer arranque

Después de reiniciar y retirar el ISO, comprobar en la consola:

| Interfaz | Dirección observada |
|---|---|
| WAN (em0) | 10.0.2.15/24, recibida por DHCP |
| LAN (em1) | 192.168.20.1/24 |

La dirección WAN puede cambiar porque VirtualBox NAT la entrega automáticamente.

###### Paso 9. Configurar el adaptador Host-Only del portátil

En el ordenador físico, abrir **Windows + R > ncpa.cpl**.

Editar IPv4 del adaptador Host-Only:

| Parámetro | Valor |
|---|---|
| IP | 192.168.20.254 |
| Máscara | 255.255.255.0 |
| Gateway | Vacío |
| DNS | Vacío |

No modificar el adaptador Wi-Fi.

###### Paso 10. Comprobar conectividad y acceso web

En CMD del portátil:

```cmd
ping 192.168.20.1
```

Las capturas muestran respuestas correctas.

Después abrir **https://192.168.20.1**.

El navegador puede avisar de un certificado autofirmado. En este laboratorio local, comprobar que la dirección es la del firewall y continuar con la excepción del navegador.

###### Paso 11. Completar el asistente inicial

**Estado actual: pendiente de completar en la máquina virtual.** Las capturas demuestran que se llegó a la primera pantalla del asistente, pero no demuestran que se haya finalizado ni que se haya cambiado la contraseña de administración. No se debe marcar esta tarea como completada hasta realizar y comprobar los pasos siguientes.

Si se cerró el asistente, se puede volver a abrir desde el menú superior de pfSense:

**System > Setup Wizard**

El asistente se puede volver a ejecutar desde el propio panel web. Antes de empezar, comprobar que el navegador está conectado a **https://192.168.20.1** y que se tiene la contraseña actual de **admin**.

**Pantalla 1. Bienvenida**

1. En la pantalla inicial, pulsar **Next**.
2. En la pantalla de información de soporte de Netgate, pulsar **Next** para comenzar la configuración.

**Pantalla 2. General Information**

Introducir:

| Campo | Valor |
|---|---|
| Hostname | pfsense |
| Domain | novatech.test |
| Primary DNS Server | Dejar vacío |
| Secondary DNS Server | Dejar vacío |
| Override DNS | Mantener activado |

El dominio novatech.test coincide con el dominio interno que ya utiliza NovaTech. No crear un dominio nuevo.

Los campos DNS pueden quedar vacíos porque el DNS Resolver de pfSense funciona por defecto en modo *resolver*: consulta directamente a los servidores raíz y autoritativos, sin necesitar servidores DNS de reenvío. Como WAN utiliza DHCP, también puede recibir servidores DNS dinámicos. Mantener **Override DNS** activo permite que los DNS recibidos por WAN sustituyan a los configurados manualmente, si los hubiera.

Pulsar **Next**.

**Pantalla 3. NTP / Time Server**

| Campo | Valor |
|---|---|
| Time server hostname | Mantener 2.pfsense.pool.ntp.org |
| Timezone | Europe/Madrid |

Pulsar **Next**.

**Pantalla 4. WAN Configuration**

Seleccionar:

| Campo | Valor |
|---|---|
| WAN Type | **DHCP** |
| MAC Address | Vacío |
| MTU | Vacío |
| MSS | Vacío |
| DHCP Hostname | Vacío |

No seleccionar **STATIC**, PPPoE ni PPTP. VirtualBox NAT ya entregó a WAN la dirección dinámica **10.0.2.15/24** en la captura de la consola.

En la parte inferior, revisar estas dos opciones:

- **Block RFC1918 Private Networks:** desmarcarla para este laboratorio, porque la WAN recibe una dirección privada de VirtualBox NAT (**10.0.2.15**). Esta opción filtra tráfico que entra por WAN con direcciones de origen privadas; no cambia la IP de WAN.
- **Block Bogon Networks:** mantener el valor predeterminado.

Pulsar **Next**.

**Pantalla 5. LAN Configuration**

Mantener exactamente:

| Campo | Valor |
|---|---|
| LAN IP Address | **192.168.20.1** |
| Subnet Mask | **/24 (255.255.255.0)** |

No sustituirlo por 192.168.1.1 ni por otra dirección. El portátil Host-Only y DHCP01 utilizan la red GESTIÓN 192.168.20.0/24.

Pulsar **Next**.

**Pantalla 6. Set Admin Password**

Introducir una contraseña nueva y segura en:

- **Admin Password**
- **Admin Password AGAIN**

No utilizar pfsense como contraseña. Guardar la nueva contraseña en un lugar seguro. No incluirla en GitHub ni en las capturas.

Pulsar **Next**.

**Pantalla 7. Reload y Finish**

1. Revisar el resumen de configuración.
2. Pulsar **Reload**.
3. Esperar a que pfSense aplique los cambios y recargue los servicios.
4. Cuando aparezca la pantalla de acceso, iniciar sesión con el usuario **admin** y la contraseña nueva.
5. En la pantalla final del asistente, pulsar **Finish**.

Si se pierde temporalmente la página durante Reload, esperar a que vuelva a responder y acceder otra vez a **https://192.168.20.1**. No reinstalar pfSense por este motivo.

**Comprobación posterior del asistente**

Después de iniciar sesión:

- Abrir **Status > Interfaces** y comprobar WAN con dirección DHCP (la dirección puede cambiar; en la captura anterior era **10.0.2.15/24**).
- Comprobar LAN con **192.168.20.1/24**.
- Abrir **Services > DHCP Server > LAN** y comprobar que el servidor DHCP de pfSense sigue desactivado en GESTIÓN.
- Cerrar sesión y volver a entrar con la nueva contraseña.

**Capturas que faltan para cerrar esta tarea:** la pantalla de General Information, zona horaria, WAN DHCP, LAN, recarga/finalización y la verificación posterior de las interfaces y el DHCP de LAN. No fotografiar ni guardar la contraseña.

###### Paso 12. Comprobar DHCP en pfSense

Después de terminar el asistente, entrar en:

**Services > DHCP Server > LAN**

Comprobar que la opción **Enable DHCP server on LAN interface** permanece desactivada. No activar DHCP en GESTIÓN: el servidor Windows **DHCP01 (192.168.20.10)** será el encargado de prestar el servicio DHCP.

Esta comprobación debe hacerse después de Reload, aunque antes de ejecutar el asistente la consola ya mostraba **DHCPD Enabled: false**.

#### 7. Configuración de pfSense para la red CLIENTES

##### 7.1. Objetivo y direccionamiento

La red CLIENTES se utilizará para conectar la máquina virtual Windows 10 de los usuarios. pfSense actuará como puerta de enlace y controlará el tráfico entre CLIENTES, GESTIÓN y la WAN.

| Parámetro | Valor previsto |
|---|---|
| Nombre de la interfaz | CLIENTES |
| Red | 192.168.10.0/24 |
| Dirección de pfSense | 192.168.10.1/24 |
| Máscara | 255.255.255.0 |
| Puerta de enlace de los equipos | 192.168.10.1 |
| Asignación de direcciones | Servidor DHCP01 de Windows, en GESTIÓN (192.168.20.10), mediante DHCP Relay |

En esta fase solo se configura CLIENTES. Las redes DMZ y BACKUP quedan fuera del alcance de este apartado y se documentarán más adelante.

##### 7.2. Conectar CLIENTES en VirtualBox

Para mantener separadas las redes, pfSense y el equipo Windows cliente deben estar conectados a la misma red interna de VirtualBox, con el nombre exacto **CLIENTES**.

En la máquina virtual **NOVATECH_PFSENSE**:

1. Apagar la máquina virtual antes de modificar sus adaptadores.
2. Mantener sin cambios el Adaptador 1 (NAT, WAN) y el Adaptador 2 (Host-Only, GESTIÓN).
3. Habilitar el Adaptador 3.
4. Seleccionar **Red interna** y asignar el nombre **CLIENTES**.
5. Marcar **Cable conectado**.

En la máquina virtual **NOVATECH_CLIENTES**:

1. Abrir **Configuración > Red > Adaptador 1**.
2. Seleccionar **Red interna**.
3. Escribir exactamente **CLIENTES** como nombre de la red.
4. Marcar **Cable conectado**.

La captura de VirtualBox compartida para NOVATECH_CLIENTES muestra Windows 10 (64 bits), 2048 MB de RAM y un disco de 25 GB. También muestra inicialmente el Adaptador 1 conectado a NAT; por tanto, debe guardarse una nueva captura después de cambiarlo a la red interna CLIENTES. No modificar los adaptadores WAN ni GESTIÓN de pfSense.

##### 7.3. Asignar la interfaz en pfSense

Después de habilitar el Adaptador 3 y arrancar pfSense:

1. Abrir **Interfaces > Assignments**.
2. Localizar el puerto de red nuevo que corresponda al Adaptador 3. Comprobar el nombre que muestra pfSense; no asumirlo sin verificarlo.
3. Añadir ese puerto como nueva interfaz.
4. Abrir la interfaz nueva, habilitarla y establecer su descripción como **CLIENTES**.
5. Configurar IPv4 como **Static IPv4** y asignar **192.168.10.1/24**.
6. Guardar y aplicar los cambios.
7. Abrir **Status > Interfaces** y comprobar que CLIENTES aparece activa con la dirección indicada.

Las interfaces existentes WAN y GESTIÓN deben conservar sus valores: WAN mediante DHCP en NAT y GESTIÓN en **192.168.20.1/24**.

##### 7.4. Reglas de firewall de CLIENTES

Las reglas de esta interfaz se definirán según las comunicaciones que necesite el equipo cliente. Se debe aplicar el principio de mínimo acceso: permitir únicamente los servicios necesarios y evitar reglas generales que permitan cualquier protocolo y cualquier destino sin justificación.

La captura recibida de **Firewall > Rules > CLIENTES** muestra una regla IPv4 TCP con origen y destino configurados como cualquier dirección (`*`) y un aviso de cambios pendientes de aplicar. Esa captura no demuestra que la política final esté revisada ni probada. Antes de dar por terminada esta parte, revisar la regla, documentar su finalidad y comprobar el resultado de cada permiso.

No se debe considerar terminada la configuración de firewall únicamente porque la regla aparezca en la tabla. Las pruebas desde el equipo cliente se documentarán una vez configuradas la interfaz y la conectividad.

##### 7.5. DHCP para los equipos CLIENTES

El servicio DHCP continuará alojado en el servidor Windows **DHCP01 (192.168.20.10)**. No se debe activar simultáneamente el servidor DHCP de pfSense para esta misma red.

Cuando CLIENTES esté configurada, se preparará **DHCP Relay** en pfSense para reenviar las solicitudes DHCP de la red **192.168.10.0/24** al servidor **192.168.20.10**. Después se comprobará desde NOVATECH_CLIENTES que recibe una dirección del ámbito previsto (**192.168.10.100–192.168.10.200**), la puerta de enlace **192.168.10.1** y el DNS interno **192.168.20.11**.

##### 7.6. Capturas que se deben incorporar

Añadir las capturas reales de esta fase cuando cada paso esté completado:

1. VirtualBox de NOVATECH_PFSENSE, Adaptador 3 habilitado y conectado a la red interna CLIENTES.
2. VirtualBox de NOVATECH_CLIENTES, Adaptador 1 conectado a la red interna CLIENTES.
3. **Interfaces > Assignments**, mostrando WAN, GESTIÓN y CLIENTES.
4. Configuración de la interfaz CLIENTES, mostrando **192.168.10.1/24**.
5. **Status > Interfaces**, mostrando CLIENTES activa.
6. **Firewall > Rules > CLIENTES**, con las reglas finales revisadas y aplicadas.
7. NOVATECH_CLIENTES: resultado de `ipconfig /all` después de DHCP Relay.
8. Pruebas de conectividad desde el cliente, por ejemplo hacia **192.168.10.1** y los servicios internos que estén autorizados.

No insertar capturas de configuración prevista como si fueran pruebas de una configuración ya terminada. No incluir contraseñas ni información sensible.


#### 8. Capturas

Las capturas de esta sección están insertadas directamente en la memoria mediante adjuntos de GitHub. Actualmente no existe una carpeta física **docs/capturas/PFSENSE/** en el repositorio.

- PFSENSE-01-vm-settings.png: recursos de la máquina.

<img width="774" alt="Máquina virtual NOVATECH_PFSENSE: recursos, captura 1 de 2" src="https://github.com/user-attachments/assets/c63c2e71-9f53-4b80-a2a8-875e1bfe3755"  loading="eager" />

<img width="361" alt="Máquina virtual NOVATECH_PFSENSE: detalles de configuración, captura 2 de 2" src="https://github.com/user-attachments/assets/2a93b170-cf8e-4764-9185-4774951b651f"  loading="eager" />

- PFSENSE-02-adapters.png: WAN NAT y GESTIÓN Host-Only.
  
<img width="796" alt="Adaptador de red NAT para la interfaz WAN de pfSense" src="https://github.com/user-attachments/assets/a3b5071a-a37e-4164-b847-0f0bfbdd2e41"  loading="eager" />

<img width="959" alt="Adaptador de red Host-Only para la red GESTIÓN" src="https://github.com/user-attachments/assets/e9d36149-0305-4a29-b0cb-b6d02f779906"  loading="eager" />


- PFSENSE-03-wan-dhcp.png: selección de DHCP para la interfaz WAN.

<img width="458" alt="Configuración final de WAN en modo DHCP (cliente)" src="https://github.com/user-attachments/assets/12304706-10a2-456b-ac32-b2ad5cc98cb3"  loading="eager" />


- PFSENSE-04-lan-gestion.png: LAN 192.168.20.1/24 y DHCPD desactivado.

<img width="377" alt="Interfaz LAN de pfSense con dirección 192.168.20.1/24, captura 1 de 3" src="https://github.com/user-attachments/assets/15a6a70c-99f0-4d40-9209-19ba669638db"  loading="eager" />

<img width="398" alt="Configuración de DHCPD desactivado en GESTIÓN, captura 2 de 3" src="https://github.com/user-attachments/assets/a5ee81a5-7ddf-4b9e-b1ba-e5003847f24f"  loading="eager" />

<img width="445" alt="Detalles de la configuración LAN de GESTIÓN, captura 3 de 3" src="https://github.com/user-attachments/assets/92615134-51a0-4f29-9aa1-42df722bfd8f"  loading="eager" />


- PFSENSE-05-install-ce.png: selección de Install CE.

<img width="391" alt="Instalador de pfSense con la opción Install CE seleccionada" src="https://github.com/user-attachments/assets/093022a1-fd00-4aa5-a278-33cac98387c3"  loading="eager" />

- PFSENSE-06-version-2.9.2.png: versión instalada.

<img width="401" alt="Versión instalada de pfSense CE 2.9.2" src="https://github.com/user-attachments/assets/b89c34d6-9a93-4b07-b874-b10778cc11e5"  loading="eager" />

- PFSENSE-07-zfs-gpt.png: sistema de archivos y particiones seleccionados.

<img width="383" alt="Selección del sistema de archivos ZFS, captura 1 de 2" src="https://github.com/user-attachments/assets/de59a024-3d84-4d42-bb58-21857c0e20d2"  loading="eager" />

<img width="374" alt="Selección del esquema de particiones GPT, captura 2 de 2" src="https://github.com/user-attachments/assets/ef6b2160-b7e3-4cfa-be1c-9a08cdbebb3c"  loading="eager" />

- PFSENSE-08-console-interfaces.png: consola con WAN y LAN.

<img width="398" alt="Consola de pfSense con las interfaces WAN y LAN" src="https://github.com/user-attachments/assets/b99f4f3d-85c5-4a64-a9a4-b58c5231de62"  loading="eager" />

- PFSENSE-09-hostonly-ip.png: Host-Only del portátil en 192.168.20.254.

<img width="703" alt="Adaptador Host-Only del portátil, captura 1 de 2" src="https://github.com/user-attachments/assets/28a530de-4a09-4e90-a915-aaec70c8af94"  loading="eager" />

<img width="299" alt="Configuración IPv4 del Host-Only del portátil en 192.168.20.254, captura 2 de 2" src="https://github.com/user-attachments/assets/2c538795-ea86-49d5-af0a-1ce4dccb1505"  loading="eager" />

- PFSENSE-10-ping.png: ping correcto a 192.168.20.1.

<img width="425" alt="Prueba de conectividad mediante ping a 192.168.20.1" src="https://github.com/user-attachments/assets/1b3bb488-907d-4ce5-9668-7561bd73de52"  loading="eager" />

- PFSENSE-11-login.png: inicio de sesión web.

<img width="557" alt="Inicio de sesión en el panel web de pfSense, captura 1 de 2" src="https://github.com/user-attachments/assets/23f220af-2b4b-4f43-8f04-f5ebb72e69b7"  loading="eager" />

<img width="660" alt="Inicio de sesión en el panel web de pfSense, captura 2 de 2" src="https://github.com/user-attachments/assets/4d401ca2-888a-4643-9bec-528e7f172a51"  loading="eager" />

- PFSENSE-12-setup-wizard.png: primera pantalla del asistente

<img width="398" alt="Primera pantalla del asistente de configuración de pfSense" src="https://github.com/user-attachments/assets/db3787a0-dc1f-4b20-b5b1-54fbe6c81ee1"  loading="eager" />

**Capturas adicionales compartidas junto con el asistente** (se conservan como evidencia complementaria):

<img width="809" height="494" alt="Captura complementaria 1 del proceso de configuración de pfSense" src="https://github.com/user-attachments/assets/0b4ace9e-309d-49c3-bb27-55eb3773c015"  loading="eager" />

<img width="506" height="371" alt="Captura complementaria 2 del proceso de configuración de pfSense" src="https://github.com/user-attachments/assets/9981e9d3-8f81-468f-9bc5-9b2e4a922210"  loading="eager" />

<img width="442" height="361" alt="Captura complementaria 3 del proceso de configuración de pfSense" src="https://github.com/user-attachments/assets/02c67d66-51c9-497c-969f-5c5972e63f5e"  loading="eager" />

<img width="451" height="368" alt="Captura complementaria 4 del proceso de configuración de pfSense" src="https://github.com/user-attachments/assets/0a7aa536-50cc-4390-9bc3-b9ba1c989ecc"  loading="eager" />

<img width="451" height="368" alt="Captura complementaria 5 del proceso de configuración de pfSense" src="https://github.com/user-attachments/assets/ffb41d83-b91d-4710-844b-cdc32d3785f2"  loading="eager" />

<img width="761" height="500" alt="Captura complementaria 6 del proceso de configuración de pfSense" src="https://github.com/user-attachments/assets/0dac095e-1eab-4311-a240-873ad146a31f"  loading="eager" />

<img width="450" height="237" alt="image" src="https://github.com/user-attachments/assets/cd5c08a6-d931-495a-b902-5b3d825df15d" />

<img width="344" height="493" alt="image" src="https://github.com/user-attachments/assets/087a76ba-0453-402d-957d-227645c8e045" />

<img width="611" height="382" alt="image" src="https://github.com/user-attachments/assets/5e3ed3bc-b140-446f-b52d-16c16f50eaf6" />

<img width="611" height="391" alt="image" src="https://github.com/user-attachments/assets/4a7ae2ad-72fa-4ec4-972d-386a82f8e5dc" />

<img width="781" height="478" alt="image" src="https://github.com/user-attachments/assets/351c2e40-83d2-4e36-8a02-6cedca5aedfc" />

<img width="419" height="389" alt="image" src="https://github.com/user-attachments/assets/44f15f54-30f9-4d51-a55a-35af9ac36950" />

<img width="435" height="154" alt="image" src="https://github.com/user-attachments/assets/d3e64063-a06b-4fdb-84eb-18e0cf7b2999" />




#### 9. Resultado actual

**Estado según las evidencias disponibles en el repositorio:**

| Elemento | Estado |
|---|---|
| pfSense CE 2.9.2 instalado | Comprobado en las capturas |
| VM NOVATECH_PFSENSE | Comprobada: 1 vCPU, 1024 MB RAM, disco 16 GB |
| Disco / particiones | ZFS y GPT seleccionados |
| Adaptador 1 / WAN | NAT de VirtualBox |
| Adaptador 2 / GESTIÓN | Host-Only |
| WAN | DHCP; la consola mostró 10.0.2.15/24 en la captura |
| LAN / GESTIÓN | 192.168.20.1/24 |
| DHCP de pfSense en GESTIÓN | Desactivado en la evidencia de configuración inicial |
| Host-Only del portátil | 192.168.20.254/24 |
| Conectividad hacia pfSense | Ping correcto y acceso al panel web comprobados |
| Setup Wizard | Primera pantalla documentada; finalización no demostrada |
| Contraseña administrativa nueva | Pendiente de demostrar |
| CLIENTES | En configuración; la interfaz, las reglas y la conectividad deben quedar verificadas con las capturas del apartado 7 |
| DMZ / BACKUP | Fuera del alcance de esta fase; se configurarán y documentarán más adelante |
| Reglas de firewall entre redes | Pendientes de diseñar, configurar y probar |
| DHCP Relay | Pendiente |

La dirección **10.0.2.15/24** es la dirección observada en una captura, no una IP fija. VirtualBox NAT puede asignar otra dirección en una conexión posterior.

#### 10. Incidencias

##### Incidencia 1. Primeros intentos de configuración de WAN

Durante los primeros intentos se seleccionaron modos WAN que no correspondían a la configuración definitiva de este laboratorio. Se conservan estas capturas como historial de la incidencia; no deben interpretarse como la configuración final. La WAN definitiva utiliza **DHCP (client)**, y la consola muestra que recibió **10.0.2.15/24**.

**Captura del primer intento con WAN en modo STATIC:**

<img width="458" alt="Incidencia: primer intento de configuración de WAN con modo STATIC; no es la configuración final" src="https://github.com/user-attachments/assets/b3da60c4-1dc0-4a8b-a08f-9888d7e4c207"  loading="eager" />

**Captura de otro intento inicial de modo WAN, antes de dejar DHCP como configuración final:**

<img width="458" alt="Incidencia: intento inicial de configuración de WAN antes de seleccionar DHCP" src="https://github.com/user-attachments/assets/3a8673df-94e0-433a-906c-c801493b0e6a"  loading="eager" />

**Corrección aplicada:** seleccionar **DHCP (client)** en WAN. La captura de selección DHCP y la dirección WAN que aparece en la consola documentan el resultado final.

##### Pendiente. Finalizar el asistente y cambiar la contraseña

La evidencia disponible muestra que se abrió la primera pantalla del asistente, pero no demuestra que se haya completado ni que la contraseña administrativa se haya cambiado. El asistente se puede volver a abrir desde **System > Setup Wizard**. Esta tarea debe realizarse directamente en la máquina virtual antes de considerar terminada la configuración inicial.

[↑ Volver al índice](../README.md#1-índice)

### i. DNS

#### Guía de uso: DNS

#### 1. Introducción al servicio

En NovaTech utilizamos DNS para que los equipos puedan localizar los servidores mediante nombres en lugar de recordar sus direcciones IP.

El servidor DNS se alojará en Windows Server 2022 junto con Active Directory Domain Services (AD DS), siguiendo el esquema de red del proyecto.

El dominio interno previsto es **novatech.test**.

#### 2. ¿Qué es DNS?

DNS significa *Domain Name System* o Sistema de Nombres de Dominio. Es un servicio que traduce los nombres de los equipos y servidores a direcciones IP.

Ejemplo: **dc01.novatech.test → 192.168.20.11**.

#### 3. ¿Por qué es necesario en NovaTech?

NovaTech tendrá varios servidores con funciones diferentes: Active Directory, DHCP, MySQL, servidor web y copias de seguridad. DNS permite localizar estos equipos mediante nombres.

Además, Active Directory necesita DNS para que los equipos del dominio puedan localizar el controlador de dominio y sus servicios.

#### 4. ¿Dónde hay información oficial?

- [Microsoft Learn – Instalar y configurar DNS Server](https://learn.microsoft.com/es-es/windows-server/networking/dns/quickstart-install-configure-dns-server)
- [Microsoft Learn – DNS y Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [Microsoft Learn – Instalar Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)

#### 5. Extras

##### 5.1. Registros DNS

| Tipo | Función |
|---|---|
| A | Relaciona un nombre con una dirección IPv4. |
| AAAA | Relaciona un nombre con una dirección IPv6. |
| CNAME | Crea un alias de otro nombre. |
| MX | Identifica servidores de correo. |
| PTR | Permite resolver una dirección IP a un nombre. |

En NovaTech utilizaremos principalmente registros A.

##### 5.2. Zona DNS

Una zona DNS contiene los registros de los equipos y servidores de un dominio. Nuestra zona principal será **novatech.test**.

##### 5.3. Relación entre DNS y AD DS

AD DS utiliza DNS para localizar el controlador de dominio y otros servicios. Por eso el controlador de dominio debe tener una dirección IP estática y una configuración DNS correcta.

#### 6. Instalación

##### 6.1. Detalles de la máquina virtual

| Campo | Configuración |
|---|---|
| Nombre en VirtualBox | NOVATECH_ADDS Y DNS |
| Sistema operativo | Windows Server 2022 |
| RAM de referencia | 4096 MB; comprobar la configuración real |
| CPU | Comprobar en VirtualBox |
| Disco | Mantener el disco de la VM existente |
| Red | GESTIÓN |
| IP prevista | 192.168.20.11 |
| Dominio | novatech.test |

**Importante:** se reutilizará la máquina virtual existente. Si ya está promocionada como controlador de dominio, no volver a crear el bosque ni renombrar el controlador de dominio sin un procedimiento de migración.

##### 6.2. Pasos a seguir

###### Paso 1. Comprobar la máquina existente

Iniciar la VM de AD DS/DNS y ejecutar:

```cmd
hostname
ipconfig /all
```

Comprobar que el dominio **novatech.test** existe en Active Directory Users and Computers y que aparece la zona DNS en DNS Manager.

###### Paso 2. Conectar la VM a GESTIÓN

Apagar Windows Server de forma normal. En VirtualBox abrir **NOVATECH_ADDS Y DNS > Configuración > Red > Adaptador 1**.

Seleccionar el mismo adaptador Host-Only utilizado por la interfaz GESTIÓN de pfSense. Marcar Cable conectado. No modificar la configuración del adaptador Wi-Fi físico.

###### Paso 3. Configurar la IP estática

Abrir **Windows + R > ncpa.cpl**. Entrar en las propiedades IPv4 del adaptador Ethernet.

| Parámetro | Valor |
|---|---|
| IP | 192.168.20.11 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.20.1 |
| DNS preferido | 192.168.20.11 |

La dirección 192.168.20.1 corresponde a pfSense GESTIÓN. El DNS preferido del controlador de dominio apunta a sí mismo.

###### Paso 4. Comprobar la zona DNS

Abrir **Server Manager > Tools > DNS**.

1. Expandir el servidor.
2. Abrir **Forward Lookup Zones**.
3. Comprobar que existe la zona **novatech.test**.

Si el servidor ya está promocionado como controlador de dominio, no repetir la promoción.

###### Paso 5. Comprobar o actualizar el registro A

Dentro de la zona **novatech.test**, localizar el registro del controlador de dominio. El nombre real debe coincidir con el resultado del comando hostname.

Comprobar que su dirección apunta a **192.168.20.11**. Si la dirección anterior era la del laboratorio Host-Only antiguo, actualizar el registro para que coincida con la nueva IP de GESTIÓN.

###### Paso 6. Registrar y limpiar DNS

En CMD como administrador:

```cmd
ipconfig /registerdns
ipconfig /flushdns
```

###### Paso 7. Probar DNS

Utilizar el nombre real del servidor. Si su hostname es DC01:

```cmd
nslookup dc01.novatech.test 192.168.20.11
```

Resultado esperado: el nombre se resuelve a **192.168.20.11**.

#### 7. Capturas DNS

Las capturas siguientes se conservan en el orden en que se añadieron. Se ha mantenido cada imagen original y se ha corregido su texto alternativo para identificarla mejor.

<img width="618" alt="Captura de DNS 01" src="https://github.com/user-attachments/assets/cafcce82-d27a-491b-831c-8c2c254ca1e4"  loading="eager" />


<img width="395" alt="Captura de DNS 02" src="https://github.com/user-attachments/assets/2c2a3d3b-7b97-4766-9b4a-aec0402324ab"  loading="eager" />


<img width="314" alt="Captura de DNS 03" src="https://github.com/user-attachments/assets/8a366716-d50f-4ddd-9bb1-2585574d79d5"  loading="eager" />


<img width="449" alt="Captura de DNS 04" src="https://github.com/user-attachments/assets/a9116867-6846-4e4f-8c60-f00a4c0e43a4"  loading="eager" />


<img width="449" alt="Captura de DNS 05" src="https://github.com/user-attachments/assets/e4baacb0-c663-4d04-a8af-08b8b6f89f57"  loading="eager" />


<img width="446" alt="Captura de DNS 06" src="https://github.com/user-attachments/assets/9bac5c1e-73af-4a7c-a9b9-aecc18ce0cd5"  loading="eager" />


<img width="467" alt="Captura de DNS 07" src="https://github.com/user-attachments/assets/599af7d4-a567-4342-8ff9-287bac1d13e2"  loading="eager" />


<img width="461" alt="Captura de DNS 08" src="https://github.com/user-attachments/assets/0323da01-b8b8-4d0a-8530-274d7102c5ee"  loading="eager" />


<img width="473" alt="Captura de DNS 09" src="https://github.com/user-attachments/assets/fa02656c-f2a6-40c1-ac84-c35cfdd2dffa"  loading="eager" />


<img width="490" alt="Captura de DNS 10" src="https://github.com/user-attachments/assets/628cd3f9-df06-4dc9-bbb0-8520f40882c0"  loading="eager" />


##### Nombres recomendados para guardar las evidencias

Guardar las evidencias en **docs/capturas/DNS/**.

- DNS-01-server-manager.png: Server Manager con el servidor.
- DNS-02-domain.png: dominio visible en Active Directory Users and Computers.
- DNS-03-static-ip.png: configuración IPv4 de GESTIÓN.
- DNS-04-zone.png: zona novatech.test en DNS Manager.
- DNS-05-record-a.png: registro A del controlador de dominio.
- DNS-06-nslookup.png: resultado correcto de nslookup.

#### 8. Incidencias

Se documentarán los problemas reales que aparezcan durante la adaptación de la IP, la zona DNS o los registros. Para cada incidencia se indicará el problema, el mensaje, la causa comprobada o probable, la solución y el resultado.

#### 9. Estado actual

La VM de AD DS/DNS ya existía antes de preparar pfSense. La adaptación y verificación final de su dirección en GESTIÓN, así como las capturas de la zona y la prueba DNS con **192.168.20.11**, están pendientes.

[↑ Volver al índice](../README.md#1-índice)

### j. DHCP

#### Guía de uso: DHCP

#### 1. Introducción al servicio

En NovaTech utilizamos DHCP para asignar automáticamente direcciones IP y otros parámetros de red a los equipos cliente.

La máquina virtual **NOVATECH_DHCP** tiene Windows Server 2022, está conectada a GESTIÓN y aparece en las capturas con la dirección estática **192.168.20.10**. El rol DHCP está instalado, pero aún falta completar su configuración posterior, autorizar el servidor en el dominio y crear el ámbito de CLIENTES.

#### 2. ¿Qué es DHCP?

DHCP significa *Dynamic Host Configuration Protocol*. Es un protocolo que asigna automáticamente a los dispositivos una dirección IP, una máscara de subred, una puerta de enlace, servidores DNS y un sufijo DNS.

#### 3. ¿Por qué es necesario en NovaTech?

DHCP evita configurar manualmente cada ordenador cliente. Reduce errores y facilita la administración de la red.

En NovaTech el servidor DHCP se encuentra en GESTIÓN (**192.168.20.10**) y entregará direcciones a los equipos de CLIENTES (**192.168.10.0/24**). Como el servidor y los clientes están en subredes distintas, necesitaremos configurar DHCP Relay en pfSense.

#### 4. ¿Dónde hay información oficial?

- [Microsoft Learn – Instalar y configurar DHCP Server](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server)
- [Microsoft Learn – Eventos del servidor DHCP](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-server-events)
- [Netgate – DHCP Relay en pfSense](https://docs.netgate.com/pfsense/en/latest/services/dhcp/relay.html)

#### 5. Extras

##### 5.1. Funcionamiento de DHCP: DORA

1. **Discover:** el cliente busca un servidor DHCP.
2. **Offer:** el servidor ofrece una dirección IP.
3. **Request:** el cliente solicita la dirección ofrecida.
4. **Acknowledge:** el servidor confirma la asignación.

##### 5.2. Ámbito DHCP

Un ámbito DHCP define la subred y el rango de direcciones que el servidor puede asignar a los clientes. Para NovaTech crearemos un ámbito IPv4 llamado **NOVATECH-CLIENTES**.

##### 5.3. DHCP Relay

Las solicitudes DHCP de los clientes son mensajes de difusión (*broadcast*) y normalmente no atraviesan routers. pfSense tendrá que recibirlas en la interfaz CLIENTES y reenviarlas al servidor DHCP **192.168.20.10**.

**Importante:** pfSense no permite usar DHCP Server y DHCP Relay al mismo tiempo. Antes de activar DHCP Relay se debe desactivar el servidor DHCP de pfSense en todas las interfaces.

#### 6. Instalación y configuración

##### 6.1. Detalles de la máquina virtual (comprobados con las capturas)

| Campo | Configuración observada |
|---|---|
| Nombre en VirtualBox | NOVATECH_DHCP |
| Sistema operativo | Windows Server 2022 (64-bit) |
| RAM | 2048 MB |
| CPU | No se distingue en las capturas |
| Disco virtual | 40 GB |
| Adaptador de red | Adaptador 1: Host-Only, conectado a GESTIÓN |
| Nombre mostrado en Server Manager | DHCP01 |
| Dirección IPv4 | 192.168.20.10 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.20.1 |
| DNS preferido | 192.168.20.11 |
| Dominio | Pendiente de comprobar |

La captura de configuración IPv4 confirma la IP, la máscara, la puerta de enlace y el DNS. La captura de VirtualBox confirma 2048 MB de RAM, 40 GB de disco y el adaptador Host-Only. No se inventa el número de CPU porque no se ve en las imágenes.

##### 6.2. Pasos de configuración

###### Paso 1. Comprobar el nombre y la configuración del servidor

En DHCP01 abrir **Símbolo del sistema (CMD)** y ejecutar:

```cmd
hostname
ipconfig /all
```

El nombre actual esperado es **DHCP01**. Una captura anterior muestra el nombre **WIN-NIH7CFVB550**, por lo que hay que comprobar cuál es el nombre actual antes de seguir. En **Administrador del servidor > Servidor local** también se puede comprobar el nombre del equipo y el dominio.

La tarjeta Ethernet debe conservar estos valores:

| Parámetro | Valor |
|---|---|
| Dirección IP | 192.168.20.10 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.20.1 |
| DNS preferido | 192.168.20.11 |
| DNS alternativo | Vacío |

La opción «Obtener una dirección IP automáticamente» debe permanecer desactivada porque DHCP01 necesita IP estática.

Comprobar conectividad:

```cmd
ping 192.168.20.1
ping 192.168.20.11
nslookup novatech.test 192.168.20.11
```

El primer ping comprueba pfSense GESTIÓN. El segundo y el nslookup requieren que DC01/DNS esté encendido y accesible.

###### Paso 2. Comprobar la pertenencia al dominio

En **Administrador del servidor > Servidor local**, localizar el campo **Dominio**.

- Si aparece **novatech.test**, el servidor ya pertenece al dominio y se puede continuar.
- Si aparece **WORKGROUP**, unirlo al dominio: hacer clic en el nombre del equipo o en **Grupo de trabajo > Cambiar**, seleccionar **Dominio**, escribir `novatech.test`, introducir credenciales autorizadas y reiniciar cuando Windows lo solicite.

No volver a crear el dominio ni promocionar DHCP01 como controlador de dominio. El controlador de dominio es la máquina AD DS/DNS.

###### Paso 3. Completar la configuración posterior del rol DHCP

En el Administrador del servidor, hacer clic en la bandera amarilla de notificaciones y abrir la opción **Completar configuración de DHCP** o **Más…**.

Cuando se abra el asistente de configuración posterior:

1. Comprobar que el servidor indicado es **DHCP01**.
2. Utilizar una cuenta del dominio con permisos suficientes para crear los grupos de seguridad DHCP y autorizar el servidor (por ejemplo, una cuenta autorizada de administración del dominio).
3. Ejecutar **Confirmar / Commit** para crear los grupos locales DHCP y registrar el servidor en Active Directory.
4. Esperar al resultado del asistente y cerrar.

Si aparece un error, no repetir el asistente sin revisar el mensaje completo. Abrir **Visor de eventos > Registros de aplicaciones y servicios > Microsoft > Windows > DHCP-Server** y revisar la pestaña **General** de los eventos 1035 y 1036.

- **1035:** Windows no pudo crear o localizar el grupo local **DHCP Users**.
- **1036:** Windows no pudo crear o localizar el grupo local **DHCP Administrators**.
- **10020:** advertencia del servicio **DHCPv6** sobre una dirección IPv6 dinámica; no es, por sí sola, un error del ámbito IPv4 de CLIENTES.

Las capturas actuales muestran estos eventos, pero no muestran el texto completo ni el código de error. Por eso todavía no se puede afirmar cuál es la causa concreta. Después de corregir cualquier error, volver a abrir la notificación y comprobar si la configuración posterior se completa.

###### Paso 4. Comprobar que DHCP está autorizado

Abrir **Administrador del servidor > Herramientas > DHCP**.

En la consola DHCP:

1. Expandir el servidor **DHCP01**.
2. Si el servidor aparece con una flecha roja o sin autorización, hacer clic derecho sobre **DHCP01**.
3. Seleccionar **Autorizar**.
4. Esperar unos segundos y hacer clic en **Actualizar**.

El servidor debe aparecer autorizado. En un dominio de Active Directory, un servidor DHCP no autorizado no debe entregar concesiones a los clientes.

###### Paso 5. Crear el ámbito IPv4 NOVATECH-CLIENTES

En la consola DHCP:

1. Expandir **DHCP01**.
2. Hacer clic derecho sobre **IPv4**.
3. Seleccionar **Ámbito nuevo…**.
4. En **Nombre del ámbito**, escribir **NOVATECH-CLIENTES**.
5. En la descripción, escribir: **Direcciones automáticas para la red CLIENTES de NovaTech (192.168.10.0/24)**.
6. Pulsar **Siguiente**.

En **Intervalo de direcciones IP**, introducir:

| Campo | Valor |
|---|---|
| Dirección IP inicial | 192.168.10.100 |
| Dirección IP final | 192.168.10.200 |
| Longitud | 24 |
| Máscara | 255.255.255.0 |

Pulsar **Siguiente**.

En **Agregar exclusiones y retraso**, no añadir exclusiones, porque el rango ya empieza en **.100** y no incluye la puerta de enlace ni las direcciones reservadas para servidores. Pulsar **Siguiente**.

En **Duración de la concesión**, introducir **8 días**, **0 horas** y **0 minutos**. Pulsar **Siguiente**.

En **Configurar opciones DHCP**, seleccionar **Sí, deseo configurar estas opciones ahora** y pulsar **Siguiente**.

###### Paso 6. Configurar las opciones del ámbito

En **Enrutador (puerta de enlace predeterminada)** introducir:

`192.168.10.1`

Pulsar **Agregar** y después **Siguiente**.

En **Nombre de dominio y servidores DNS**:

- **Dominio principal:** `novatech.test`
- **Dirección IP del servidor DNS:** `192.168.20.11`

Pulsar **Agregar** y comprobar que la dirección aparece en la lista. Después pulsar **Siguiente**.

En **Servidores WINS**, no añadir nada porque NovaTech no utiliza WINS. Pulsar **Siguiente**.

En **Activar ámbito**, seleccionar **Sí, deseo activar este ámbito ahora** y pulsar **Siguiente > Finalizar**.

###### Paso 7. Comprobar el ámbito creado

En la consola DHCP expandir:

**DHCP01 > IPv4 > NOVATECH-CLIENTES**

Comprobar lo siguiente:

- En **Grupo de direcciones**, aparece el rango **192.168.10.100–192.168.10.200**.
- En **Opciones de ámbito**, aparecen:
  - **003 Router:** 192.168.10.1
  - **006 Servidores DNS:** 192.168.20.11
  - **015 Nombre de dominio DNS:** novatech.test
- El ámbito aparece activado.

Un ámbito puede estar creado y activado sin mostrar todavía concesiones. Las concesiones aparecerán cuando esté conectada la red CLIENTES, configurado DHCP Relay y encendido un cliente configurado para obtener IP automáticamente.

###### Paso 8. Preparar la prueba final con un cliente

Este paso se realizará cuando esté configurada la interfaz CLIENTES de pfSense y DHCP Relay:

- Interfaz CLIENTES de pfSense: **192.168.10.1/24**.
- DHCP Relay: interfaz de bajada **CLIENTES** y servidor de destino **192.168.20.10**.
- Adaptador de red del cliente: conectado a la red CLIENTES y con IPv4 automática.

En el cliente ejecutar:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

El resultado esperado será una dirección entre **192.168.10.100 y 192.168.10.200**, máscara **255.255.255.0**, gateway **192.168.10.1**, DNS **192.168.20.11** y sufijo **novatech.test**.

En DHCP Manager, abrir el ámbito y **Concesiones de direcciones** para comprobar que aparece la IP entregada al cliente.

#### 7. Capturas DHCP

Las siguientes capturas muestran el estado real de la VM, su dirección estática y la instalación del rol. La captura con el nombre antiguo se conserva como evidencia previa, no como prueba del nombre actual.

##### 7.1. Máquina virtual en VirtualBox

Se observa la máquina **NOVATECH_DHCP**, Windows Server 2022 (64-bit), con **2048 MB de RAM**, disco virtual de **40 GB** y adaptador Host-Only.

<img width="1081" alt="Máquina virtual NOVATECH_DHCP en VirtualBox: 2048 MB de RAM, disco de 40 GB y adaptador Host-Only" src="https://github.com/user-attachments/assets/c74ae8a1-44ed-474c-91aa-29fb81c1450d"  loading="eager" />

##### 7.2. Configuración IPv4 estática

La ventana de propiedades IPv4 muestra **192.168.20.10/24**, puerta de enlace **192.168.20.1** y DNS preferido **192.168.20.11**.

<img width="389" alt="Propiedades IPv4 del servidor DHCP01: IP estática 192.168.20.10, gateway 192.168.20.1 y DNS 192.168.20.11" src="https://github.com/user-attachments/assets/84e1b8ab-984c-42bc-97ea-237c5cb5b154"  loading="eager" />

##### 7.3. Comprobación anterior mediante ipconfig

La salida de `ipconfig /all` muestra la dirección **192.168.20.10**, máscara **255.255.255.0**, gateway **192.168.20.1** y DNS **192.168.20.11**. Sin embargo, también muestra el hostname **WIN-NIH7CFVB550**. Esta captura es anterior o no coincide con el nombre DHCP01 que aparece en Server Manager; hay que obtener una nueva captura después de comprobar `hostname`.

<img width="509" alt="Captura previa de ipconfig: configuración IP correcta, pero hostname WIN-NIH7CFVB550 pendiente de comprobar" src="https://github.com/user-attachments/assets/3170c1e7-c095-4b50-88d2-c437a606f5c5"  loading="eager" />

##### 7.4. Panel de Server Manager

El panel muestra el rol DHCP instalado en el servidor.

<img width="506" alt="Panel de Server Manager con el rol DHCP instalado" src="https://github.com/user-attachments/assets/fcf44d38-b4d0-4c81-b0ef-ad6bc286ebcb"  loading="eager" />

##### 7.5. Servidor en la lista de administración

Server Manager muestra **DHCP01** con dirección IPv4 **192.168.20.10** y estado en línea.

<img width="527" alt="Lista de todos los servidores: DHCP01 en línea con IPv4 192.168.20.10" src="https://github.com/user-attachments/assets/86c53685-5f3e-45ae-9103-5417710c7f51"  loading="eager" />

##### 7.6. Capturas adicionales del servidor DHCP

Se han conservado seis capturas adicionales subidas al repositorio. Sus descripciones originales no identifican qué ventana o acción aparece en cada una; por tanto, se incluyen como evidencia complementaria, pero no se utilizan para afirmar que la configuración posterior, la autorización o el ámbito ya estén terminados. Para documentarlas por separado, será necesario comprobar visualmente cada pantalla y añadir un pie descriptivo.

<img width="491" height="435" alt="Captura complementaria 1 de 6 del servidor DHCP; pantalla concreta pendiente de identificar" src="https://github.com/user-attachments/assets/352bc573-9d18-43b5-9af2-0496b9a82953"  loading="eager" />

<img width="488" height="416" alt="Captura complementaria 2 de 6 del servidor DHCP; pantalla concreta pendiente de identificar" src="https://github.com/user-attachments/assets/fe69a854-e52c-4844-8881-f1b920f01691"  loading="eager" />

<img width="485" height="406" alt="Captura complementaria 3 de 6 del servidor DHCP; pantalla concreta pendiente de identificar" src="https://github.com/user-attachments/assets/b6866134-2735-4583-a37d-907d10d917cc"  loading="eager" />

<img width="476" height="412" alt="Captura complementaria 4 de 6 del servidor DHCP; pantalla concreta pendiente de identificar" src="https://github.com/user-attachments/assets/e52c6158-9738-4ca4-9a12-3d6884a2da20"  loading="eager" />

<img width="529" height="332" alt="Captura complementaria 5 de 6 del servidor DHCP; pantalla concreta pendiente de identificar" src="https://github.com/user-attachments/assets/e5de5f44-3cc2-4bf1-9368-51f300e6ee42"  loading="eager" />

<img width="491" height="427" alt="Captura complementaria 6 de 6 del servidor DHCP; pantalla concreta pendiente de identificar" src="https://github.com/user-attachments/assets/49570dd3-5f7f-4c5e-aa9f-00b5f36edf24"  loading="eager" />

#### 8. Prueba final prevista

La prueba final solo se podrá realizar cuando existan la interfaz CLIENTES de pfSense, DHCP Relay y un equipo cliente conectado a esa red.

En el equipo cliente ejecutar:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

Se comprobará que recibe una IP del rango **192.168.10.100–192.168.10.200**, gateway **192.168.10.1**, DNS **192.168.20.11** y sufijo **novatech.test**. En DHCP Manager se comprobará la concesión en **Concesiones de direcciones**.

#### 9. Estado actual

| Elemento | Estado demostrado por la documentación disponible |
|---|---|
| VM NOVATECH_DHCP | Creada; la captura de VirtualBox muestra la máquina y su adaptador Host-Only |
| Sistema operativo | Windows Server 2022 |
| RAM / disco | 2048 MB / 40 GB |
| IP estática | 192.168.20.10/24 |
| Puerta de enlace / DNS | 192.168.20.1 / 192.168.20.11 |
| Nombre del servidor | Server Manager muestra DHCP01; una captura anterior de `ipconfig /all` muestra WIN-NIH7CFVB550. Falta confirmar el nombre actual con `hostname` |
| Rol DHCP | Instalado, según Server Manager |
| Configuración posterior del rol | No se acredita como finalizada; la documentación registra una advertencia y eventos 1035/1036 |
| Evento 1035 / 1036 | Asociados a la creación o búsqueda de los grupos locales DHCP Users y DHCP Administrators; falta revisar el código de error y el mensaje completo |
| Evento 10020 | Advertencia de DHCPv6 por una dirección IPv6 dinámica; no demuestra por sí sola un fallo de DHCPv4 |
| Pertenencia a novatech.test | Pendiente de comprobar |
| Autorización en Active Directory | Pendiente de comprobar |
| Ámbito NOVATECH-CLIENTES | Pendiente de crear y verificar |
| DHCP Relay en pfSense | Pendiente de configurar |
| Concesión a un cliente | Pendiente de realizar y documentar |

Las seis capturas complementarias del apartado 7.6 se conservan, pero todavía no tienen descripciones que permitan identificar con seguridad cada pantalla. No se consideran prueba suficiente para cambiar los estados de la tabla.

#### 10. Incidencias

**Incidencia 1. Diferencia en el nombre del equipo**

La captura anterior de `ipconfig /all` muestra el hostname **WIN-NIH7CFVB550**, mientras que Server Manager muestra el servidor como **DHCP01**. Comprobar el nombre actual desde DHCP01 con:

```cmd
hostname
```

Si el resultado es DHCP01, obtener una nueva captura de `hostname` y `ipconfig /all`. Hasta entonces, no presentar la captura antigua como prueba del nombre actual.

**Incidencia 2. Configuración posterior del rol DHCP**

La documentación registra una advertencia de configuración posterior y los eventos 1035 y 1036. Estos eventos indican que el servicio DHCP no pudo crear o localizar los grupos locales **DHCP Users** y **DHCP Administrators**, respectivamente. Hay que abrir cada evento y revisar el texto completo y el código de error antes de aplicar una solución.

**Incidencia 3. Advertencia DHCPv6 (evento 10020)**

El evento 10020 indica que el equipo tiene al menos una dirección IPv6 asignada dinámicamente y recomienda utilizar direcciones IPv6 estáticas para un funcionamiento fiable de DHCPv6. No debe confundirse con un error del ámbito IPv4 de CLIENTES.

**Incidencia 4. Estado de la implementación**

La instalación del rol DHCP no significa que el servicio ya esté listo para los clientes. Antes de probar la asignación de direcciones deben comprobarse la configuración posterior, la pertenencia al dominio, la autorización en Active Directory, el ámbito IPv4 y DHCP Relay. La prueba final requiere un cliente conectado a CLIENTES y una concesión visible en DHCP Manager.

[↑ Volver al índice](../README.md#1-índice)

### k. Apache

Apache será el servidor web previsto para alojar la aplicación NovaTech. Se instalará en una máquina virtual Ubuntu Server situada en la red DMZ. **Pendiente:** instalación, configuración del sitio web y prueba de acceso desde CLIENTES.

[↑ Volver al índice](../README.md#1-índice)

### l. Firewall

pfSense será el firewall y router de NovaTech. La instalación de pfSense CE 2.9.2 y la conexión inicial WAN/GESTIÓN están documentadas en el apartado **h. pfSense**.

En la configuración inicial estándar, pfSense bloquea las conexiones entrantes desde WAN y permite el tráfico originado desde LAN. Esta política inicial no sustituye a las reglas específicas que necesita NovaTech: cuando se creen CLIENTES, DMZ y BACKUP, habrá que definir y probar qué servicios puede alcanzar cada red.

**Pendiente:** terminar el Setup Wizard, cambiar y verificar la contraseña administrativa, añadir las interfaces restantes, revisar las reglas iniciales y aplicar reglas de mínimo privilegio entre las zonas. No se debe afirmar que la red está segmentada o completamente protegida hasta realizar esas pruebas.

[↑ Volver al índice](../README.md#1-índice)

### m. Copias de seguridad

El proyecto prevé realizar copias de seguridad de los archivos y de la base de datos mediante herramientas como rsync, mysqldump y cron, según el servidor que finalmente se utilice. **Pendiente:** instalar las herramientas, programar las tareas y probar una restauración.


---

[↑ Volver al índice](../README.md#1-índice)

## 9. Conclusiones

NovaTech plantea una tienda online de productos informáticos y una infraestructura que separa las redes de gestión, clientes, DMZ y copias de seguridad.

En las evidencias actuales se ha instalado pfSense CE 2.9.2 y se ha comprobado su conectividad inicial con GESTIÓN. También se ha creado la máquina virtual NOVATECH_DHCP, se ha configurado su IP estática y se ha instalado el rol DHCP.

La infraestructura todavía no está terminada: falta completar el asistente de pfSense, finalizar la configuración posterior de DHCP, autorizar DHCP01 en Active Directory, crear y activar el ámbito de CLIENTES, configurar DHCP Relay y comprobar una concesión real desde un equipo cliente. Los servicios web, base de datos y copias de seguridad también se documentarán cuando se implementen y prueben.


---

[↑ Volver al índice](../README.md#1-índice)

## 10. Bibliografía

- [Figma – Guía de Auto Layout](https://help.figma.com/hc/en-us/articles/360040451373-Guide-to-auto-layout-in-Figma)
- [Figma – Layers 101](https://help.figma.com/hc/en-us/articles/26584819173271-Layers-101-Get-started-with-layers)
- [Figma – Figma Design para principiantes](https://help.figma.com/hc/en-us/articles/30848209492887-Course-overview-Figma-Design-for-beginners-2025)
- [MySQL Workbench – SQL Editor Preferences](https://dev.mysql.com/doc/workbench/en/wb-preferences-sql-editor.html)
- [Microsoft Learn – Instalar y configurar DHCP Server](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server)
- [Microsoft Learn – Eventos del servidor DHCP](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-server-events)
- [Netgate – DHCP Relay en pfSense](https://docs.netgate.com/pfsense/en/latest/services/dhcp/relay.html)
- [Netgate – Documentación de pfSense](https://docs.netgate.com/pfsense/en/latest/)

[↑ Volver al índice](../README.md#1-índice)
