
# GOREL NETWORK LAB
### Implementación de Servicios de Red en CentOS Stream 10

**Examen Práctico de Interciclo — Sistemas Operativos**

**Modalidad:** En parejas  
**Integrantes:** Anthony Gonzalez y Jorge Orellana

---

## Presentación del proyecto

GOREL NETWORK LAB es un proyecto práctico orientado a la implementación y administración de servicios de red en un entorno Linux virtualizado.

Se configuró un servidor CentOS para proporcionar resolución de nombres mediante DNS, alojamiento de páginas web con Apache HTTPD y acceso remoto seguro a través de SSH. También se implementó la transferencia bidireccional de archivos mediante SCP.

El proyecto integra estos servicios en una misma infraestructura y documenta su configuración, funcionamiento y medidas de seguridad.

---

## Objetivo general

Implementar y verificar una infraestructura de servicios de red en CentOS Stream 10, integrando DNS, HTTPD y SSH, mediante configuraciones seguras y pruebas de conectividad desde una máquina cliente Windows.

## Entorno de trabajo

| Elemento | Configuración |
|---|---|
| Sistema operativo | CentOS Stream 10 |
| Plataforma de virtualización | Oracle VirtualBox |
| Hostname | `gorel-node` |
| Usuario | `gorel-edu` |
| Dominio configurado | `gorel.lab` |
| Dirección IP del servidor | `192.168.56.101` |
| Sistema cliente | Windows |
| Puerto SSH personalizado | `2222/TCP` |

---

## Servicios implementados

| Servicio | Herramienta | Descripción |
|---|---|---|
| DNS | BIND | Resolución de nombres de dominio |
| HTTP | Apache HTTPD | Alojamiento de una página web personalizada |
| SSH | OpenSSH | Administración remota segura |
| SCP | OpenSSH | Transferencia de archivos entre Windows y CentOS |
| Seguridad | SELinux y firewalld | Control de acceso a servicios y puertos |

### Organización de la infraestructura

El servidor CentOS administra los servicios de red utilizando el dominio interno `gorel.lab`.

Los nombres configurados son:

- `ns1.gorel.lab`: servidor DNS.
- `web.gorel.lab`: acceso al servidor Apache.
- `ssh.gorel.lab`: conexión remota y transferencia de archivos.

Todos los registros corresponden a la dirección IP `192.168.56.101` del servidor documentado.

---

## Documentación técnica

La Wiki está organizada en cuatro apartados. Cada uno presenta los requisitos, procedimientos, medidas de seguridad y pruebas de funcionamiento realizadas.

### [00. Entorno Base](00-Entorno-Base)

Configuración inicial del servidor, identificación del sistema, direccionamiento IP, conectividad y gestión de respaldos.

### [01. Servidor DNS](01-DNS)

Instalación y configuración de BIND, creación de la zona directa `gorel.lab` y validación de la resolución de nombres desde Windows.

### [02. Servidor HTTPD](02-HTTPD)

Implementación del servidor Apache, configuración de una página web personalizada y comprobación del acceso mediante el dominio.

### [03. Acceso Remoto SSH y SCP](03-SSH-SCP)

Configuración de SSH en el puerto 2222, aplicación de medidas de seguridad y transferencia bidireccional de archivos.

---

## Resultados de la implementación

Durante la práctica se verificaron los siguientes aspectos:

1. Identificación del servidor mediante un hostname personalizado.
2. Conectividad a Internet mediante una prueba de 10 paquetes ICMP.
3. Resolución del dominio `gorel.lab` desde Windows.
4. Acceso a la página web utilizando `web.gorel.lab`.
5. Conexión remota SSH mediante el puerto personalizado 2222.
6. Transferencia de archivos desde Windows hacia CentOS.
7. Transferencia de archivos desde CentOS hacia Windows.
8. Funcionamiento de SELinux en modo `Enforcing`.
9. Configuración de reglas específicas mediante firewalld.
10. Creación de respaldos de los archivos de configuración modificados.

Las evidencias y los procedimientos correspondientes se presentan en las páginas técnicas de esta Wiki.

---

## Conclusión

La implementación permitió integrar servicios DNS, HTTPD y SSH en un entorno CentOS, comprobando su funcionamiento desde una máquina cliente Windows.

La aplicación de reglas de firewall, políticas SELinux y respaldos de configuración contribuyó a mantener una infraestructura organizada y con controles de seguridad.

Este laboratorio permitió aplicar conocimientos de administración de sistemas Linux, configuración de servicios de red y resolución de problemas durante el despliegue.

---

**GOREL NETWORK LAB**  
Anthony Gonzalez — Jorge Orellana  
Examen Práctico de Interciclo

