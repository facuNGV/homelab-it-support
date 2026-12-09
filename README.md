# 🖥️ Homelab IT Support

Laboratorio personal para practicar tareas reales de Help Desk y administración de sistemas.

## 🎯 Objetivo
Practicar Active Directory, Windows Server y Linux en un entorno virtual y documentar lo aprendido.

## 🧰 Tecnologías
- VirtualBox
- Windows Server 2022 (AD DS, DNS, DHCP, GPO)
- Windows 10/11 (cliente)
- Ubuntu Server
- PowerShell / Bash

## 🗺️ Topología
| VM | SO | IP | Rol |
|----|----|----|-----|
| DC01 | Windows Server | 192.168.10.10 | Controlador de dominio, DNS, DHCP |
| CLIENT01 | Windows 11 | DHCP | Cliente del dominio |
| LINUX01 | Ubuntu Server | 192.168.10.20 | Servidor Linux |

## 📚 Laboratorios
### Windows Server
- [x] [Lab 01: Instalación y configuración inicial](labs/01-instalacion-windows-server.md)
- [ ] [Lab 02: Promover a Domain Controller](labs/02-domain-controller.md)
- [ ] [Lab 03: DNS y DHCP](labs/03-dns-dhcp.md)
- [ ] [Lab 04: Unir un cliente al dominio](labs/04-unir-cliente.md)

### Active Directory
- [ ] [Lab 05: OUs, usuarios y grupos](labs/05-ou-usuarios-grupos.md)
- [ ] [Lab 06: Reseteo de contraseña y desbloqueo](labs/06-reset-password.md)
- [ ] [Lab 07: GPO (contraseñas, restricciones, unidades de red)](labs/07-gpo.md)
- [ ] [Lab 08: Alta masiva con PowerShell + CSV](labs/08-powershell-csv.md)

### Linux
- [ ] [Lab 09: Comandos básicos](labs/09-comandos-basicos.md)
- [ ] [Lab 10: Usuarios y permisos](labs/10-usuarios-permisos.md)
- [ ] [Lab 11: Servicios (SSH, Nginx)](labs/11-servicios.md)

## 🧠 Lo que aprendí
(Resumen breve al terminar.)

## 📫 Contacto
[LinkedIn](www.linkedin.com/in/facundo-gasparrini)
