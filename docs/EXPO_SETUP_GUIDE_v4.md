# Guía: Crear un Proyecto Expo desde Cero (Bare Workflow)

## Paso 1: Crear el Proyecto Base

```bash
npx create-expo-app@latest nombre-de-app --template blank-typescript
cd nombre-de-app
```

---

## Paso 2: Instalar Expo Dev Client

```bash
npx expo install expo-dev-client
```

**Nota:** `expo-dev-client` es esencial para el desarrollo nativo (Android/iOS). Es el equivalente a Expo Go pero compilado para tu proyecto específico.

---

## Paso 3: Instalar Dependencias Principales

```bash
npx expo install @supabase/supabase-js @react-native-async-storage/async-storage react-native-url-polyfill expo-router react-native-safe-area-context react-native-screens expo-linking expo-constants expo-status-bar expo-font expo-image

npx expo install react-native-gesture-handler expo-splash-screen (CONSULTAR)

# Cámara
npx expo install expo-camera expo-media-library

# Geolocalización
npx expo install expo-location

# Sensores y vibracion
npx expo install expo-sensors expo-haptics

# QR Scanner
npx expo install expo-camera

# Animaciones
npx expo install react-native-reanimated

# Notificaciones
npx expo install expo-notifications

# Almacenamiento local
npx expo install expo-file-system

# Gestos
npx expo install react-native-gesture-handler
```

---

## Paso 4: Configurar NativeWind + Tailwind CSS

### 4.1 Instalar paquetes

```bash
npm install nativewind@^4.2.3
npm install --save-dev --save-exact tailwindcss@^3.4.19
```

### 4.2 Inicializar Tailwind

```bash
npx tailwindcss init
```

### 4.3 Configurar `tailwind.config.js` (CONSULTAR - listo: incluir presents)

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./App.tsx",
    "./index.js",
    "./app/**/*.{js,jsx,ts,tsx}",
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### 4.4 Crear `global.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Al usar Expo Router, es un estándar de la industria tener la carpeta app/ (para las rutas) y la carpeta src/ (para los componentes reutilizables y la lógica) separadas.

### 4.5 Configurar `babel.config.js`

```javascript
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [
      ["babel-preset-expo", { jsxImportSource: "nativewind" }],
      "nativewind/babel",
    ],
    plugins: ['react-native-reanimated/plugin'], // <-- si se instala react-native-reanimated
  };
};
```

### 4.6 Crear `nativewind-env.d.ts` (CONSULTAR)

```typescript
/// <reference types="nativewind/types" />
```

### 4.7 Configurar `App.tsx` o `index.js`

```typescript
import { SafeAreaProvider } from 'react-native-safe-area-context';
import './global.css';

export default function App() {
  return (
    <SafeAreaProvider>
      {/* Tu contenido */}
    </SafeAreaProvider>
  );
}
```

---

## Paso 5: Instalar Dependencias Específicas (Antes de `prebuild`)

### 5.2 Notificaciones push con Firebase

1. Crear el proyecto en Firebase (ya lo tenemos creado)
2. Descargar google-services.json y colocarlo en android/app (supongo que el que ya tenemos nos servira)
3. TODO: google-services.json iria en la raiz de nuestro proyecto ya que no tendriamos la carpeta /android, correccion no iria en la raiz sino en un comando:

4. En `app.json`

```json
{
  "expo": {
    "plugins": [
      ["expo-notifications", { "icon": "./assets/notification-icon.png" }]
    ]
  }
}
```

Nota: No necesitas tener la carpeta android/ localmente. EAS maneja todo en la nube.

5. Configurar EAS secret:

```bash
eas secret:create --name FCM_CREDENTIALS --value "$(cat google-services.json)"
```

---

## Paso 6: Configurar EAS CLI (Expo Application Services)

### 6.1 Instalar EAS CLI globalmente

```bash
npm install -g eas-cli
```

