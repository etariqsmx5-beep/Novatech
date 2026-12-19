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
| ID3 | Alta | Buscar productos | Buscar productos por nombre o categoría | Buscar|28/12/2026 | Pendiente |
| ID4 | Alta | Filtrar productos  | Mostrar el producto según la categoría, el presupuesto y las necesidades del cliente | Aplicar filtros| 30/12/2026 | Pendiente |
| ID5 | Media | Ordenar productos | Ordenar productos según la opción elegida | Ordenar por | 05/01/2027 | Pendiente |
| ID6 | Alta | Ver detalles del producto | Mostrar las características, imágenes y precio del producto | Ver producto | 08/01/2027 | Pendiente |
| ID7 | Alta | Ayudar el cliente | Recomendar productos según dónde los va a utilizar, para qué y cuánto quiere gastar | Ver recomendación | 12/01/2027 | Pendiente |
| ID8 | Media | Cambiar las respuestas | Borrar las respuestas del asistente y empezar de nuevo | Reiniciar respuestas | 15/01/2027 | Pendiente|
| ID9 | Alta | Añadir productos | Añadir productos al carrito y comprobar hay stock | Añadir al carrito | 18/01/2027 | Pendiente |
| ID10 | Alta | Gestionar el carrito | Cambiar la cantidad de productos o eliminarlos del carrito | Botones +, - y eliminar | 20/01/2027| Pendiente |
| ID11 | Alta | Calcular el precio total | Calcular el precio de los productos, el envío y el total | Modificar el carrito | 22/01/2027 | Pendiente |
| ID12 | Media | Recomendar accesorios | Mostrar accesorios relacionados con el producto | Ver producto | 24/01/2027 | Pendiente |
| ID13 | Media | Guardar direcciones | Guardar las direcciones de envío del cliente | Guardar dirección | 26/01/2027 | Pendiente |
| ID14 | Media | Gestionar pedidos| Guardar el pedido, los productos, las cantidades y el estado | Confirmar pedido | 27/01/2027 | Pendiente |
| ID15 | Media | Gestionar pagos | Guardar el importe, la forma de pago y el estado del pagoo realizado | Confirmar pago | 01/02/2027| Pendiente |
| ID16 | Baja | Adaptar la web | Permitir que la web se ve bien | Entrar desde otro dispositivo | 04/02/2027 | Pendiente |

