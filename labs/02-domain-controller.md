# Lab 02: Promover DC01 a Domain Controller

**Fecha:** 11/12/2026 

## 🎯 Objetivo
Instalar el rol AD DS en DC01 y promoverlo a controlador de dominio, creando el dominio `lab.local` con DNS integrado y salida a internet mediante reenviadores.

## 📋 Requisitos
- DC01 con Windows Server 2022, IP estática `192.168.10.10` en `LabNet` y DNS `127.0.0.1` (Lab 01)
- Contraseña de Administrador local con complejidad
- PowerShell abierto como administrador

## 🛠️ Pasos
1. **Instalar el rol AD DS** (solo instala los componentes, todavía no crea el dominio):
   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   ```
   ![Rol AD DS instalado](../images/Lab02P1.png)

2. **Promover el servidor a Domain Controller** creando un bosque nuevo. El comando pide la contraseña DSRM (modo de restauración) sin mostrarla y reinicia el servidor al terminar:
   ```powershell
   Install-ADDSForest `
     -DomainName "lab.local" `
     -DomainNetbiosName "LAB" `
     -InstallDns `
     -SafeModeAdministratorPassword (Read-Host -AsSecureString "Contraseña DSRM")
   ```
   ![DCPromo finalizado con éxito](../images/Lab02P2.png)

3. **Configurar reenviadores DNS** para que los equipos del dominio resuelvan nombres de internet:
   ```powershell
   Add-DnsServerForwarder -IPAddress 8.8.8.8, 1.1.1.1, 1.0.0.1
   ```
   ![Reenviadores DNS](../images/Lab02P4.png)

## ✅ Verificación
Inicié sesión como `LAB\Administrador` y comprobé:
```powershell
Get-ADDomain | Format-List DNSRoot, NetBIOSName, Forest, PDCEmulator
nslookup lab.local
net share
Get-DnsServerForwarder
nslookup google.com
dcdiag
```
![Get-ADDomain](../images/Lab02Verify.png)

## ⚠️ Problemas y solución
| Problema | Causa | Solución |
|----------|-------|----------|
| El SSD (C:) quedó al 100 % y el espacio libre bajaba hasta ~6,8 GB | Snapshots de la VM, Windows Update dentro de la VM y OneDrive sincronizando en el host | Apagué la VM, liberé espacio, eliminé los snapshots desde VirtualBox y pausé OneDrive y Windows Update |
| `dcdiag` falló la prueba `DFSREvent` | Apagados forzados de la VM generaron el evento 2212 de DFSR | Verifiqué con `net share` que `SYSVOL` y `NETLOGON` estaban compartidos y con `Get-WinEvent` que DFSR se recuperó solo (eventos 2218 y 2214). Ahora apago la VM desde Windows |
| `nslookup` muestra `Servidor: UnKnown` | No existe una zona de búsqueda inversa para resolver el nombre del servidor DNS | Es solo un aviso de la consulta inversa: la resolución funciona. Se corrige creando la zona inversa en el Lab 03 |

## 🧠 Aprendizaje
- El DC necesita IP estática y DNS propio antes de la promoción, porque el dominio depende de DNS.
- Los apagados forzados dejan advertencias en DFSR.
- Conviene vigilar el espacio libre del host cada tanto.
