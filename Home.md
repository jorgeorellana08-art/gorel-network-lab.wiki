
# 🌐 GOREL NETWORK LAB
### Infraestructura de Servicios de Red en Linux

**EXAMEN PRÁCTICO DE INTERCICLO | MODALIDAD EN PAREJAS**

👨‍💻 **Integrantes:** Anthony Gonzalez y Jorge Orellana

---

## 🚀 Bienvenidos a GOREL NETWORK LAB

GOREL NETWORK LAB es un laboratorio de infraestructura de red desarrollado sobre **CentOS Stream 10**, utilizando Oracle VirtualBox.

Nuestro objetivo fue implementar, integrar y asegurar tres servicios fundamentales de Linux: **DNS, Apache HTTPD y SSH**, incluyendo la transferencia segura de archivos mediante SCP.

Durante la práctica comprobamos su funcionamiento desde Windows y aplicamos medidas de seguridad con SELinux y firewalld.

---

## 🧩 Servicios implementados

| Servicio | Tecnología | Función |
|---|---|---|
| 🌐 DNS | BIND | Resolución de nombres |
| 💻 Web | Apache HTTPD | Página web personalizada |
| 🔐 Acceso remoto | OpenSSH | Administración por puerto 2222 |
| 📁 Transferencia | SCP | Subida y descarga de archivos |
| 🛡️ Seguridad | SELinux + firewalld | Protección de servicios |

---

## 🖥️ Arquitectura del laboratorio

**Cliente Windows → DNS → Servidor CentOS**

| Parámetro | Configuración |
|---|---|
| Sistema operativo | CentOS Stream 10 |
| Virtualización | Oracle VirtualBox |
| Hostname | `gorel-node` |
| Usuario | `gorel-edu` |
| Dominio | `gorel.lab` |
| IP del servidor | `192.168.56.101` |
| Cliente | Windows |
| Puerto SSH | `2222/TCP` |

### 🔗 Nombres de nuestros servicios

- 🌐 DNS: `ns1.gorel.lab`
- 💻 Web: `web.gorel.lab`
- 🔐 SSH: `ssh.gorel.lab`

Todos los servicios están integrados en el servidor Linux.

---

## 📚 Explora nuestra documentación

Cada apartado contiene arquitectura, configuración, seguridad, pruebas y solución de errores.

### 🖥️ [00 — Entorno Base](00-Entorno-Base)

Configuración inicial de CentOS, hostname, conectividad, direccionamiento IP y respaldos.

### 🌐 [01 — Servidor DNS](01-DNS)

Implementación de BIND, configuración de la zona `gorel.lab` y resolución desde Windows.

### 💻 [02 — Servidor Web HTTPD](02-HTTPD)

Instalación de Apache, página web personalizada y acceso mediante `web.gorel.lab`.

### 🔐 [03 — Acceso SSH y SCP](03-SSH-SCP)

Configuración del puerto 2222, acceso remoto, seguridad y transferencia bidireccional de archivos.

---

## ✅ Resultados obtenidos

- ✅ Hostname personalizado y conectividad a Internet.
- ✅ Prueba de 10 paquetes ping exitosa.
- ✅ Servidor DNS funcional desde Windows.
- ✅ Página web GOREL NETWORK LAB accesible por dominio.
- ✅ Conexión SSH mediante el puerto 2222.
- ✅ Transferencia SCP desde Windows hacia CentOS.
- ✅ Transferencia SCP desde CentOS hacia Windows.
- ✅ SELinux activo en modo Enforcing.
- ✅ Firewall configurado para los servicios necesarios.
- ✅ Respaldos de los archivos modificados.

---

## 🎯 Conclusión

La práctica permitió integrar servicios de red en un entorno Linux y comprobar su funcionamiento desde Windows.

La implementación de DNS, HTTPD, SSH y SCP, junto con SELinux y firewalld, permitió desarrollar una infraestructura funcional con controles de seguridad y respaldos de configuración.

---

### 💻 GOREL NETWORK LAB
**Anthony Gonzalez | Jorge Orellana**

*Conectividad, infraestructura y seguridad en un solo laboratorio.*
