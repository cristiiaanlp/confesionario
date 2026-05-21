# Cómo compilar Confesionario para Play Store

Guía paso a paso, de cero. Sigue por orden y no te saltes pasos.

## 0. Resumen y realidad del calendario

**Te lo digo claro antes de nada:** publicar mañana en Play Store NO es posible para una cuenta de desarrollador personal nueva, por reglas de Google (no por el código). Te lo explico al final, en "Calendario realista". El código sí queda listo hoy para que en cuanto Google te autorice subas el `.aab` en una hora.

---

## 1. Lo que vas a instalar (una sola vez)

| Software | Para qué | Tamaño |
|---|---|---|
| **Node.js 20 LTS** | Capacitor lo necesita | ~80 MB |
| **Android Studio Koala o superior** | Compila el APK/AAB | ~1 GB |
| **Java JDK 17** | (Android Studio lo trae) | incluido |

### 1.1 Node.js
1. Ve a https://nodejs.org/
2. Descarga "LTS" (Long Term Support).
3. Instala con todas las opciones por defecto.
4. Abre PowerShell y comprueba:
   ```powershell
   node -v
   npm -v
   ```
   Si te da número de versión, listo.

### 1.2 Android Studio
1. https://developer.android.com/studio
2. Descarga e instala con "Standard" type.
3. La primera vez tarda en bajar el Android SDK (~3 GB). Dale tiempo.
4. Al abrirlo: `More Actions > SDK Manager > SDK Platforms`. Marca:
   - Android 14 (API 34) ← **obligatorio para Play Store**
   - Android 13 (API 33)
5. En `SDK Tools` marca:
   - Android SDK Build-Tools 34
   - Android SDK Command-line Tools (latest)
   - Android Emulator (opcional, si quieres probar sin móvil físico)
6. Acepta las licencias y deja que descargue.

### 1.3 Variables de entorno (Windows)
Abre PowerShell como administrador y ejecuta:

```powershell
[System.Environment]::SetEnvironmentVariable('ANDROID_HOME', "$env:LOCALAPPDATA\Android\Sdk", 'User')
[System.Environment]::SetEnvironmentVariable('Path', $env:Path + ";$env:LOCALAPPDATA\Android\Sdk\platform-tools;$env:LOCALAPPDATA\Android\Sdk\cmdline-tools\latest\bin", 'User')
```

Cierra y reabre PowerShell. Comprueba:
```powershell
$env:ANDROID_HOME
```
Debe imprimir la ruta al SDK.

---

## 2. Preparar el proyecto Capacitor

Abre PowerShell en la carpeta del proyecto (donde está `confesionario.html`):

```powershell
cd "c:\Users\T470s\Desktop\WORKFLOWS N8N\Nueva carpeta"
```

### 2.1 Instalar dependencias
```powershell
npm install
```
Tardará 1-2 minutos. Creará la carpeta `node_modules`.

### 2.2 Copiar el HTML al directorio web
```powershell
npm run build
```
Esto copia `confesionario.html` a `www/index.html`. Repítelo cada vez que cambies el HTML.

### 2.3 Añadir la plataforma Android
```powershell
npx cap add android
```
Crea la carpeta `android/` con un proyecto nativo de Android Studio.

### 2.4 Sincronizar
```powershell
npx cap sync android
```
Cada vez que cambies algo del HTML o de la config, ejecuta esto.

---

## 3. Iconos y splash (5 minutos)

Capacitor tiene un asistente que genera todos los tamaños automáticamente.

