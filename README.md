<div align="center">

# 🚀 Ecosistema de Aplicaciones de Gestión — EMBV

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&color=38BDF8&center=true&vCenter=true&width=620&lines=Suite+de+Automatizaci%C3%B3n%2C+RRHH%2C+Finanzas+y+Stock;Python+%2B+PyQt6+%2B+Supabase+%2B+Wix+Velo+%2B+Cloud)](https://github.com/hernancarreno01)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Wix Velo](https://img.shields.io/badge/Wix_Velo-0C63CE?style=flat-square&logo=wix&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google_APIs-4285F4?style=flat-square&logo=google&logoColor=white)

> 🔒 **Portfolio Técnico Público:** Los repositorios de código fuente son **privados** por contener lógica de negocio e infraestructura interna. Este espacio documenta la arquitectura, tecnologías y funcionalidades de cada sistema.

</div>

---

## 🧩 Arquitectura del Ecosistema

```mermaid
flowchart LR
    Hub["🖥️ App Hub<br/>(Panel Central)"] --> Huellas["👆 App Huellas<br/>(Asistencia)"]
    Hub --> Recibos["📄 Recibos V1 & V2<br/>(Portal + 2FA)"]
    Hub --> Stock["📦 App Stock<br/>(Maestranza)"]
    Hub --> Debitos["💳 Gestor Débitos<br/>& Rechazos"]
    Hub --> Facturas["🧾 Facturas ARCA<br/>& Comprobantes"]
    Hub --> Token["🔐 Tokenización<br/>(Debliq)"]
    Agenda["📅 App Agenda<br/>(Público)"] -.-> GCal["☁️ Google Calendar"]
```

---

## 🛠️ Catálogo de Sistemas

### 1. 📄 Plataforma de Recibos de Sueldo Digitales (V1 & V2)
![Privado](https://img.shields.io/badge/Repo-Privado-EF4444?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Wix Velo](https://img.shields.io/badge/Wix_Velo-0C63CE?style=flat-square&logo=wix&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google_Drive-4285F4?style=flat-square&logo=googledrive&logoColor=white)

Sistema integral para el procesamiento automático de recibos de sueldo en PDF, separación individual por empleado, firma digital, trazabilidad de descargas y portal web con autenticación de dos factores (**2FA / TOTP**).

<details>
<summary><b>✨ Ver funcionalidades principales</b></summary>
<br/>

* Separación automática de lotes de recibos en PDF por CUIL/empleado.
* Subida automatizada a la nube y generación de enlaces seguros.
* Portal de empleados con login 2FA, visualización de historial y registro de IP/fecha de descarga.
* Envío de notificaciones y generación de resúmenes en Excel.

</details>

---

### 2. 👆 Control de Asistencia y Puntualidad (`App-Huellas`)
![Privado](https://img.shields.io/badge/Repo-Privado-EF4444?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

Aplicación de escritorio para procesar archivos matriciales exportados por relojes biométricos de huellas digitales, evaluando puntualidad, turnos cortados, ausencias y horas extras.

<details>
<summary><b>✨ Ver funcionalidades principales</b></summary>
<br/>

* Importación y depuración automática de marcas duplicadas (rebotes de lector).
* Configuración de horarios habituales por empleado y soporte para **turnos cortados**.
* Detección de tolerancias (normal, tardanza, falta grave) y marcas incompletas.
* Corrección manual por RRHH y asignación de justificaciones (certificado médico, vacaciones, francos).
* Exportación de resumen general en **Excel** y ficha individual en **PDF** lista para firma.

</details>

---

### 3. 📦 Sistema de Stock y Maestranza (`App-Stock`)
![Privado](https://img.shields.io/badge/Repo-Privado-EF4444?style=flat-square&logo=github&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Aplicación web para el control de inventario, movimientos de insumos y mantenimiento en tiempo real.

* Registro de ingresos, egresos y stock crítico de materiales.
* Integración backend con Supabase mediante servicios dedicados, migraciones SQL versionadas y *keep-alive* automático.

---

### 4. 💳 Gestor de Débitos Automáticos (`App-Gestor-de-Debitos`)
![Privado](https://img.shields.io/badge/Repo-Privado-EF4444?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

Herramienta de escritorio para la gestión, cruce de datos y seguimiento de cobranzas por débito automático.

* Conexión directa a base de datos de cobranzas.
* Parseo de reportes bancarios y cruce automático con padrón de clientes (`matching_engine`).
* Asistente de comunicación para seguimiento de casos pendientes.

---

### 5. 🔍 Conciliación y Análisis de Rechazos (`App-Rechazos-Conciliacion`)
![Privado](https://img.shields.io/badge/Repo-Privado-EF4444?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

Sistema de análisis y conciliación de devoluciones bancarias (1.º y 2.º vencimiento) para identificar motivos de rechazo y regularizar cuentas.

* Lectura y normalización de archivos de presentación y devolución bancaria (TXT/CSV).
* Clasificación automática de rechazos y generación de reportes de conciliación.

---

### 6. 🧾 Facturas ARCA & Comprobantes de Pago
![Privado](https://img.shields.io/badge/Repos-Privados-EF4444?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

* **`App-Facturas-ARCA`:** Estampado automático de logotipos e identidad corporativa sobre facturas PDF emitidas por ARCA.
* **`App-Comprobantes-de-Pago`:** Generación y formateo de comprobantes de pago en A4 con logotipo y firma digitalizada.

---

### 7. 🔐 Tokenización (`App-Tokenizacion`) & 🖥️ Hub Central (`App-Hub`)
![Privado](https://img.shields.io/badge/Repos-Privados-EF4444?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)

* **`App-Tokenizacion`:** Validación, parseo y tokenización segura de lotes de liquidación (`Debliq`).
* **`App-Hub`:** Panel web local centralizado para lanzar, monitorear y respaldar (`backup_manager.py`) todas las aplicaciones del ecosistema desde un único lugar.

---

### 8. 📅 Agenda Laboral (`App-Agenda`)
![Público](https://img.shields.io/badge/Repo-Público-22C55E?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google_Calendar-4285F4?style=flat-square&logo=googlecalendar&logoColor=white)

Aplicación de escritorio para gestión de tareas, eventos, servicios recurrentes y notas diarias con sincronización bidireccional con Google Calendar.  
👉 [**Ver repositorio público**](https://github.com/hernancarreno01/App-Agenda)

---

<div align="center">

Desarrollado por **Hernán Carreño** · [GitHub](https://github.com/hernancarreno01) · [radioportatil@gmail.com](mailto:radioportatil@gmail.com)

</div>