### 6.2 Autenticarse

```bash
eas login
```

Inicia sesión con tu cuenta Expo.

### 6.3 Configurar proyecto para EAS

```bash
eas build:configure
```

Esto crea el archivo `eas.json` con perfiles de construcción (development, preview, production).

### 6.4 Variables de entorno (sin librerías externas)

Crea un archivo `.env` en la raíz con:

EXPO_PUBLIC_SUPABASE_URL=...
EXPO_PUBLIC_SUPABASE_ANON_KEY=...

En tu código, accede a ellas con `process.env.EXPO_PUBLIC_SUPABASE_URL`. 

---

## Paso 7: (OPCIONAL) Generar Carpetas Nativas (Prebuild) (TODO: no hace falta ejecutarlo)
TODO: no hace falta ejecutar este comando...

```bash
npx expo prebuild
```
Esto genera:
- `/android/` - Código Android nativo
- `/ios/` - Código iOS nativo


### 7.1 Configurar `tsconfig.`json` con paths absolutos

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "paths": {
      "@/*": [
        "./src/*"
      ]
    }
  },
  "include": [
    "**/*.ts",
    "**/*.tsx",
    ".expo/types/**/*.ts",
    "expo-env.d.ts"
  ]
}

```

---

## Paso 8: Compilar APK para Desarrollo

Nota: Si usas EAS Build (paso 8), este paso no es necesario, ya que EAS lo hace automáticamente en la nube.

```bash
eas build --platform android --profile development
```

Este comando:
1. Compila tu proyecto en los servidores de Expo
2. Genera un APK de desarrollo
3. Retorna un enlace para descargar el APK

Luego de esto ejecutar:

```bash
npx expo start --dev-client --clear
```

Luego se ejecutara solo npm run dev, si se crea el script en el package.json

Abrir la app instalada en el celular y escanear el QR que aparece en la terminal

## Paso 8 bis: Generar APK de producción (con firma) (CONSULTAR)

```bash
eas build --platform android --profile production
```

Y en `eas.json` agregar:

```json
{
  "build": {
    "production": {
      "android": {
        "buildType": "apk",
        "gradleCommand": ":app:assembleRelease"
      }
    }
  }
}
```

---

# 🔧 Configuración Recomendada

## metro.config.js (Windows) (CONSULTAR)

Para evitar errores de rutas en Windows, configura correctamente:

```javascript
const { getDefaultConfig } = require("expo/metro-config");
const { withNativeWind } = require("nativewind/metro"); // TODO: se corrigio esta parte que estaba distinto

const config = getDefaultConfig(__dirname);
const metroConfig = withNativeWind(config, { input: "./global.css" });
module.exports = metroConfig;
```

TODO: Si usas Windows y te falla el comando eas build o prebuild, reemplaza tu metro.config.js

## Estructura de Proyecto Recomendada

```
mi-app/
├── app/                    # Expo Router (si usas navegación)
│   ├── _layout.tsx
│   ├── index.tsx
│   └── auth/
│       └── login.tsx
├── src/
│   ├── components/         # Componentes reutilizables
│   │   ├── Button.tsx
│   │   └── Card.tsx
│   ├── hooks/             # Custom hooks
│   │   └── useAuth.ts
│   ├── services/          # API calls, Supabase, etc
│   │   └── supabase.ts
│   ├── types/             # TypeScript types
│   │   └── database.ts
│   └── constants/         # Colores, tamaños, etc
│       └── colors.ts
├── assets/                # Imágenes, fuentes
├── global.css
├── App.tsx
├── app.json
├── eas.json
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

# 📱 Consideraciones para Android

## 1. **Versiones de SDK**

En `eas.json`, especifica versiones de SDK:

```json
{
  "build": {
    "development": {
      "distribution": "internal",
      "android": {
        "buildType": "apk",
        "gradleCommand": ":app:assembleRelease"
      }
    }
  }
}
```

