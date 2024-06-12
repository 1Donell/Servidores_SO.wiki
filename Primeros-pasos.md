# Primeros pasos

## Introducción

Bienvenido(a) a la documentación del proyecto final del curso de Sistemas Operativos de la Universidad Simón Bolívar, semestre 2024-1. En esta Wiki se detallará todo el proceso de diseño, configuración y prueba de una red siguiendo la topología proporcionada.

## Objetivo

El objetivo de esta actividad es aplicar los conocimientos adquiridos a lo largo del curso para diseñar y configurar una red virtual que cumpla con los siguientes requisitos:

- Utilizar herramientas de virtualización (VirtualBox) para crear una estructura de red específica.
- Configurar los servidores `serverManchester`, `serverMadrid` y `serverOslo` con Debian, y el `serverParis` con Ubuntu Server.
- Implementar y probar los servicios de SFTP, DNS, servidor web, DHCP y SMB en los respectivos servidores.

## Requisitos

### Software

- **Sistema Operativo para Servidores:**
  - Debian (última versión estable, actualmente Debian 12) [(Descarga)](https://www.debian.org/)
  - Ubuntu Server (última versión estable) [(Descarga)](https://ubuntu.com/download/server)
  
- **Virtualización:**
  - VirtualBox [(Descarga)](https://www.virtualbox.org/wiki/Downloads)

### Servidores y Servicios

1. **serverManchester**:
   - IP: 192.168.1.30
   - Servicio: SFTP
   - Software: VSFTPD

2. **serverMadrid**:
   - IP: 192.168.1.20
   - Servicios: DNS y Web
   - Software: BIND y NGINX

3. **serverOslo**:
   - IP: 192.168.1.10
   - Servicio: DHCP
   - Software: ISC DHCP

4. **serverParis**:
   - IP: 192.168.1.5
   - Servicio: File Server
   - Software: SMB

## Estructura de la Documentación

La documentación se organizará en varias secciones, detallando cada uno de los pasos mencionados en la metodología, junto con la configuración y pruebas específicas de cada servicio.

---

**Sigue explorando las secciones de la wiki para obtener más detalles sobre cada parte del proyecto.**