### 3.1 Generar PNGs desde el SVG
1. Abre `assets/icon.svg` en tu navegador (Chrome / Edge).
2. Botón derecho > "Guardar imagen como..." NO funciona con SVG. Mejor:
3. Ve a https://cloudconvert.com/svg-to-png y convierte `icon.svg` a PNG de **1024 × 1024 px**.
4. Guarda como `resources/icon.png` (crea la carpeta).
5. Crea también `resources/splash.png` (2732 × 2732, fondo morado oscuro #0a0014 con el icono centrado más pequeño). Puedes usar Photopea (gratis online) o cualquier editor.

Alternativa más rápida: usa este generador online que te da el icon y splash ya correctos: https://easyappicon.com/ o https://appicon.co/

### 3.2 Instalar el generador
```powershell
npm install --save-dev @capacitor/assets
```

### 3.3 Generar todos los tamaños
```powershell
npx capacitor-assets generate --android
```
Esto rellena `android/app/src/main/res/` con todos los iconos en sus densidades correctas.

---

## 4. Abrir en Android Studio y probar

```powershell
npx cap open android
```
Se abrirá Android Studio cargando el proyecto. Espera 2-5 minutos la primera vez (sincroniza Gradle).

### 4.1 Probar en tu móvil (recomendado)
1. En el móvil: `Ajustes > Acerca del teléfono`, toca 7 veces "Número de compilación" para activar opciones de desarrollador.
2. En las nuevas "Opciones de desarrollador": activa **Depuración por USB**.
3. Conecta el móvil al PC por USB. Acepta la confirmación en el móvil.
4. En Android Studio, arriba a la derecha, en el desplegable de dispositivos, debe aparecer tu móvil.
5. Pulsa el botón verde "Run" (►). La app se instala y abre en tu móvil.

### 4.2 Probar en emulador (alternativa)
1. En Android Studio: `Tools > Device Manager > Create Virtual Device`.
2. Pixel 7, API 34. Descarga si te lo pide.
3. Lánzalo y pulsa Run.

**JUEGA UNA PARTIDA ENTERA EN EL MÓVIL antes de seguir.** Comprueba que:
- Las pantallas pasan bien.
- La vibración funciona.
- Las confesiones se guardan y revelan.
- No hay textos cortados.

---

## 5. Cambios finales antes de compilar para producción

### 5.1 Versión y nombre
Abre `android/app/build.gradle` y revisa:

```gradle
defaultConfig {
    applicationId "com.confesionario.app"
    minSdkVersion 22
    targetSdkVersion 34
    versionCode 1
    versionName "1.0.0"
}
```

Para futuras actualizaciones: incrementa `versionCode` (entero) y `versionName` (legible).

### 5.2 Nombre visible de la app
Abre `android/app/src/main/res/values/strings.xml`:
```xml
<string name="app_name">Confesionario</string>
<string name="title_activity_main">Confesionario</string>
<string name="package_name">com.confesionario.app</string>
<string name="custom_url_scheme">com.confesionario.app</string>
```

---

## 6. Generar el keystore (firma de la app)

Esto se hace UNA SOLA VEZ. **Guarda los archivos y contraseñas en lugar seguro**: si los pierdes, NO puedes actualizar la app nunca más.

En PowerShell, dentro de la carpeta del proyecto:

```powershell
keytool -genkey -v -keystore confesionario-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias confesionario
```

Si `keytool` no se reconoce, usa la ruta completa:
```powershell
& "$env:LOCALAPPDATA\Android\Sdk\..\..\..\Program Files\Android\Android Studio\jbr\bin\keytool.exe" -genkey ...
```

Te preguntará:
- Contraseña del keystore: **ANÓTALA**.
- Nombre, organización, ciudad, país, etc. (puedes poner lo que quieras).
- Contraseña del alias: pulsa Enter para usar la misma.

Resultado: archivo `confesionario-release.jks` en tu carpeta. **No lo subas a GitHub ni lo borres jamás.**

---

## 7. Compilar el AAB firmado

### En Android Studio:
1. Menú `Build > Generate Signed Bundle / APK`.
2. Selecciona **Android App Bundle** (AAB), no APK. → Next.
3. **Key store path**: el `.jks` que generaste. Contraseña.
4. **Key alias**: `confesionario`. Contraseña.
5. Marca "Remember passwords".
6. Build Variant: **release**. Marca **V1** y **V2** signature.
7. → Create.

Tarda 1-3 minutos. Al acabar te abrirá la carpeta donde está el AAB:
```
android/app/release/app-release.aab
```

Ese es el archivo que subes a Play Console.

---

## 8. Subir a Play Console

### 8.1 Crear cuenta
1. Ve a https://play.google.com/console
2. Paga 25 USD (pago único de por vida).
3. Rellena los datos de desarrollador. **Importante en 2024-2026**:
   - Si te registras como **Personal**: Google te pedirá verificación de identidad (carnet, foto de tu cara). 1-7 días.
   - Si te registras como **Organización**: necesitas un D-U-N-S Number (https://www.dnb.com/duns-number.html, gratis pero tarda 1-2 semanas).

### 8.2 Crear la app
1. "Crear app" → nombre `Confesionario`, idioma `Español (España)`, app/juego: **Juego**, gratis: **Sí**.
2. Te llevará al panel de configuración. Aquí rellenas TODOS los apartados del menú izquierdo. Usa `STORE_LISTING.md` para copiar el contenido.

### 8.3 Subir el AAB
1. Menú izquierdo: `Production` (o primero `Closed testing` — leer §9).
2. "Crear nueva versión".
3. Sube `app-release.aab`.
4. Notas de la versión: `Lanzamiento inicial.`

### 8.4 Cumple todos los checklists obligatorios
En el panel izquierdo verás todos los pasos con su tick. Tienes que completar TODOS:
- Información de la app
- Política de privacidad (URL — ver `STORE_LISTING.md` §7)
- Acceso a la app
- Anuncios (No)
- Clasificación de contenido (rellena el cuestionario)
- Audiencia y contenido objetivo (17+)
- Compras del gobierno (No)
- Seguridad de los datos (No recopila nada)
- Ficha de Play Store (icono, capturas, descripción)
- Categoría
- Datos de contacto

### 8.5 Revisión
Cuando todo esté en verde, "Enviar a revisión". Google tarda **2 a 7 días** la primera vez.

---

## 9. Calendario realista (LÉELO)

Google introdujo en 2023-2024 una norma que muchos desarrolladores nuevos desconocen:

> **Las cuentas de desarrollador PERSONALES** creadas a partir de noviembre 2023 deben pasar por una fase de **Closed Testing con mínimo 12 testers durante 14 días consecutivos** ANTES de poder publicar en producción.

Lo que esto significa para tu calendario:

| Día | Hito |
|---|---|
| Hoy (D0) | Compilar AAB en local con esta guía. ✓ |
| D0 | Pagar Play Console + iniciar verificación de identidad |
| D1-D7 | Google verifica tu identidad |
| D7 | Subir el AAB a **Closed Testing** track con ≥12 emails de testers |
| D7 | Los testers descargan e instalan |
| D7-D21 | Periodo obligatorio de **14 días** con uso real |
| D21 | Solicitar acceso a Production |
| D22-D28 | Google revisa tu solicitud |
| D28-D30 | App live en Play Store |

**Total realista: 3-4 semanas desde hoy.**

### Atajos posibles
- **Cuenta de Organización**: si te registras como empresa con D-U-N-S, no aplica la norma de 14 días. Pero el D-U-N-S tarda 1-2 semanas en obtenerse.
- **APK directo a usuarios**: puedes generar un APK firmado (en lugar de AAB) y mandarlo por WhatsApp/web a tus amigos para que lo instalen ya. No es Play Store, pero juegas mañana.
- **Tiendas alternativas**: Aptoide, Uptodown, Galaxy Store (Samsung) tienen revisiones más rápidas (24-48 h) si quieres estar en una tienda real ya.

### Lo que sí puedes hacer hoy
1. Compilar el AAB con esta guía (1-2 h).
2. Registrar la cuenta de desarrollador y empezar la verificación de identidad.
3. Publicar la política de privacidad (5 min).
4. Conseguir 12 personas dispuestas a ser testers.
5. Generar capturas y feature graphic.

---

## 10. Cómo generar APK directo (si quieres jugar mañana sin Play Store)

Mismo proceso que el AAB pero en el paso 7 elige **APK** en lugar de Android App Bundle.

El archivo `app-release.apk` resultante:
- Súbelo a tu Google Drive o web.
- Comparte el link.
- Tus amigos: bajan el APK, abren, Android pregunta "¿Permitir instalación de orígenes desconocidos?" → Sí → instala.

Es la forma más rápida de tenerlo funcionando en móviles reales hoy mismo.

---

## 11. Resumen de comandos

```powershell
# Una sola vez:
npm install
npx cap add android
npm install --save-dev @capacitor/assets
npx capacitor-assets generate --android

# Cada vez que cambies el HTML:
npm run sync

# Para abrir Android Studio:
npx cap open android
```

---

## 12. Si algo va mal

- **"node no se reconoce"**: cierra y reabre PowerShell tras instalar Node.
- **"SDK location not found"**: revisa la variable `ANDROID_HOME` del paso 1.3.
- **Gradle sync error**: en Android Studio: `File > Invalidate Caches > Invalidate and Restart`.
- **App se cierra al abrirse en el móvil**: `npx cap sync android` y vuelve a compilar.
- **Vibración no va**: revisa que el móvil de prueba tenga vibración activada en ajustes del sistema.
- **Cualquier otra**: pasa el error a ChatGPT/Claude pegando el mensaje literal, suele ser el camino más rápido.

---

Cualquier duda, ya tienes el código y la documentación. Lo que sigue es paciencia con los plazos de Google.