## 3. **Gestión de Permisos en Runtime**

Usa `expo-permissions` o la API nativa:

```typescript
import * as Permissions from 'expo-permissions';
import * as Camera from 'expo-camera';

const requestCameraPermission = async () => {
  const { status } = await Camera.requestCameraPermissionsAsync();
  return status === 'granted';
};
```

## 4. **Orientación de Pantalla**

En `app.json`:

```json
{
  "expo": {
    "orientation": "portrait",
    "plugins": [
      ["expo-screen-orientation", {
        "initialOrientation": "PORTRAIT"
      }],

      ["expo-camera", { "cameraPermission": "Permitir uso de cámara" }],
      ["expo-location", { "locationAlwaysAndWhenInUsePermission": "Usar tu ubicación" }]
    
    ]
  }
}
```

## 5. **Estilos Específicos para Android**

React Native es cross-platform, pero Android tiene peculiaridades:

```typescript
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    paddingHorizontal: Platform.OS === 'android' ? 16 : 20,
  }
});
```

## 6. **SafeAreaView**

Siempre envuelve en `SafeAreaProvider`:

```typescript
import { SafeAreaProvider } from 'react-native-safe-area-context';

export default function App() {
  return (
    <SafeAreaProvider>
      <RootNavigator />
    </SafeAreaProvider>
  );
}
```

## 7. Configuración mínima de Android en `app.json` (CONSULTAR)

```json
{
  "expo": {
    "android": {
      "package": "com.tudominio.tuapp",
      "versionCode": 1,
      "permissions": ["CAMERA", "ACCESS_FINE_LOCATION", "RECORD_AUDIO"],
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#FFFFFF"
      },
      "minSdkVersion": 24,
      "targetSdkVersion": 34
    }
  }
}
```

Faltaria agregar el "splash" en este archivo (app.json) (CONSULTAR) **Ver EJEMPLOS.md

```tsx
import { useFonts } from 'expo-font';
import * as SplashScreen from 'expo-splash-screen';

SplashScreen.preventAutoHideAsync();
// al cargar fuentes llamar SplashScreen.hideAsync()
```

---

# 🎨 Tips para Componentes en Android

## 1. **Usa Componentes de Expo Primero** (CONSULTAR)

```typescript
// ✅ Recomendado
import { Image } from 'expo-image';

// ❌ Evita si tienes alternativa de Expo
import { Image } from 'react-native';
```

## 2. **Manejo de Teclado**

```typescript
import { KeyboardAwareFlatList } from 'react-native-keyboard-aware-scroll-view';

// O manualmente:
import { Keyboard, View } from 'react-native';

const handleFocus = () => {
  Keyboard.dismiss();
};
```

## 3. **Performance en Listas**

```typescript
import { FlashList } from '@shopify/flash-list';

<FlashList
  data={items}
  renderItem={({ item }) => <Item item={item} />}
  keyExtractor={(item) => item.id}
  estimatedItemSize={100}
/>
```

## 4. **Manejo de Notches y Gestos**

```typescript
import { useSafeAreaInsets } from 'react-native-safe-area-context';

export function Header() {
  const insets = useSafeAreaInsets();
  return <View style={{ paddingTop: insets.top }} />;
}
```

---

# 🚨 Troubleshooting Común

## Error: "Only URLs with a scheme in: file, data, and node are supported"

**Causa:** Rutas de Windows en metro.config.js

**Solución:** Usa `pathToFileURL(__dirname).href` en lugar de `__dirname`

## Error: "Module not found" después de prebuild

**Causa:** Librerías olvidadas antes de `prebuild`

**Solución:** 
1. Instala la librería: `npx expo install libreria`
2. Ejecuta `npx expo prebuild --clean`
3. Compila nuevamente

## APK no se instala en dispositivo

