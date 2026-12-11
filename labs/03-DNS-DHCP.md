# Lab 03: DNS y DHCP

**Fecha:** 11/12/2026 

## 🎯 Objetivo
Configurar DNS (zona inversa y registros) y DHCP (ámbito, exclusiones y reserva) en DC01, para que los clientes de LabNet reciban IP y DNS automáticamente.

## 📋 Requisitos
- Dominio `lab.local` funcionando (Lab02)
- Sesión como `LAB\Administrator` en DC01
- Snapshot previo: DC01-dominio-creado
- VM cliente para probar el DHCP (se crea en el Lab04)

## 🛠️ Pasos
1. **Zona de búsqueda inversa:**
   ```powershell
   Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Domain
   ```
   ![InversaCreada](../images/Lab03-InversaCreada.png)

2. **Registros A, CNAME y PTR:**
   ```powershell
   Add-DnsServerResourceRecordA -Name "linux01" -ZoneName "lab.local" -IPv4Address 192.168.10.20
   Add-DnsServerResourceRecordCName -Name "web" -HostNameAlias "linux01.lab.local" -ZoneName "lab.local"
   Add-DnsServerResourceRecordPtr -Name "20" -ZoneName "10.168.192.in-addr.arpa" -PtrDomainName "linux01.lab.local"
   ```
   ![Registros A, CNAME, y PTR](../images/Lab03-A-CNAME-PTR.png)
   ![Inversa](../images/Lab03-A-Inversa.png)
   ![Directa](../images/Lab03-A-Directa.png)

4. **Instalar el rol, autorizarlo en AD, crear el ámbito y las opciones:**
   ```powershell
   Install-WindowsFeature DHCP -IncludeManagementTools
   Add-DhcpServerInDC -DnsName "DC01.lab.local" -IPAddress 192.168.10.10
   Add-DhcpServerv4Scope -Name "LabNet" -StartRange 192.168.10.100 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0 -State Active
   Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -DnsServer 192.168.10.10 -DnsDomain "lab.local"
   Add-DhcpServerv4ExclusionRange -ScopeId 192.168.10.0 -StartRange 192.168.10.100 -EndRange 192.168.10.109
   ```
   ![Ámbito](../images/Lab03-B-Ambito.png)
   ![Exclusión](../images/Lab03-B-Exclusion.png)

## 📌 Pendiente
- [ ] Crear una reserva DHCP para `CLIENT01`.
La reserva requiere conocer la dirección MAC de CLIENT01, se crea en el Lab04.

## ✅ Verificación
```powershell
nslookup linux01.lab.local
nslookup web.lab.local
nslookup 192.168.10.20
Get-DhcpServerv4Scope
```
![Verificaciones](../images/Lab03-Verify.png)

## ⚠️ Problemas y solución
No se presentaron errores relevantes durante la configuración de DNS y DHCP.
Las operaciones y verificaciones se completaron correctamente.

## 🧠 Aprendizaje
- Comprendí la diferencia entre resolución directa (A/CNAME) e inversa (PTR), y cómo verificar ambas mediante `nslookup`.
- Crear una zona de búsqueda inversa integrada en Active Directory.
- Funcionamiento de un registro CNAME y cómo permite utilizar un alias para acceder a otro nombre DNS.
- En un dominio Active Directory, el servidor DHCP debe estar autorizado en AD para poder entregar direcciones IP.
- Configurar un ámbito DHCP, establecer rangos de exclusión.
- Verifiqué individualmente cada configuración mediante comandos de PowerShell.
