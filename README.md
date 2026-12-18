# Ecosistema de Aplicaciones de Gestión — Portfolio Técnico

Colección de aplicaciones de escritorio, web y automatización desarrolladas para optimizar procesos administrativos, control de personal, cobranzas, facturación y gestión de stock.

> **Nota:** Los repositorios de código fuente son **privados** por contener lógica de negocio interna. Este repositorio público funciona como **ficha técnica y portfolio** con la descripción, arquitectura, tecnologías y funcionalidades de cada sistema.

---

## Arquitectura General

```mermaid
flowchart LR
    Hub["App Hub (Panel Central)"] --> Huellas["App Huellas (Asistencia)"]
    Hub --> Recibos["Recibos de Sueldo V1 & V2"]
    Hub --> Stock["App Stock (Maestranza)"]
    Hub --> Debitos["Gestor de Débitos & Rechazos"]
    Hub --> Facturas["Facturas ARCA & Comprobantes"]
    Hub --> Token["App Tokenización"]
    Agenda["App Agenda (Público)"] -.-> GCal["Google Calendar API"]
```

---

## Catálogo de Sistemas

### 1. Plataforma de Recibos de Sueldo Digitales (V1 & V2)
* **Repositorios privados:** `App-Recibos-Sueldo` / `recibos-v2-studio` / `plataforma-recibos-embv`
* **Descripción:** Sistema integral para el procesamiento automático de recibos de sueldo en PDF, separación individual por empleado, firma digital, trazabilidad de descargas y portal web con autenticación de dos factores (2FA/TOTP).
* **Tecnologías:** Python, PyMuPDF / ReportLab, Google Drive API, Wix Velo (JS/HTML/CSS), TOTP 2FA.
* **Funcionalidades:**
  * Separación automática de lotes de recibos en PDF por CUIL/empleado.
  * Subida automatizada a la nube y generación de enlaces seguros.
  * Portal de empleados con login 2FA, visualización de historial y registro de IP/fecha de descarga.
  * Envío de notificaciones y generación de resúmenes en Excel.

---

### 2. Control de Asistencia y Puntualidad (`App-Huellas`)
* **Repositorio privado:** `App-Huellas`
* **Descripción:** Aplicación de escritorio para procesar archivos matriciales exportados por relojes biométricos de huellas digitales, evaluando puntualidad, turnos cortados, ausencias y horas extras.
* **Tecnologías:** Python, PyQt6, SQLite, `xlrd`, `openpyxl`, ReportLab.
* **Funcionalidades:**
  * Importación y depuración automática de marcas duplicadas (rebotes de lector).
  * Configuración de horarios habituales por empleado y soporte para turnos cortados.
  * Detección de tolerancias (normal, tardanza, falta grave) y marcas incompletas.
  * Corrección manual por RRHH y asignación de justificaciones (certificado médico, vacaciones, francos).
  * Exportación de resumen general en Excel y ficha individual en PDF lista para firma.

---

### 3. Sistema de Stock y Maestranza (`App-Stock`)
* **Repositorio privado:** `App-Stock`
* **Descripción:** Aplicación web para el control de inventario, movimientos de insumos y mantenimiento en tiempo real.
* **Tecnologías:** JavaScript, Wix Velo, Supabase (PostgreSQL), SQL Migrations.
* **Funcionalidades:**
  * Registro de ingresos, egresos y stock crítico de materiales.
  * Integración backend con Supabase mediante servicios dedicados y keep-alive automático.
  * Documentación de arquitectura y migraciones SQL versionadas.

---

### 4. Gestor de Débitos Automáticos (`App-Gestor-de-Debitos`)
* **Repositorio privado:** `App-Gestor-de-Debitos`
* **Descripción:** Herramienta de escritorio para la gestión, cruce de datos y seguimiento de cobranzas por débito automático.
* **Tecnologías:** Python, PyQt6 / GUI, PyMySQL, motores de emparejamiento (`matching_engine`).
* **Funcionalidades:**
  * Conexión directa a base de datos de cobranzas.
  * Parseo de reportes bancarios y cruce automático con padrón de clientes.
  * Asistente de comunicación para seguimiento de casos pendientes.

---

### 5. Conciliación y Análisis de Rechazos (`App-Rechazos-Conciliacion`)
* **Repositorio privado:** `App-Rechazos-Conciliacion`
* **Descripción:** Sistema de análisis y conciliación de devoluciones bancarias (1.º y 2.º vencimiento) para identificar motivos de rechazo y regularizar cuentas.
* **Tecnologías:** Python, SQLite/DB Service, parsers de archivos bancarios (TXT/CSV).
* **Funcionalidades:**
  * Lectura y normalización de archivos de presentación y devolución bancaria.
  * Clasificación automática de rechazos y generación de reportes de conciliación.

---

### 6. Personalizador de Facturas ARCA (`App-Facturas-ARCA`)
* **Repositorio privado:** `App-Facturas-ARCA`
* **Descripción:** Utilidad para personalizar comprobantes y facturas emitidas por ARCA con identidad visual institucional.
* **Tecnologías:** Python, procesamiento de PDFs e imágenes.
* **Funcionalidades:**
  * Estampado automático de logotipos e identidad corporativa sobre facturas PDF generadas.

---

### 7. Procesador de Comprobantes de Pago (`App-Comprobantes-de-Pago`)
* **Repositorio privado:** `App-Comprobantes-de-Pago`
* **Descripción:** Herramienta para generar, formatear y estampar firma e imagen institucional en comprobantes y recibos de pago.
* **Tecnologías:** Python, procesamiento de imágenes y PDFs.
* **Funcionalidades:**
  * Generación de comprobantes en formato A4 con logotipo y firma digitalizada.

---

### 8. Sistema de Tokenización (`App-Tokenizacion`)
* **Repositorio privado:** `App-Tokenizacion`
* **Descripción:** Módulo y documentación técnica para la tokenización y procesamiento seguro de liquidaciones (`Debliq`).
* **Tecnologías:** Python, procesamiento de archivos de liquidación estructurados.
* **Funcionalidades:**
  * Validación, parseo y tokenización de lotes de liquidación.

---

### 9. Hub Central de Aplicaciones (`App-Hub`)
* **Repositorio privado:** `App-Hub`
* **Descripción:** Panel web local centralizado para lanzar, monitorear y respaldar todas las aplicaciones del ecosistema desde un único lugar.
* **Tecnologías:** Python (servidor web local), HTML5, CSS3, JavaScript, scripts `.bat`/`.vbs`.
* **Funcionalidades:**
  * Lanzador unificado de aplicaciones locales.
  * Gestor de backups centralizado (`backup_manager.py`).
  * Ejecución silenciosa en segundo plano.

---

### 10. Agenda Laboral (`App-Agenda` — Repositorio Público)
* **Repositorio público:** [`hernancarreno01/App-Agenda`](https://github.com/hernancarreno01/App-Agenda)
* **Descripción:** Aplicación de escritorio para gestión de tareas, eventos, servicios recurrentes y notas diarias con sincronización bidireccional con Google Calendar.
* **Tecnologías:** Python, PyQt6, SQLite, Google Calendar API, PyInstaller.

---

## Contacto
Desarrollado por **Hernán Carreño** — [`github.com/hernancarreno01`](https://github.com/hernancarreno01)