**Solución:**
```bash
# Desinstala versiones anteriores
adb uninstall com.usuario.proyecto

# Reinstala
eas build --platform android --profile development
```

## La app se congela al iniciar

**Causa:** Librerías nativas sin configuración

**Solución:**
1. Revisa logs: `npx expo run:android`
2. Instala librerías faltantes
3. Limpia caché: `npm run clean` (si tienes script)

---

# 📚 Herramientas Recomendadas

| Herramienta | Uso | Link |
|---|---|---|
| **Expo Router** | Navegación basada en archivos | [expo-router](https://docs.expo.dev/routing/introduction/) |
| **Supabase** | Backend y autenticación | [supabase.com](https://supabase.com) |
| **NativeWind** | Tailwind para React Native | [nativewind.dev](https://nativewind.dev) |
| **React Native Reanimated** | Animaciones performantes | [docs](https://docs.swmansion.com/react-native-reanimated/) |
| **Zustand** | State management ligero | [zustand](https://github.com/pmndrs/zustand) |
| **React Query** | Gestión de datos asíncronos | [tanstack.com](https://tanstack.com/query) |

---

# ✅ Checklist Final

- [ ] Proyecto creado con `create-expo-app`
- [ ] `expo-dev-client` instalado
- [ ] Dependencias principales instaladas
- [ ] NativeWind + Tailwind configurados
- [ ] `babel.config.js` actualizado con `nativewind/babel`
- [ ] `global.css` creado
- [ ] `nativewind-env.d.ts` creado
- [ ] EAS CLI instalado y configurado (`eas login`, `eas build:configure`)
- [ ] Todas las librerías nativas instaladas (cámara, ubicación, etc)
- [ ] `npx expo prebuild` ejecutado
- [ ] `eas build --platform android --profile development` ejecutado exitosamente
- [ ] APK descargado e instalado en dispositivo
- [ ] App funciona correctamente en Android

---

**Última actualización:** Mayo 2026  
**Versiones recomendadas:**
- Expo SDK: 54
- React Native: ^0.76.0
- NativeWind: ^4.0.0
- Tailwind CSS: ^3.3.2


---

SE MANDO ESTA GUIA A DEEPSEEK Y RESPONDIO LO SIGUIENTE:

Necesito identificar posibles omisiones o mejoras que puedan prevenir errores comunes en desarrollo Android. Consideraré:

Configuración básica de Android: aspectos no cubiertos como minSdkVersion, targetSdkVersion, compatibilidad con diferentes versiones de Android.

Dependencias faltantes: por ejemplo, react-native-safe-area-context ya está incluida, pero quizás falta react-native-gesture-handler (aunque Expo Router podría necesitarlo). El archivo incluye expo-router, pero no menciona react-native-gesture-handler como dependencia necesaria (Expo Router lo requiere explícitamente).

Configuración de assets y fuentes: cómo cargar fuentes personalizadas con expo-font, manejo de splash screen, iconos.

Manejo de variables de entorno: para Supabase u otros servicios.

Configuración de TypeScript: la guía asume TypeScript pero no especifica tsconfig.json adecuado para Expo.

Configuración de ESLint/Prettier para evitar errores de sintaxis.

Scripts útiles en package.json: como clean, android, ios, start, etc.

Consideraciones de rendimiento: uso de Hermes, enable hermes en Android.

Pruebas: integración de Jest y React Native Testing Library.

Configuración de linting y pre-commit hooks.

Manejo de diferentes densidades de pantalla y tamaños (responsive design con Tailwind).

Configuración de debug y release builds.

Proguard/R8 configuraciones para evitar errores en producción.

Cómo manejar actualizaciones de código (Expo Updates) si se necesita.

Configuración de deep linking (si usa Expo Router) ya que requiere configuración adicional en AndroidManifest.xml.

Solución para error común de "Unable to resolve module" con npm vs yarn.

Configuración de Metro para resolver extensiones correctamente.

Instalación de react-native-screens y react-native-safe-area-context ya se mencionan, pero a veces requieren pasos adicionales (como MainActivity.kt modificaciones para nativewind? No, nativewind funciona con Babel).

También revisar si el orden de pasos es correcto: instalar dependencias nativas antes de prebuild es correcto. Pero falta mencionar que después de prebuild, si se instalan nuevas librerías nativas, hay que ejecutar npx expo prebuild --clean o npx expo run:android para sincronizar.

Además, la guía incluye metro.config.js con withNativeWind, pero esa configuración puede variar según la versión. También menciona pathToFileURL para Windows, eso está bien.

Falta: configurar app.json con un bundle identifier correcto (android.package) y nombre de app.

Falta: mencionar cómo generar la firma de la app (keystore) para release builds.

Falta: advertencia sobre expo-dev-client: requiere que el dispositivo tenga la app compilada específicamente, no se puede usar Expo Go. Esto está claro pero podría enfatizarse.

Falta: para usar Supabase con React Native, se necesita polyfill de URL (react-native-url-polyfill ya está instalado, bien). Pero también se necesita async-storage para la sesión, ya está.

Falta: uso de expo-secure-store para almacenar tokens sensibles (en lugar de async-storage). Supabase puede usar secure-store.

Falta: configuración de notificaciones push en Android (necesita Firebase Cloud Messaging, crear proyecto en Firebase, configurar google-services.json). La guía menciona expo-notifications pero no los pasos de Firebase.

Falta: manejo de errores comunes al correr npx expo run:android (JDK, Android SDK, variables de entorno ANDROID_HOME, etc.)

Falta: para cámara con QR scanner, menciona react-native-qrcode-scanner y react-native-camera, pero esa librería está deprecada. Recomendar usar expo-camera directamente para escanear QR (expo-camera tiene funcionalidad de escaneo). Es mejor evitar react-native-camera. (YA SE CORRIGIO)

Conclusión: la guía es buena pero le faltan varios puntos críticos para evitar errores en Android. Voy a elaborar un análisis estructurado y luego sugerir agregar secciones.

---

ASI QUE SE AGREGARON NUEVOS PASOS O APARTADOS CON EL IDENTIFICADOR (CONSULTAR), Para Facu

---

📋 Checklist actualizado (agregar estos ítems)
Instaladas react-native-gesture-handler, expo-splash-screen, react-native-reanimated.

Configurado tsconfig.json con paths absolutos.

Configurado app.json con android.package, minSdkVersion=24, targetSdkVersion=34.

Variables de entorno configuradas con dotenv y app.config.js.

Firebase configurado si se usan notificaciones push.

En lugar de react-native-camera, usado expo-camera para QR.

Almacenamiento de tokens con expo-secure-store (no AsyncStorage).

Generado APK de producción con eas build --profile production.

Verificadas variables JAVA_HOME y ANDROID_HOME.

Scripts de limpieza y rebuild agregados en package.json.

Icono adaptativo y splash screen personalizados.


# Scripts recomendados en `package.json`

```json
"scripts": {
  "start": "expo start --dev-client",
  "dev": "expo start --dev-client --clear",
  "build:dev": "eas build --platform android --profile development",
  "build:prod": "eas build --platform android --profile production",
  "android": "expo run:android",
  "clean": "npx expo prebuild --clean"
}
```

🧠 Conclusión
La guía original es un excelente punto de partida, pero implementarla tal cual generará errores en fases avanzadas (navegación, producción, notificaciones, permisos, seguridad). Aplicando las adiciones sugeridas, el equipo tendrá muchísima menos fricción y podrá enfocarse en la lógica de negocio sin perder tiempo en problemas de configuración nativa. Recomiendo integrar estas secciones antes de entregar la guía a desarrolladores.

https://github.com/nativewind/nativewind/issues/1716

https://www.nativewind.dev/v5/guides/migrate-from-v4