# Medidor de Señal — UTN FRT

![Estado](https://img.shields.io/badge/UTN%20FRT-Comunicaci%C3%B3n%20de%20Datos-1849C6?style=flat-square)
![Web](https://img.shields.io/badge/Web-HTML5%20%2F%20CSS3%20%2F%20JS-F7DF1E?style=flat-square&logo=javascript&logoColor=000)
![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=000)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(.NET%20%2F%20Python)-0078D6?style=flat-square&logo=windows&logoColor=fff)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-222222?style=flat-square&logo=github)

Sistema multiplataforma de **medición, telemetría colaborativa y análisis estadístico** de la calidad de conexiones móviles (2G/3G/4G/5G), WiFi y cableadas (Ethernet), contrastado en tiempo real con los modelos matemáticos de la cátedra de **Comunicación de Datos** de la **Universidad Tecnológica Nacional — Facultad Regional Tucumán (UTN FRT)**.

> **Accesos rápidos (GitHub Pages)**
> - **Medidor Web:** https://benjita44.github.io/medidor-utn/
> - **Panel de Estadísticas:** https://benjita44.github.io/medidor-utn/estadisticas.html
> - **Modo en Vivo (proyección en aula con QR):** https://benjita44.github.io/medidor-utn/estadisticas.html#vivo
> - **Descarga directa Android (APK):** [MedidorSenal-UTN.apk](https://benjita44.github.io/medidor-utn/MedidorSenal-UTN.apk)
> - **Descarga directa Windows (EXE):** [MedidorSenal-UTN.exe](https://benjita44.github.io/medidor-utn/MedidorSenal-UTN.exe)
> - **Informe Final del Proyecto:** [INFORME_FINAL_MEDIDOR_DE_SENAL.pdf](./INFORME_FINAL_MEDIDOR_DE_SENAL.pdf) · [Versión Markdown](./INFORME_FINAL_MEDIDOR_DE_SENAL.md)

---

## Tabla de Contenidos

1. [¿Qué hace este proyecto?](#qué-hace-este-proyecto)
2. [Arquitectura del Sistema](#arquitectura-del-sistema)
3. [Fundamento Teórico Integrado](#fundamento-teórico-integrado)
4. [Manual de Instalación — Android](#manual-de-instalación--android)
5. [Manual de Instalación — Windows](#manual-de-instalación--windows)
6. [Uso desde Navegador Web y Modo en Vivo](#uso-desde-navegador-web-y-modo-en-vivo)
7. [Configuración de Backend Propio (Google Sheets)](#configuración-de-backend-propio-google-sheets)
8. [Estructura del Repositorio](#estructura-del-repositorio)
9. [Protocolo de Medición y Limitaciones](#protocolo-de-medición-y-limitaciones)
10. [Autores y Contexto Académico](#autores-y-contexto-académico)

---

## ¿Qué hace este proyecto?

A diferencia de un test de velocidad comercial genérico (*Speedtest*, *Fast.com*), **Medidor de Señal UTN FRT** vincula cada prueba de red con la física de las telecomunicaciones:

- **Mide con un protocolo estandarizado:** Velocidad de bajada (Mbps), subida (Mbps), latencia mediana (ms) y jitter (ms) contra `speed.cloudflare.com`.
- **Captura telemetría real del enlace:** Tipo de conexión (`WiFi`, `Datos móviles` o `Cable`), tecnología (`2G/3G/4G/5G`, `802.11n/ac/ax`, `Ethernet`), operadora/ISP y ASN, intensidad de señal (`RSSI` / `RSRP` en dBm), `SINR`, ancho de canal (`MHz`) y geolocalización GPS opcional.
- **Calcula automáticamente la teoría de cátedra:** Convierte dBm a potencia lineal (`mW` hasta `aW`), obtiene el piso de ruido térmico de Johnson-Nyquist, corrige el RSRP de una subportadora LTE al canal completo, estima la SNR y compara el caudal medido frente al límite teórico de **Shannon-Hartley** (o **Nyquist 4D-PAM5** en Ethernet).
- **Analiza colaborativamente en el aula:** Centraliza las mediciones de todos los dispositivos en un esquema de **31 variables**, generando estadísticas descriptivas, correlación de Pearson ($r$), gráfico de dispersión frente a la curva de Shannon, mapa georreferenciado (Leaflet + OpenStreetMap) y exportación CSV compatible con Excel en español.

---

## Arquitectura del Sistema

![Arquitectura del Sistema — Medidor de Señal UTN FRT](./arquitectura_sistema_utn_frt.jpg)

| Componente | Tecnología | Rol principal |
| :--- | :--- | :--- |
| **Cliente Web** (`index.html`) | HTML5, CSS3, JS Vanilla | Acceso universal sin instalación (incluye iOS/Safari) con velocímetro SVG logarítmico y diagnóstico RF. |
| **App Android** (`MedidorSenal-UTN.apk`) | Java · Android SDK (API 26–34) | Lectura nativa del módem (`TelephonyManager`: RSRP, RSRQ, SINR, banda/MHz; `WifiManager`: RSSI) y GPS. |
| **App Windows** (`MedidorSenal-UTN.exe`) | C# · WinForms (.NET 4.x) | Aplicación de escritorio con lectura WiFi (`netsh`), datos WMI del equipo y monitoreo periódico. |
| **CLI Windows** (`pc/medidor_pc.py`) | Python 3 (stdlib) | Script sin dependencias para pruebas automatizadas, monitoreo por consola y respaldo CSV. |
| **Panel Estadístico** (`estadisticas.html`) | Chart.js · Leaflet · QRCode.js | Filtros multidimensionales, curva de Shannon interactiva, mapa y **Modo en Vivo (`#vivo`)** para aula. |
| **Backend Nube** (`backend/google-apps-script.gs`) | Google Apps Script + Sheets | API REST sin servidor con `LockService`, validación de rangos físicos y sanitización anti-inyección. |
| **Servidor Local** (`server.js`) | Node.js puro (sin dependencias) | Sirve la web localmente y expone `/api/senal` leyendo `netsh wlan show interfaces` en Windows. |

---

## Fundamento Teórico Integrado

El módulo [`teoria.js`](./teoria.js) (y sus implementaciones equivalentes en Android, C# y Python) ejecuta en tiempo real las ecuaciones de las **Unidades 3, 5 y 7** de la cátedra:

| Concepto | Fórmula | Aplicación en el sistema |
| :--- | :--- | :--- |
| **Potencia lineal (U3)** | $P[\text{mW}] = 10^{\text{dBm}/10}$ | Conversión automática a `mW`, `µW`, `nW`, `pW`, `fW` o `aW`. |
| **Ruido térmico (U3)** | $N = k \cdot T \cdot B$ | Con $k = 1{,}38 \times 10^{-23}\text{ J/K}$, $B$ en MHz y $T$ en °C (ej.: $20\text{ MHz}, 25\,^\circ\text{C} \Rightarrow -100{,}8\text{ dBm}$). |
| **Corrección RSRP LTE/NR (U2, U3, U7)** | $S[\text{dBm}] = \text{RSRP} + 10 \cdot \log_{10}(12 \cdot 5 \cdot B_{\text{MHz}})$ | Pasa de una subportadora de $15\text{ kHz}$ a la potencia total del canal. En WiFi el RSSI ya es potencia total. |
| **Relación Señal / Ruido (U3)** | $\text{SNR}[\text{dB}] = S[\text{dBm}] - N[\text{dBm}]$ | Comparada contra la `SINR` real medida por el módem en Android. |
| **Capacidad de Shannon (U5)** | $C = B \cdot \log_2\left(1 + 10^{\text{SNR}/10}\right)$ | Cota superior ideal + curva práctica ajustada por figura de ruido y overhead en el gráfico de dispersión. |
| **Ethernet 1000BASE-T (U5, U7)** | $C_{\text{Nyquist}} = 2 \cdot B \cdot \log_2(M)$ y $\text{SNR}_{\min} = 2^{R/B} - 1$ | Aplicado en conexiones cableadas ($B = 250\text{ MHz}$, modulación `4D-PAM5`, $M = 5$). |
| **Correlación estadística** | Coeficiente $r$ de Pearson | Mide la correlación lineal entre intensidad de señal (`dBm`) y velocidad de bajada (`Mbps`). |

---

## Manual de Instalación — Android

La aplicación nativa Android permite leer directamente desde el hardware del teléfono los parámetros de radiofrecuencia que los navegadores bloquean (**RSRP, RSRQ, SINR, ancho de canal en MHz y RSSI WiFi**), además de incluir el panel de estadísticas y tema claro/oscuro.

### Requisitos mínimos
- **Sistema operativo:** Android 8.0 (Oreo, API 26) o superior.
- **Conexión:** WiFi o Datos Móviles activos.
- **Espacio libre:** ~5 MB.

### Opción A: Instalación directa mediante APK (Recomendada)

1. **Descargar el archivo APK** desde tu celular Android usando cualquiera de estas vías:
   - Descarga directa: [MedidorSenal-UTN.apk](https://benjita44.github.io/medidor-utn/MedidorSenal-UTN.apk)
   - Desde la versión web (`index.html`), tocando el enlace **"Descargar APK para Android"** que aparece automáticamente al abrirla en un dispositivo Android.
   - Desde este repositorio descargando el archivo `MedidorSenal-UTN.apk` en la raíz.
2. **Abrir el archivo descargado** desde la barra de notificaciones o la app *Archivos / Descargas*.
3. **Permitir la instalación desde orígenes desconocidos** (solo la primera vez):
   - Si Android muestra *"Por seguridad, tu teléfono no puede instalar apps desconocidas de esta fuente"*, tocá **Configuración** y activá **Permitir desde esta fuente** para tu navegador o gestor de archivos.
4. **Confirmar la instalación:**
   - Tocá **Instalar**.
   - *Nota sobre Google Play Protect:* Al tratarse de una aplicación académica no distribuida en Google Play Store, Play Protect puede mostrar una advertencia. Si aparece, tocá **Más detalles** → **Instalar de todos modos**.
5. **Conceder permisos al abrir la app:**
   Al iniciar **Medidor de Señal UTN**, aceptá los permisos solicitados:
   - **Ubicación precisa (`ACCESS_FINE_LOCATION`):** Obligatorio en Android para leer la celda activa (`TelephonyManager`), el SSID/RSSI del WiFi y registrar coordenadas GPS.
   - **Teléfono (`READ_PHONE_STATE`):** Necesario para leer el tipo de red móvil (2G/3G/4G/5G), RSRP, SINR y ancho de canal.
6. **Realizar tu primera medición:**
   - Verificá los datos detectados, elegí el entorno (*Interior*, *Exterior*, *En movimiento*), marcá el consentimiento y tocá **Medir**.
   - Podés alternar entre las pestañas **Medidor** y **Estadísticas**, y cambiar entre tema claro y oscuro desde la barra superior.

### Opción B: Compilar el APK desde el código fuente (Desarrolladores)

Si deseás modificar o compilar la app localmente:

- **Requisitos:** JDK 17, Android SDK (Platform 34) y Gradle 8.9 (o Android Studio).
- **Compilación por línea de comandos:**

```bash
git clone https://github.com/Benjita44/medidor-utn.git
cd medidor-utn/android
gradle assembleDebug --no-daemon
```

El APK generado se ubicará en:
`android/app/build/outputs/apk/debug/app-debug.apk`

> **CI/CD automático:** Cada `push` a la rama `main` que modifique `android/**` dispara el workflow [`.github/workflows/build-android-apk.yml`](./.github/workflows/build-android-apk.yml), que compila el APK con JDK 17 + Gradle 8.9, actualiza `MedidorSenal-UTN.apk` en la raíz y vuelve a desplegar GitHub Pages.

---

## Manual de Instalación — Windows

En Windows existen **tres modalidades** según tu necesidad: la aplicación gráfica lista para usar (`.exe`), el cliente por consola en Python (`.py`) y el servidor web local (`server.js`).

### Opción A: Aplicación de Escritorio Nativa (`MedidorSenal-UTN.exe`) — Recomendada

No requiere instalación ni dependencias adicionales: es un ejecutable portable compilado para .NET Framework 4.x (incluido de fábrica en Windows 10 y 11).

#### Requisitos
- Windows 10 o Windows 11 (64 bits o 32 bits).
- Conexión a Internet (WiFi o Ethernet).

#### Pasos de instalación y uso
1. **Descargar el ejecutable:**
   - Descarga directa: [MedidorSenal-UTN.exe](https://benjita44.github.io/medidor-utn/MedidorSenal-UTN.exe)
   - O desde el repositorio en la raíz (`MedidorSenal-UTN.exe`) o en `pc/MedidorSenal-UTN.exe`.
2. **Guardar en una carpeta local** (por ejemplo, `Escritorio` o `Documentos\MedidorUTN`) y hacer doble clic sobre `MedidorSenal-UTN.exe`.
3. **Aviso de Windows Defender SmartScreen:**
   - Al ser un ejecutable académico sin certificado comercial pago, Windows puede mostrar *"Windows protegió su PC"*.
   - Hacé clic en **Más información** y luego en **Ejecutar de todas formas**.
4. **Uso de la aplicación:**
   - Detecta automáticamente fabricante/modelo del equipo (`Win32_ComputerSystem`), nombre de host, proveedor/ISP y, si estás por WiFi, lee el **RSSI en dBm**, banda, canal y estándar de radio mediante `netsh wlan show interfaces`.
   - Permite realizar mediciones individuales o activar el **modo de monitoreo periódico** (definiendo intervalo en segundos), cambiar entre tema claro/oscuro y enviar automáticamente los datos a la planilla compartida.

#### Recompilar `MedidorSenal-UTN.exe` desde el código fuente (Opcional)
No necesitás Visual Studio; podés usar el compilador `csc.exe` incluido en Windows (PowerShell):

```powershell
& "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe" `
  /target:winexe `
  /out:MedidorSenal-UTN.exe `
  /reference:System.Drawing.dll,System.Management.dll,System.Web.Extensions.dll,System.Windows.Forms.dll `
  pc\MedidorSenalPC.cs
```

---

### Opción B: Cliente de Línea de Comandos en Python (`pc/medidor_pc.py`)

Ideal para automatizar campañas de medición en laboratorios o registrar series temporales. Utiliza únicamente la **biblioteca estándar de Python 3** (no requiere `pip install`).

#### Requisitos
- Windows 10 / 11 (para lectura WiFi vía `netsh`).
- Python 3.8 o superior ([python.org](https://www.python.org/downloads/)).

#### Pasos
1. Cloná o descargá el repositorio:
   ```powershell
   git clone https://github.com/Benjita44/medidor-utn.git
   cd medidor-utn\pc
   ```
2. Ejecutá una medición única:
   ```powershell
   py medidor_pc.py
   ```
3. **Ejemplos de monitoreo periódico:**
   ```powershell
   # 10 mediciones, una cada 60 segundos (por defecto)
   py medidor_pc.py --repetir 10

   # 10 mediciones cada 30 segundos etiquetando entorno y ubicación
   py medidor_pc.py --repetir 10 --cada 30 --lugar "Interior" --comentario "Laboratorio 2"
   ```
4. Además de sincronizar con Google Sheets, guarda un respaldo local automático en `pc/mediciones_pc.csv`.

---

### Opción C: Servidor Web Local con Lectura WiFi (`server.js`)

Permite correr la interfaz web (`index.html` y `estadisticas.html`) localmente en Windows habilitando el endpoint `/api/senal`, que consulta `netsh wlan show interfaces` para que el navegador reciba el RSSI real de tu placa WiFi.

#### Requisitos
- Node.js 16 o superior ([nodejs.org](https://nodejs.org/)). No requiere `npm install`.

#### Pasos
```powershell
git clone https://github.com/Benjita44/medidor-utn.git
cd medidor-utn
node server.js
```

Una vez iniciado, abrí en tu navegador:
- **Panel de Estadísticas:** `http://localhost:3000/estadisticas.html`
- **Medidor Web:** `http://localhost:3000/index.html`
- **API de señal WiFi local:** `http://localhost:3000/api/senal`

*(Podés cambiar el puerto definiendo la variable de entorno `PORT`, por ejemplo `$env:PORT=8080; node server.js` en PowerShell).*

---

## Uso desde Navegador Web y Modo en Vivo

El cliente web funciona en **cualquier dispositivo** (Android, iOS/iPhone, Windows, macOS, Linux) sin instalar nada:

1. **Medición desde el aula o en campo:** Abrí `https://benjita44.github.io/medidor-utn/`, revisá el equipo/red detectado, completá opcionalmente dBm o barras (en iOS/web), elegí el lugar, aceptá el consentimiento y tocá **Medir**.
2. **Proyección en clase (Modo en Vivo):** Abrí `https://benjita44.github.io/medidor-utn/estadisticas.html#vivo` en el proyector. El panel muestra automáticamente un **código QR** para que los estudiantes escaneen y envíen sus pruebas en tiempo real mientras los gráficos, el mapa y la tabla se actualizan.
3. **Exportación y modo demo:** Desde `estadisticas.html` podés descargar el dataset filtrado en formato **CSV para Excel en español** (BOM UTF-8, separador `;` y coma decimal `,`) o generar un lote de **60 mediciones simuladas** para demostraciones sin conexión.

---

## Configuración de Backend Propio (Google Sheets)

El proyecto ya viene conectado a la planilla de la cátedra, pero podés desplegar tu propia base de datos gratuita en Google Sheets en 1 minuto:

1. Creá una hoja de cálculo nueva en [sheets.new](https://sheets.new).
2. En el menú superior, abrí **Extensiones → Apps Script**.
3. Borrá el código por defecto y pegá el contenido completo de [`backend/google-apps-script.gs`](./backend/google-apps-script.gs).
4. Hacé clic en **Implementar → Nueva implementación → Aplicación web**:
   - **Ejecutar como:** `Yo`
   - **Quién tiene acceso:** `Cualquier persona`
5. Copiá la URL generada y pegala en la propiedad `SCRIPT_URL` dentro de [`config.js`](./config.js) (si dejás `SCRIPT_URL: ""`, la web operará exclusivamente con almacenamiento local en el navegador).

---

## Estructura del Repositorio

```text
medidor-utn/
├── index.html                           # Cliente web de medición (velocímetro SVG + diagnóstico RF)
├── estadisticas.html                    # Panel estadístico, curva de Shannon, mapa Leaflet y Modo en Vivo
├── estilos.css                          # Sistema de diseño (tema claro técnico / oscuro osciloscopio)
├── config.js                            # Configuración de endpoint (SCRIPT_URL), host de velocidad y 31 campos
├── teoria.js                            # Motor matemático (Unidades 3, 5 y 7: dBm, kTB, RSRP, Shannon, PAM5)
├── server.js                            # Servidor HTTP local en Node.js puro + /api/senal (netsh Windows)
├── MedidorSenal-UTN.apk                 # Instalador Android compilado listo para descargar
├── MedidorSenal-UTN.exe                 # Ejecutable Windows portable listo para descargar
├── arquitectura_sistema_utn_frt.jpg     # Diagrama de arquitectura en tres capas
├── INFORME_FINAL_MEDIDOR_DE_SENAL.pdf   # Informe final académico (también en .md y .docx)
├── android/                             # Proyecto fuente Android nativo (Java, Gradle, API 26–34)
│   └── app/src/main/
│       ├── AndroidManifest.xml
│       └── java/ar/edu/utn/frt/medidor/
│           ├── MainActivity.java        # Medición RF (TelephonyManager/WifiManager), GPS y envío
│           ├── EstadisticasPanel.java   # Panel de estadísticas nativo en Android
│           └── Tema.java                # Paleta claro/oscuro
├── pc/                                  # Clientes nativos para PC Windows
│   ├── MedidorSenalPC.cs                # Código fuente C# WinForms de MedidorSenal-UTN.exe
│   ├── MedidorSenal-UTN.exe             # Copia del ejecutable portable Windows
│   ├── medidor_pc.py                    # Cliente CLI en Python 3 (monitoreo y respaldo CSV)
│   └── mediciones_pc.csv                # Respaldo local de mediciones por consola
├── backend/
│   └── google-apps-script.gs            # Backend serverless para Google Sheets (doGet / doPost)
├── fuentes_teoria/                      # Material bibliográfico y apuntes de la cátedra (Unidades 1–9)
└── .github/workflows/
    ├── build-android-apk.yml            # Compilación automática del APK en GitHub Actions
    └── deploy-pages.yml                 # Despliegue automático en GitHub Pages
```

---

## Protocolo de Medición y Limitaciones

### Protocolo estándar
1. **Latencia y jitter:** 11 peticiones HTTP a `speed.cloudflare.com/__down?bytes=0` (se descarta la primera por negociación TCP/TLS; latencia = mediana de las 10 restantes; jitter = promedio de diferencias consecutivas).
2. **Bajada:** Bloques progresivos de `0,2 MB`, `2 MB`, `10 MB` y `25 MB` (corte automático si una descarga supera `2,5 s`, descartando el primer bloque de calentamiento).
3. **Subida:** Cargas útiles progresivas de `0,2 MB`, `1 MB`, `4 MB` y `10 MB` con la misma regla de corte de `2,5 s`.
4. **Privacidad:** Requiere consentimiento explícito antes de enviar; no almacena números telefónicos ni IPs crudas.

### Limitaciones conocidas
- **Navegadores web e iOS:** Por restricciones de seguridad de los navegadores y de Apple iOS, la versión web no puede leer `dBm` ni `SINR` directamente del módem (se ofrece ingreso manual opcional; para lectura automática real se utiliza la App Android o los clientes Windows).
- **Límite ideal vs. caudal real:** La capacidad de Shannon $C = B \cdot \log_2(1 + S/N)$ es una cota asintótica; las redes reales operan por debajo debido a la figura de ruido del receptor, interferencia cocanal, control de errores (ARQ/FEC), encabezados de protocolo y congestión de celda.

---

## Autores y Contexto Académico

Proyecto Final desarrollado para la cátedra **Comunicación de Datos** — **Ingeniería en Sistemas de Información (Comisión 3K4)** — **Universidad Tecnológica Nacional, Facultad Regional Tucumán (UTN FRT)**.

- **Bringas, Gonzalo Matías** — Legajo 50656
- **Guardia Molina, Benjamín** — Legajo 48246

*San Miguel de Tucumán, Argentina — 2026.*
