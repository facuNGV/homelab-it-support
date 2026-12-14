# Lab 04: Unir CLIENT01 al dominio

**Fecha:** 13/12/2026

## 🎯 Objetivo
Crear la VM cliente CLIENT01, comprobar que recibe IP por DHCP, unirla a lab.local e iniciar sesión con un usuario del dominio.

## 📋 Requisitos
- Lab 03 completado (DNS y DHCP funcionando en DC01) y DC01 encendido
- ISO de Windows 10 o 11 (la de evaluación Enterprise sirve; Windows 10/11 Pro también, la edición Home no puede unirse a un dominio)
- Espacio y RAM: ~40 GB de disco (dinámico) y 2 a 4 GB de RAM.
- Un usuario de dominio para probar.

## 🛠️ Pasos
1. **Crear la VM CLIENT01:**
   ![InversaCreada](../images/Lab04A-configuracionVMClient01.png)

2. **Comprobar red:**
   ```powershell
   ipconfig /all
   ping 192.168.10.10
   nslookup lab.local
   ```
   ![confirmacion-IP-DNS](../images/Lab04B-IP-DNS.png)
   ![nslookup-lab-local](../images/Lab04B-nslookup-lab-local.png)

3. **DHCP - Reserva IP para CLIENT01:**
   ```powershell
   Add-DhcpServerv4Reservation -ScopeId 192.168.10.0 -IPAddress 192.168.10.150 -ClientId "08-00-27-XX-XX-XX" -Name "CLIENT01"
   ```
   ![reservaIP](../images/Lab04B-reserva-lab03.png)

4. **Unir al dominio:**
   ```powershell
   Add-Computer -DomainName "lab.local" -Credential LAB\Administrator -Restart
   ```
   ![confirmacion-CLIENT01-en-dominio](../images/Lab04C-CLIENT01-pertenece-al-dominio.png)

5. **Iniciar sesión con el dominio:**
   ```powershell
   whoami
   echo %USERDOMAIN%
   systeminfo | findstr /B "Domain"
   ```
   ![CLIENT01-con-otro-user](../images/Lab04D-CLIENT01-entra-en-otra-sesion.png)
   ![dsa-msc](../images/Lab04D-DC01-registra-a-CLIENT01.png)
   ![verificacion-del-dominio](../images/Lab04D-verificacion-del-dominio.png)
   
## ✅ Verificación
- whoami devuelve lab\administrator
- systeminfo muestra Domain: lab.local
- CLIENT01 aparece en Computers de AD

## ⚠️ Problemas y solución
| Problema | Causa | Solución |
|----------|-------|----------|
| CLIENT01 no puede unirse al dominio | Windows 11 Home no admite unión a dominio | Actualicé la edición a Pro |

