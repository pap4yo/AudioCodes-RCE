# AudioCodes F2MAdmin RCE Toolkit — CVE-2025-34328

> ⚠️ **AVISO LEGAL — USO EXCLUSIVAMENTE EDUCATIVO Y EN ENTORNOS AUTORIZADOS**
>
> Esta herramienta se distribuye **únicamente con fines de investigación en seguridad, auditoría y pruebas de penetración autorizadas**.
> El uso de esta herramienta contra sistemas sin **autorización explícita y por escrito** del propietario es **ilegal** en la mayoría de jurisdicciones y constituye un delito penal.
>
> El autor **no se hace responsable** del mal uso, daños directos o indirectos, ni de las consecuencias legales derivadas del uso indebido de este software.
> **Si no tienes permiso expreso para atacar el objetivo, NO uses esta herramienta.**

---

## 🚀 Quick Start

```bash
chmod +x cve-2025-34328.sh

# 1) Validar target HTTP:80
./cve-2025-34328.sh -t 10.0.0.5

# 2) Ejecutar comando
./cve-2025-34328.sh -t 10.0.0.5 -c "whoami /all"

# 3) Limpiar el webshell
./cve-2025-34328.sh -t 10.0.0.5 -x
```

---

## 📖 Descripción

Implementación propia en **Bash** de la vulnerabilidad **CVE-2025-34328** que afecta a los productos **AudioCodes Fax Server** y **AudioCodes Auto-Attendant IVR Appliance** hasta la versión **2.6.23 inclusive**.

La vulnerabilidad reside en el componente de administración web **F2MAdmin / F2E**, que expone un endpoint de gestión de scripts (`ajaxScript.php?action=saveScript`) **sin requerir autenticación**. A través de un **path traversal** en el parámetro `name`, un atacante puede escribir archivos arbitrarios en el directorio web servido (`C:\F2MAdmin\F2E\`), lo que permite subir un webshell PHP y ejecutar comandos con privilegios de **`NT AUTHORITY\SYSTEM`** en despliegues Windows.

Este script está pensado como **PoC de validación** para laboratorios y engagements autorizados. Incluye detección de HTTPS, soporte para puertos personalizados, bypass de certificados no confiables y una **función de clean-up** integrada para eliminar el webshell tras la validación.

---

## 🎯 Vulnerabilidades

| CVE | Componente | Impacto | CVSS v4.0 |
|-----|------------|---------|-----------|
| **CVE-2025-34328** | AudioCodes F2MAdmin / F2E (Fax Server & Auto-Attendant IVR Appliance) | Pre-auth RCE como `SYSTEM` | **9.3 Critical** |


**Clasificación:**
- **CWE-434**: Unrestricted Upload of File with Dangerous Type
- **Vector**: `AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H`

---

## ✨ Características

- ✅ Escrito **100% en Bash** (solo requiere `curl`).
- ✅ **Pre-auth**: no necesita credenciales en el target.
- ✅ **Path traversal** en el parámetro `name` para escribir fuera del directorio permitido.
- ✅ **Webshell PHP** mínimo (`system($_GET["c"])`) que se ejecuta como `SYSTEM`.
- ✅ **Detección automática de vulnerabilidad** antes de explotar.
- ✅ **Soporte para HTTP y HTTPS** (`-s`).
- ✅ **Puertos personalizados** (`-P` o `host:puerto` en el target).
- ✅ **Certificados autofirmados / no confiables** (`-k`).
- ✅ **Función de clean-up integrada** (`-x`) para eliminar el webshell tras la validación.
- ✅ **Verificación post-borrado** del clean-up (re-GET al webshell).
- ✅ **Exit codes diferenciados** para scripting y automatización.
- ✅ **Mensajes coloreados** y modo verbose (`-v`).

---

## 📋 Requisitos

- **Bash 4.0+**
- **`curl`** (preinstalado en la mayoría de sistemas Linux/macOS)
- Acceso de red al appliance objetivo
- Sin dependencias binarias externas

```bash
# Debian / Ubuntu
sudo apt install curl

# macOS
brew install curl
```

---
**Si eres un atacante:** recuerda que el uso no autorizado de esta herramienta es un delito. No arruines tu vida por un flag.
