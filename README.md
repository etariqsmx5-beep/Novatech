
# NOVATECH

## Memoria del proyecto

**Curso:** SMX2  
**Proyecto:** NovaTech  
**Tipo de proyecto:** Tienda online de productos informáticos con asistente de recomendación

---

## 1. Índice

### Presentación del proyecto

- [2. Introducción - ¿Qué estamos haciendo?](#2-introducción---qué-estamos-haciendo)
- [3. Briefing de ideas](#3-briefing-de-ideas)
  - [3.1 Idea seleccionada](#31-idea-seleccionada)
  - [3.2 Justificación](#32-justificación)
  - [3.3 Objetivos](#33-objetivos)
  - [3.4 Público objetivo](#34-público-objetivo)
  - [3.5 Módulos del ciclo relacionados](#35-módulos-del-ciclo-relacionados)
  - [3.6 Materiales físicos](#36-materiales-físicos)
  - [3.7 Materiales lógicos](#37-materiales-lógicos)
  - [3.8 Recursos](#38-recursos)

### Arquitectura y tecnologías

- [4. Arquitectura del software](#4-arquitectura-del-software)
  - [4.1 Matriz de requisitos y funcionalidades](#41-matriz-de-requisitos-y-funcionalidades)
  - [4.2 Arquitectura del sistema](#42-arquitectura-del-sistema)
  - [4.3 Comunicación entre componentes](#43-comunicación-entre-componentes)

 
### Arquitectura y tecnologías

- [5. Tecnologías a utilizar](#5-tecnologías-a-utilizar)
  
### Red

- [6. Red](#6-red)
  - [a. Diagrama de la red](#a-diagrama-de-la-red)
  - [b. Mapa físico](#b-mapa-físico)
  - [c. Mapa lógico](#c-mapa-lógico)

### Web

- [7. Web](#7-web)
  - [d. Diseño](#d-diseño)
  - [e. Mockup](#e-mockup)
  - [f. Mapa de navegabilidad](#f-mapa-de-navegabilidad)
  - [g. Base de datos](#g-base-de-datos)

### Servicios

- [8. Servicios explicado de un modo sencillo](#8-servicios-explicado-de-un-modo-sencillo)
  - [h. DNS](#h-dns)
  - [i. DHCP](#i-dhcp)
  - [j. Apache](#j-apache)
  - [k. Firewall](#k-firewall)
  - [l. Copias de seguridad](#l-copias-de-seguridad)

### Final del proyecto

- [9. Conclusiones](#9-conclusiones)
- [10. Bibliografía](#10-bibliografía)

---

## 2. Introducción - ¿Qué estamos haciendo?

NovaTech es una tienda online de productos informáticos donde los usuarios podrán consultar diferentes productos, como ordenadores, componentes, periféricos y otros dispositivos.

El objetivo principal es facilitar la búsqueda y elección de productos, especialmente para las personas que no tienen muchos conocimientos de informática. Para ello, la tienda contará con un asistente de recomendación que ayudará a los usuarios a encontrar productos adecuados a sus necesidades y a su presupuesto.

Además, el proyecto incluye la infraestructura necesaria para su funcionamiento, como una base de datos, un servidor web, una red protegida por un firewall y un sistema de copias de seguridad.

[↑ Volver al índice](#1-índice)

---

## 3. Briefing de ideas

### 3.1 Idea seleccionada

**Título del proyecto:** NovaTech

NovaTech será una tienda online de productos informáticos. En ella se podrán consultar diferentes productos como ordenadores, componentes, periféricos y otros dispositivos.

Tendrá un asistente de recomendación que ayudará al usuario a encontrar un producto según sus necesidades y su presupuesto.

### 3.2 Justificación

Hemos elegido esta idea porque muchas personas quieren comprar productos informáticos, pero no entienden bien todas sus características técnicas.

Con NovaTech queremos hacer que la búsqueda y elección de productos sea más sencilla y fácil de entender. Por eso, proponemos una tienda con información clara, categorías organizadas y un asistente que ayude a elegir según las necesidades y el presupuesto de cada usuario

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

### 3.4 Público objetivo

El proyecto está dirigido principalmente a personas que quieren comprar productos informáticos pero no tienen muchos conocimientos técnicos.

También puede servir a usuarios que saben qué necesitan hacer, pero no saben qué características debe tener el producto que necesitan.

### 3.5 Módulos del ciclo relacionados

Los módulos de SMX que están relacionados con nuestro proyecto son:

- **Redes Locales:** para diseñar y configurar la red del proyecto.

- **Sistemas Operativos:** para instalar y configurar los sistemas de los servidores y máquinas virtuales.

- **Montaje y mantenimiento de equipos:** para conocer y trabajar con el hardware necesario.

- **Digitalización:** para trabajar con herramientas digitales y la organización del proyecto.

### 3.6 Materiales físicos

Para realizar el proyecto necesitaremos:

- Ordenadores.
- Servidor o máquinas virtuales.
- Switch.
- Router/firewall.
- Cables de red.
- Discos o almacenamiento para las copias de seguridad.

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

[↑ Volver al índice](#1-índice)

---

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


### 4.2 Arquitectura del sistema

Aquí va la explicación cliente-servidor.

### 4.3 Comunicación entre componentes

Aquí explicamos cómo se comunican
el frontend, backend y base de datos.

[↑ Volver al índice](#1-índice)

---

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
| DNS | Windows DNS Server | 2022 | TCP/UDP 53 | Resolver los nombres de dominio en direcciones IP. | [DNS](https://learn.microsoft.com/es-es/windows-server/networking/dns/) |
| DHCP | Windows DHCP Server | 2022 | UDP 67/68 | Asignar automáticamente direcciones IP a los clientes. | [DHCP](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/) |
| AD DS | Active Directory | 2022 | 88, 389, 445 y otros | Gestionar los usuarios, grupos y equipos del dominio. | [AD DS](https://learn.microsoft.com/es-es/windows-server/identity/ad-ds/) |
| LDAP | Active Directory LDAP/LDAPS | LDAP v3 | TCP 389/636 | Permitir la autenticación de los usuarios mediante el directorio. | [LDAP](https://learn.microsoft.com/windows-server/identity/ad-ds/) |
| Firewall | pfSense CE | 2.9.2 | Según servicio | Proteger la red y controlar las conexiones entre las zonas. | [pfSense](https://docs.netgate.com/pfsense/en/latest/) |
| FTPS | vsftpd | 3.0.x | TCP 21 y rango pasivo | Transferir archivos de forma cifrada al servidor. | [vsftpd](https://security.appspot.com/vsftpd.html) |
| SSH | OpenSSH | 9.6.x | TCP 22 | Administrar los servidores Linux remotamente. | [OpenSSH](https://www.openssh.com/) |
| Copias de seguridad | rsync, mysqldump y cron | Según paquete instalado | TCP 22 mediante SSH | Realizar y guardar copias de seguridad de los archivos y de la base de datos. | [rsync](https://rsync.samba.org/) |
| Copias de seguridad | Cobian Reflector y mysqldump | Según versión instalada | TCP 22 (SFTP) | Realizar copias de seguridad automáticas de los archivos de la web y de las exportaciones de la base de datos. | [Cobian Reflector](https://www.cobiansoft.com/) |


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

[↑ Volver al índice](#1-índice)

---

## 6. Red

### a. Diagrama de la red

Aquí pondremos el diagrama.

### b. Mapa físico

Aquí pondremos el diagrama.

### c. Mapa lógico

Aquí pondremos el mapa lógico.

[↑ Volver al índice](#1-índice)

---

## 7. Web

### d. Diseño

Aquí pondremos el diseño.

### e. Mockup

[Marco+Board+Bhavit+y+Eeman.pdf](https://github.com/user-attachments/files/35216187/Marco%2BBoard%2BBhavit%2By%2BEeman.pdf)


### f. Mapa de navegabilidad

Aquí pondremos el mapa de navegabilidad.

### g. Base de datos

Aquí pondremos la base de datos.

[↑ Volver al índice](#1-índice)

---

## 8. Servicios explicado de un modo sencillo

### h. DNS

Aquí explicaremos DNS.

### i. DHCP

Aquí explicaremos DHCP.

### j. Apache

Aquí explicaremos Apache.

### k. Firewall

Aquí explicaremos el firewall.

### l. Copias de seguridad

Aquí explicaremos las copias.

[↑ Volver al índice](#1-índice)

---

## 9. Conclusiones

Aquí escribiremos las conclusiones.

[↑ Volver al índice](#1-índice)

---

## 10. Bibliografía

https://help.figma.com/hc/en-us/articles/360040451373-Guide-to-auto-layout-in-Figma

https://help.figma.com/hc/en-us/articles/26584819173271-Layers-101-Get-started-with-layers

https://help.figma.com/hc/en-us/articles/30848209492887-Course-overview-Figma-Design-for-beginners-2025

https://dev.mysql.com/doc/workbench/en/wb-preferences-sql-editor.html



[↑ Volver al índice](#1-índice)