[↑ Volver al índice](../README.md#1-índice)

### 4.2 Arquitectura del sistema

Aquí va la explicación cliente-servidor.

[↑ Volver al índice](../README.md#1-índice)

### 4.3 Comunicación entre componentes

Aquí explicamos cómo se comunican
el frontend, backend y base de datos.


---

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
| Servicios de APIs |  | | | | |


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


| Máquina virtual | Sistema operativo | Procesador | RAM | Disco duro | Adaptadores de red | Función |
| --- | --- | --- | --- | --- | --- | --- |
| VM Cliente | Windows 10 | 2 vCPU | 4 GB | 50 GB | 1 - Red Clientes | Acceder a la tienda y realizar pruebas. |
| VM AD DS | Windows Server 2022 | 2 vCPU | 4 GB | 50 GB | 1 - Red Gestión | Gestionar usuarios y grupos. |
| VM DHCP + DNS | Windows Server 2022 | 2 vCPU | 4 GB | 50 GB | 1 - Red Gestión | Asignar IP y resolver nombres de dominio. |
| VM Base de datos | Ubuntu Server 24.04 | 2 vCPU | 2 GB | 30 GB | 1 - Red Gestión | Almacenar los datos mediante MySQL. |
| VM Servidor web | Ubuntu Server 24.04 | 2 vCPU | 2 GB | 30 GB | 1 - Red DMZ | Alojar la web con Apache y PHP. |
| VM Backup | Windows Server 2022 | 2 vCPU | 4 GB | 50 GB + almacenamiento adicional | 1 - Red Backup | Realizar copias de seguridad mediante Cobian Reflector. |
| VM Firewall | pfSense | 2 vCPU | 2 GB | 20 GB | 5 - WAN, Clientes, Gestión, DMZ y Backup | Proteger y conectar las diferentes redes. |


---

[↑ Volver al índice](../README.md#1-índice)

## 6. Red

### a. Diagrama de la red

Aquí pondremos el diagrama.

[↑ Volver al índice](../README.md#1-índice)

### b. Mapa físico

Aquí pondremos el diagrama.

[↑ Volver al índice](../README.md#1-índice)

### c. Mapa lógico

Aquí pondremos el mapa lógico.


---

[↑ Volver al índice](../README.md#1-índice)

## 7. Web

### d. Diseño

Aquí pondremos el diseño.

[↑ Volver al índice](../README.md#1-índice)

### e. Mockup

[Marco+Board+Bhavit+y+Eeman.pdf](https://github.com/user-attachments/files/35216187/Marco%2BBoard%2BBhavit%2By%2BEeman.pdf)

[↑ Volver al índice](../README.md#1-índice)

### f. Mapa de navegabilidad

Aquí pondremos el mapa de navegabilidad.

[↑ Volver al índice](../README.md#1-índice)

### g. Base de datos

Aquí pondremos la base de datos.


---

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
- [Netgate – Configuración de interfaces](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html)
- [Netgate – DHCP Relay](https://docs.netgate.com/pfsense/en/latest/services/dhcp/relay.html)

#### 5. Extras

##### 5.1. WAN

WAN es la interfaz que conecta el firewall con la red exterior. En este laboratorio utiliza VirtualBox NAT y recibe la configuración IP automáticamente mediante DHCP.

##### 5.2. LAN

LAN conecta pfSense con la red interna GESTIÓN.

##### 5.3. DHCP

En este diseño, DHCP se ejecutará en un Windows Server independiente. Por eso el servidor DHCP de pfSense está desactivado en la interfaz GESTIÓN.

##### 5.4. DHCP Relay

En una fase posterior, pfSense reenviará las peticiones DHCP de CLIENTES al servidor DHCP de Windows situado en GESTIÓN.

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

Los adaptadores adicionales permanecen desactivados en esta primera fase.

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

**Estado: pendiente de completar en la máquina virtual.** La captura disponible demuestra que se ha abierto el asistente, pero no demuestra que se haya finalizado ni que se haya cambiado la contraseña administrativa. No se marca como completado hasta realizar la operación en pfSense.

Completar el asistente desde el panel web de pfSense con estos valores:

- Hostname: **pfsense**.
- Domain: **novatech.test**.
- Zona horaria: **Europe/Madrid**.
- WAN: **DHCP**.
- LAN: **192.168.20.1/24**.

En el paso de contraseña administrativa, establecer una contraseña nueva y segura. Guardar y finalizar el asistente. Después, cerrar la sesión y comprobar que se puede volver a entrar con la nueva contraseña. Añadir una captura de la configuración final y del acceso correcto como evidencia.

**Importante:** la contraseña debe cambiarse directamente en la máquina virtual; editar este README no completa el asistente ni cambia la contraseña del firewall.

###### Paso 12. Comprobar DHCP en pfSense

El DHCP de pfSense debe permanecer desactivado en GESTIÓN porque el servicio DHCP estará en **NOVATECH_DHCP** (**192.168.20.10**).

#### 7. Capturas

Guardar las capturas en **docs/capturas/PFSENSE/**.

- PFSENSE-01-vm-settings.png: recursos de la máquina.

<img width="774" alt="Máquina virtual NOVATECH_PFSENSE: recursos, captura 1 de 2" src="https://github.com/user-attachments/assets/c63c2e71-9f53-4b80-a2a8-875e1bfe3755" />

<img width="361" alt="Máquina virtual NOVATECH_PFSENSE: detalles de configuración, captura 2 de 2" src="https://github.com/user-attachments/assets/2a93b170-cf8e-4764-9185-4774951b651f" />

- PFSENSE-02-adapters.png: WAN NAT y GESTIÓN Host-Only.
  
<img width="796" alt="Adaptador de red NAT para la interfaz WAN de pfSense" src="https://github.com/user-attachments/assets/a3b5071a-a37e-4164-b847-0f0bfbdd2e41" />

<img width="959" alt="Adaptador de red Host-Only para la red GESTIÓN" src="https://github.com/user-attachments/assets/e9d36149-0305-4a29-b0cb-b6d02f779906" />


- PFSENSE-03-wan-dhcp.png: selección de DHCP para la interfaz WAN.

<img width="458" alt="Configuración final de WAN en modo DHCP (cliente)" src="https://github.com/user-attachments/assets/12304706-10a2-456b-ac32-b2ad5cc98cb3" />


- PFSENSE-04-lan-gestion.png: LAN 192.168.20.1/24 y DHCPD desactivado.

<img width="377" alt="Interfaz LAN de pfSense con dirección 192.168.20.1/24, captura 1 de 3" src="https://github.com/user-attachments/assets/15a6a70c-99f0-4d40-9209-19ba669638db" />

<img width="398" alt="Configuración de DHCPD desactivado en GESTIÓN, captura 2 de 3" src="https://github.com/user-attachments/assets/a5ee81a5-7ddf-4b9e-b1ba-e5003847f24f" />

<img width="445" alt="Detalles de la configuración LAN de GESTIÓN, captura 3 de 3" src="https://github.com/user-attachments/assets/92615134-51a0-4f29-9aa1-42df722bfd8f" />


- PFSENSE-05-install-ce.png: selección de Install CE.

<img width="391" alt="Instalador de pfSense con la opción Install CE seleccionada" src="https://github.com/user-attachments/assets/093022a1-fd00-4aa5-a278-33cac98387c3" />

- PFSENSE-06-version-2.9.2.png: versión instalada.

<img width="401" alt="Versión instalada de pfSense CE 2.9.2" src="https://github.com/user-attachments/assets/b89c34d6-9a93-4b07-b874-b10778cc11e5" />

- PFSENSE-07-zfs-gpt.png: sistema de archivos y particiones seleccionados.

<img width="383" alt="Selección del sistema de archivos ZFS, captura 1 de 2" src="https://github.com/user-attachments/assets/de59a024-3d84-4d42-bb58-21857c0e20d2" />

<img width="374" alt="Selección del esquema de particiones GPT, captura 2 de 2" src="https://github.com/user-attachments/assets/ef6b2160-b7e3-4cfa-be1c-9a08cdbebb3c" />

- PFSENSE-08-console-interfaces.png: consola con WAN y LAN.

<img width="398" alt="Consola de pfSense con las interfaces WAN y LAN" src="https://github.com/user-attachments/assets/b99f4f3d-85c5-4a64-a9a4-b58c5231de62" />

- PFSENSE-09-hostonly-ip.png: Host-Only del portátil en 192.168.20.254.

<img width="703" alt="Adaptador Host-Only del portátil, captura 1 de 2" src="https://github.com/user-attachments/assets/28a530de-4a09-4e90-a915-aaec70c8af94" />

<img width="299" alt="Configuración IPv4 del Host-Only del portátil en 192.168.20.254, captura 2 de 2" src="https://github.com/user-attachments/assets/2c538795-ea86-49d5-af0a-1ce4dccb1505" />

- PFSENSE-10-ping.png: ping correcto a 192.168.20.1.

<img width="425" alt="Prueba de conectividad mediante ping a 192.168.20.1" src="https://github.com/user-attachments/assets/1b3bb488-907d-4ce5-9668-7561bd73de52" />

- PFSENSE-11-login.png: inicio de sesión web.

<img width="557" alt="Inicio de sesión en el panel web de pfSense, captura 1 de 2" src="https://github.com/user-attachments/assets/23f220af-2b4b-4f43-8f04-f5ebb72e69b7" />

<img width="660" alt="Inicio de sesión en el panel web de pfSense, captura 2 de 2" src="https://github.com/user-attachments/assets/4d401ca2-888a-4643-9bec-528e7f172a51" />

- PFSENSE-12-setup-wizard.png: primera pantalla del asistente

<img width="398" alt="Primera pantalla del asistente de configuración de pfSense" src="https://github.com/user-attachments/assets/db3787a0-dc1f-4b20-b5b1-54fbe6c81ee1" />

#### 8. Resultado actual

Las capturas aportadas muestran que pfSense CE 2.9.2 está instalado, WAN recibe **10.0.2.15/24**, LAN está configurada como **192.168.20.1/24**, el portátil usa **192.168.20.254/24**, el ping a LAN funciona y se ha accedido a la página de inicio de sesión.

El asistente inicial aparece iniciado, pero su finalización y el cambio de la contraseña administrativa siguen pendientes. También queda pendiente revisar y documentar las reglas definitivas.

#### 9. Incidencias

##### Incidencia 1. Primeros intentos de configuración de WAN

Durante los primeros intentos se seleccionaron modos WAN que no correspondían a la configuración definitiva de este laboratorio. Se conservan estas capturas como historial de la incidencia; no deben interpretarse como la configuración final. La WAN definitiva utiliza **DHCP (client)**, y la consola muestra que recibió **10.0.2.15/24**.

**Captura del primer intento con WAN en modo STATIC:**

<img width="458" alt="Incidencia: primer intento de configuración de WAN con modo STATIC; no es la configuración final" src="https://github.com/user-attachments/assets/b3da60c4-1dc0-4a8b-a08f-9888d7e4c207" />

**Captura de otro intento inicial de modo WAN, antes de dejar DHCP como configuración final:**

<img width="458" alt="Incidencia: intento inicial de configuración de WAN antes de seleccionar DHCP" src="https://github.com/user-attachments/assets/3a8673df-94e0-433a-906c-c801493b0e6a" />

**Corrección aplicada:** seleccionar **DHCP (client)** en WAN. La captura de selección DHCP y la dirección WAN que aparece en la consola documentan el resultado final.

##### Pendiente. Finalizar el asistente y cambiar la contraseña

El asistente inicial está abierto, pero todavía no hay una captura que demuestre que se haya completado ni que la contraseña administrativa se haya cambiado. Esta tarea debe realizarse directamente en la máquina virtual antes de considerar terminada la configuración inicial.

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

<img width="618" alt="Captura de DNS 01" src="https://github.com/user-attachments/assets/cafcce82-d27a-491b-831c-8c2c254ca1e4" />


<img width="395" alt="Captura de DNS 02" src="https://github.com/user-attachments/assets/2c2a3d3b-7b97-4766-9b4a-aec0402324ab" />


<img width="314" alt="Captura de DNS 03" src="https://github.com/user-attachments/assets/8a366716-d50f-4ddd-9bb1-2585574d79d5" />


<img width="449" alt="Captura de DNS 04" src="https://github.com/user-attachments/assets/a9116867-6846-4e4f-8c60-f00a4c0e43a4" />


<img width="449" alt="Captura de DNS 05" src="https://github.com/user-attachments/assets/e4baacb0-c663-4d04-a8af-08b8b6f89f57" />


<img width="446" alt="Captura de DNS 06" src="https://github.com/user-attachments/assets/9bac5c1e-73af-4a7c-a9b9-aecc18ce0cd5" />


<img width="467" alt="Captura de DNS 07" src="https://github.com/user-attachments/assets/599af7d4-a567-4342-8ff9-287bac1d13e2" />


<img width="461" alt="Captura de DNS 08" src="https://github.com/user-attachments/assets/0323da01-b8b8-4d0a-8530-274d7102c5ee" />


<img width="473" alt="Captura de DNS 09" src="https://github.com/user-attachments/assets/fa02656c-f2a6-40c1-ac84-c35cfdd2dffa" />


<img width="490" alt="Captura de DNS 10" src="https://github.com/user-attachments/assets/628cd3f9-df06-4dc9-bbb0-8520f40882c0" />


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

En NovaTech utilizamos DHCP para asignar automáticamente direcciones IP y otros parámetros de red a los equipos que se conectan a la infraestructura.

El servicio DHCP está instalado en una máquina virtual independiente con Windows Server 2022, ubicada en la red GESTIÓN.

#### 2. ¿Qué es DHCP?

DHCP significa *Dynamic Host Configuration Protocol*. Es un protocolo que permite asignar automáticamente a los dispositivos una dirección IP, una máscara de subred, una puerta de enlace, servidores DNS y un sufijo DNS.

#### 3. ¿Por qué es necesario en NovaTech?

DHCP evita tener que configurar manualmente cada equipo cliente. Reduce errores de configuración y facilita la administración de la red.

En NovaTech, el servidor DHCP estará en GESTIÓN y asignará direcciones a los equipos de CLIENTES.

#### 4. ¿Dónde hay información oficial?

- [Microsoft Learn – Instalar y configurar DHCP Server](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server)
- [Netgate – DHCP Relay en pfSense](https://docs.netgate.com/pfsense/en/latest/services/dhcp/relay.html)

#### 5. Extras

##### 5.1. Funcionamiento de DHCP: DORA

1. **Discover:** el cliente busca un servidor DHCP.
2. **Offer:** el servidor ofrece una dirección IP.
3. **Request:** el cliente solicita la dirección ofrecida.
4. **Acknowledge:** el servidor confirma la asignación.

##### 5.2. Ámbito DHCP

Un ámbito DHCP define el rango de direcciones que el servidor puede asignar a los clientes de una subred.

##### 5.3. DHCP Relay

El servidor DHCP está en GESTIÓN (**192.168.20.10**) y los clientes estarán en CLIENTES (**192.168.10.0/24**). Como son redes distintas, pfSense deberá reenviar las peticiones DHCP mediante DHCP Relay.

En pfSense no se debe ejecutar DHCP Server y DHCP Relay simultáneamente en la misma interfaz.

#### 6. Instalación

##### 6.1. Detalles de la máquina virtual (comprobados con las capturas)

| Campo | Configuración observada |
|---|---|
| Nombre en VirtualBox | NOVATECH_DHCP |
| Sistema operativo | Windows Server 2022 (64-bit) |
| RAM | 2048 MB |
| CPU | No se distingue en las capturas aportadas |
| Disco virtual | 40 GB |
| Adaptador de red | Adaptador 1: Host-Only, conectado a GESTIÓN |
| Nombre del servidor mostrado en Server Manager | DHCP01 |
| Dirección IPv4 | 192.168.20.10 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.20.1 |
| DNS preferido | 192.168.20.11 |
| Dominio | Pendiente de comprobar con una captura actual |

Los valores de RAM, disco y adaptador se han tomado de la información visible de VirtualBox. La dirección IP y la puerta de enlace se contrastan con la ventana de propiedades IPv4. La captura de Server Manager muestra el servidor **DHCP01** con la IP **192.168.20.10**.

##### 6.2. Pasos a seguir

###### Paso 1. Crear y configurar la máquina virtual

La máquina **NOVATECH_DHCP** está creada y aparece en ejecución en VirtualBox. En las capturas se observan **2048 MB de RAM**, un disco virtual de **40 GB** y un adaptador Host-Only conectado a la red GESTIÓN.

###### Paso 2. Cambiar el nombre del servidor

El Administrador del servidor identifica el equipo como **DHCP01**. Se debe mantener ese nombre y comprobarlo en el propio servidor con:

```cmd
hostname
```

Hay una captura anterior de `ipconfig` que todavía muestra el nombre `WIN-NIH7CFVB550`. Se conserva como incidencia/evidencia anterior, pero no se usa como prueba del nombre actual DHCP01.

###### Paso 3. Configurar la IP estática

Abrir **Windows + R > ncpa.cpl**, entrar en las propiedades IPv4 del adaptador Ethernet y configurar:

| Parámetro | Valor |
|---|---|
| IP | 192.168.20.10 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.20.1 |
| DNS preferido | 192.168.20.11 |
| DNS alternativo | Vacío |

La captura de propiedades IPv4 muestra estos valores. El servidor DHCP debe conservar una dirección estática para que pfSense y los demás equipos puedan localizarlo.

Comprobar el nombre y la configuración actual:

```cmd
hostname
ipconfig /all
ping 192.168.20.1
ping 192.168.20.11
```

DC01 debe estar encendido para responder al segundo ping.

###### Paso 4. Unir DHCP01 al dominio

Con DC01 encendido, abrir **Server Manager > Local Server > Computer Name > Change**.

Seleccionar Domain e introducir **novatech.test**. Introducir credenciales autorizadas del dominio y reiniciar DHCP01.

**Estado:** todavía no hay una captura que demuestre la unión de DHCP01 al dominio. Se debe realizar y documentar esta comprobación antes de marcarla como terminada.

###### Paso 5. Instalar el rol DHCP y completar su configuración posterior

Las capturas del Panel de Server Manager y de la consola DHCP muestran que el rol **DHCP** aparece instalado.

Sin embargo, la pantalla de DHCP muestra una advertencia amarilla: **“Requiere configuración para Servidor DHCP en DHCP01”**. También aparecen eventos con los identificadores **10020, 1035 y 1036**.

Por tanto, el rol está instalado, pero estas capturas no demuestran que la configuración posterior esté terminada ni que el servicio DHCP esté listo para asignar direcciones. Hay que abrir **Más…** en la advertencia y revisar el detalle de los eventos antes de continuar.

###### Paso 6. Autorizar el servidor DHCP

Cuando el servidor esté unido al dominio, abrir **Server Manager > Tools > DHCP**.

Expandir DHCP01, hacer clic derecho sobre su nombre y seleccionar **Authorize**. Actualizar la consola.

También se puede comprobar en PowerShell como administrador:

```powershell
Get-DhcpServerInDC
```

Debe aparecer DHCP01 con la IP **192.168.20.10**.

**Estado:** pendiente de evidencia. Las capturas actuales no demuestran que el servidor ya esté autorizado.

###### Paso 7. Crear el ámbito de CLIENTES

En DHCP Manager:

1. Expandir DHCP01.
2. Hacer clic derecho en IPv4.
3. Seleccionar **New Scope**.
4. Nombre: **NOVATECH-CLIENTES**.
5. Inicio: **192.168.10.100**.
6. Final: **192.168.10.200**.
7. Máscara: **255.255.255.0**.
8. Duración prevista: 8 días.

**Estado:** pendiente. Las capturas actuales todavía no muestran el ámbito.

###### Paso 8. Configurar las opciones del ámbito

| Opción | Valor |
|---|---|
| Router / Default Gateway | 192.168.10.1 |
| DNS Server | 192.168.20.11 |
| DNS Domain Name | novatech.test |

Activar el ámbito al finalizar.

**Importante:** el ámbito puede estar creado y activado sin que todavía aparezcan concesiones. Las concesiones se verán cuando CLIENTES, DHCP Relay y un equipo cliente estén configurados.

#### 7. Capturas DHCP

Las siguientes imágenes se han añadido a la documentación del proyecto y corresponden a las seis capturas compartidas.

##### 7.1. Máquina virtual en VirtualBox

Se observa la máquina **NOVATECH_DHCP**, Windows Server 2022 (64-bit), con **2048 MB de RAM**, disco virtual de **40 GB** y adaptador Host-Only.

<img width="1081" height="754" alt="Imagen de ChatGPT 19 dic 2026, 14_05_19" src="https://github.com/user-attachments/assets/c74ae8a1-44ed-474c-91aa-29fb81c1450d" />


##### 7.2. Configuración IPv4 estática

La tarjeta Ethernet utiliza **192.168.20.10/24**, puerta de enlace **192.168.20.1** y DNS preferido **192.168.20.11**.

<img width="509" height="439" alt="image" src="https://github.com/user-attachments/assets/3170c1e7-c095-4b50-88d2-c437a606f5c5" />

##### 7.3. Panel de Server Manager

El panel muestra el rol DHCP instalado en el servidor.

<img width="1017" height="532" alt="Imagen de ChatGPT 19 dic 2026, 14_06_22" src="https://github.com/user-attachments/assets/d74a7f51-c2c1-4978-a265-9fd0094f4742" />

##### 7.4. Servidor en la lista de administración

Server Manager muestra **DHCP01** con dirección IPv4 **192.168.20.10** y estado en línea.

<img width="1017" height="532" alt="Imagen de ChatGPT 19 dic 2026, 14_06_22" src="https://github.com/user-attachments/assets/4062fcb9-40dc-4a53-a077-ea2125b8309e" />

##### 7.5. Consola de DHCP y advertencia de configuración

La consola DHCP reconoce DHCP01 y muestra una advertencia de configuración posterior pendiente. Los eventos visibles incluyen **10020, 1035 y 1036**. Todavía no se debe considerar el servicio completamente configurado.

![Consola DHCP con advertencia de configuración posterior](capturas/DHCP/DHCP-05-post-install-warning.webp)

##### Evidencia anterior que debe revisarse

La salida de `ipconfig` muestra la dirección **192.168.20.10**, pero el nombre de host que aparece es **WIN-NIH7CFVB550**, no **DHCP01**. Puede corresponder a una captura anterior al cambio de nombre. Se conserva como incidencia y debe sustituirse por una captura nueva de `hostname` e `ipconfig /all` cuando se confirme el nombre actual.

![Captura anterior de ipconfig con un nombre de host distinto de DHCP01](capturas/DHCP/INCIDENCIA-ipconfig-hostname-previo.webp)

#### 8. Prueba final prevista

Cuando se configure CLIENTES y DHCP Relay, en el equipo cliente se ejecutará:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

Se comprobará que recibe una IP del rango **192.168.10.100–192.168.10.200**, gateway **192.168.10.1**, DNS **192.168.20.11** y sufijo **novatech.test**.

En DHCP Manager se comprobará la concesión dentro de **Address Leases**.

#### 9. Estado actual

| Elemento | Estado según las capturas |
|---|---|
| VM NOVATECH_DHCP | Creada y en ejecución |
| Windows Server 2022 | Se observa Server Manager |
| RAM / disco | 2048 MB / 40 GB |
| Red Host-Only | Visible en VirtualBox |
| IP estática | 192.168.20.10/24, gateway 192.168.20.1, DNS 192.168.20.11 |
| Nombre DHCP01 | Aparece en Server Manager; falta una comprobación actual con `hostname` porque una captura anterior muestra otro nombre |
| Rol DHCP | Aparece instalado |
| Configuración posterior del rol | Advertencia pendiente en Server Manager |
| Unión al dominio | No demostrada con estas capturas |
| Autorización DHCP | Pendiente de comprobar |
| Ámbito NOVATECH-CLIENTES | Pendiente |
| DHCP Relay | Pendiente |
| Concesión a un cliente | Pendiente |

#### 10. Incidencias

**Incidencia 1. Advertencia de configuración posterior del rol DHCP**

Server Manager muestra **“Requiere configuración para Servidor DHCP en DHCP01”** y eventos con identificadores **10020, 1035 y 1036**. Las capturas no contienen el detalle de los mensajes, por lo que todavía no se puede afirmar cuál es la causa. Abrir **Más…** y consultar los eventos en el Visor de eventos; documentar el mensaje completo, la causa confirmada y la solución.

**Incidencia 2. Diferencia en el nombre del equipo**

Una captura anterior de `ipconfig` muestra el hostname **WIN-NIH7CFVB550**, mientras que Server Manager identifica el servidor como **DHCP01**. Comprobar el nombre actual con `hostname` y obtener una captura nueva de `hostname` e `ipconfig /all`. No usar la captura anterior para afirmar que el nombre DHCP01 está confirmado por CMD.

**Nota sobre la IP estática**

La configuración estática **192.168.20.10/24** es correcta para el servidor DHCP en la red GESTIÓN. Que la tarjeta de red no tenga DHCP habilitado es normal para un servidor con IP estática; no es un error.

[↑ Volver al índice](../README.md#1-índice)

### k. Apache

Aquí explicaremos Apache.

[↑ Volver al índice](../README.md#1-índice)

### l. Firewall

Aquí explicaremos el firewall.

[↑ Volver al índice](../README.md#1-índice)

### m. Copias de seguridad

Aquí explicaremos las copias.


---

[↑ Volver al índice](../README.md#1-índice)

## 9. Conclusiones

Aquí escribiremos las conclusiones.


---

[↑ Volver al índice](../README.md#1-índice)

## 10. Bibliografía

https://help.figma.com/hc/en-us/articles/360040451373-Guide-to-auto-layout-in-Figma

https://help.figma.com/hc/en-us/articles/26584819173271-Layers-101-Get-started-with-layers

https://help.figma.com/hc/en-us/articles/30848209492887-Course-overview-Figma-Design-for-beginners-2025

https://dev.mysql.com/doc/workbench/en/wb-preferences-sql-editor.html

[↑ Volver al índice](../README.md#1-índice)

