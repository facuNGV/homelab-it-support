# Lab 01: Instalación y configuración inicial de Windows Server

**Fecha:** 09/12/2026

## 🎯 Objetivo
Instalar Windows Server 2022 (evaluación) en VirtualBox y dejarlo listo para ser Domain Controller: nombre `DC01`, IP estática y adaptadores de red identificados.

## 📋 Requisitos
- VirtualBox, ISO de Windows Server 2022 Evaluation
- PC host con virtualización activada

## 🛠️ Pasos
1. **Crear la VM `DC01`:** 4 GB de RAM, 2 CPU, disco dinámico de 50 GB.
   ![Resumen de la VM](../images/Lab01-A.png)
2. **Red:** Adaptador 1 en NAT (internet) y Adaptador 2 en Red interna `LabNet`.
3. **Instalar Windows Server 2022 Standard Evaluation (Desktop Experience)** y definir la contraseña de Administrador.
   ![Administrador del servidor](../images/Lab01-B.png)
4. **Renombrar el equipo** a `DC01`.
5. **Renombrar los adaptadores** para identificarlos fácil y asignar IP estática en LabNet:
   ```powershell
   Rename-NetAdapter -Name "Ethernet" -NewName "NAT"
   Rename-NetAdapter -Name "Ethernet 2" -NewName "LabNet"
   New-NetIPAddress -InterfaceAlias "LabNet" -IPAddress 192.168.10.10 -PrefixLength 24
   Set-DnsClientServerAddress -InterfaceAlias "LabNet" -ServerAddresses 127.0.0.1
   ```
   ![IP estática](../images/Lab01-C(2).png)
6. **Guest Additions** (resolución y portapapeles).
7. **Snapshot** `01-base-limpia`.

## ✅ Verificación
![Verificación](../images/Lab01-C.png)

## ⚠️ Problemas y solución
| Problema | Causa | Solución |
|----------|-------|----------|
| VM casi congelada; en el log: `Giving up catch-up attempt at a 60 s lag` (perdía ~60 s por minuto) | El `.vdi` estaba en un HDD del host con el disco al 100 % de actividad | Moví la VM a un SSD|
| No se podía insertar la imagen de Guest Additions | Al quitar el ISO se eliminó también la unidad óptica | Agregué una unidad óptica vacía en Configuración → Almacenamiento |

## 🧠 Aprendizaje
- El rendimiento de una VM depende mucho del disco donde vive el `.vdi`: un HDD no alcanza para Windows Server.
- Leer el log de VirtualBox ayudó a ubicar la causa del congelamiento.
- Nombrar los adaptadores (`NAT`, `LabNet`) evita errores al configurar IPs. Etiquetar bien los equipos.
