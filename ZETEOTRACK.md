# App Android Zeteotrack

App basada en Traccar Manager, cambiada a la marca Zeteotrack. Abre https://gps.zeteotrack.com dentro de la app.

## Qué se cambió

| Qué | Antes | Ahora |
|---|---|---|
| Nombre | Traccar Manager | Zeteotrack |
| ID de la app | org.traccar.manager | com.zeteotrack.manager |
| Servidor por defecto | demo.traccar.org | https://gps.zeteotrack.com |
| Icono | Logo Traccar | Z blanca + flecha naranja sobre azul `#2A3686` |
| Pantalla de arranque | Blanca | Azul Zeteotrack con logo |
| Colores de la app | Azul genérico | Azul `#2A3686` y naranja `#E79A24` |
| Icono de notificación | Traccar | Silueta Zeteotrack, color naranja |
| Versión | 6.2.4+87 | 1.0.0+1 |

## Antes de compilar: Firebase (obligatorio)

La app usa Firebase para las notificaciones push. El archivo de Firebase de Traccar se eliminó porque pertenece a su proyecto y no sirve con el nuevo ID de la app.

`android/app/google-services.json` ya es el real: proyecto Firebase `zeteotrack`, descargado de la consola el 2026-12-19. Los pasos de abajo solo hacen falta si hay que regenerarlo.

Herramientas instaladas en esta PC (2026-12-19): Flutter en `C:\Users\joffr\dev\flutter`, Java 17 en `C:\Users\joffr\dev\jdk17`, SDK de Android en `C:\Users\joffr\dev\android-sdk`. Para la versión de Flutter instalada se subió el Android Gradle Plugin a 9.1.1 y Gradle a 9.5.0.

1. Entrar a https://console.fireba0se.google.com y crear un proyecto, por ejemplo "Zeteotrack".
2. Instalar las herramientas:
   ```
   npm install -g firebase-tools
   firebase login
   dart pub global activate flutterfire_cli
   ```
3. Dentro de esta carpeta ejecutar:
   ```
   flutterfire configure --project=<id-del-proyecto> --platforms=android --android-package-name=com.zeteotrack.manager
   ```
   Este comando crea `android/app/google-services.json` y actualiza `lib/firebase_options.dart`.

## Compilar la APK

Hace falta tener Flutter (canal stable), el SDK de Android (Android Studio) y Java 17.

```
flutter pub get
flutter build apk --release
```

La APK queda en `build/app/outputs/flutter-apk/app-release.apk`.

### Play Store (desde 2026-12-30)

- Paquete en Play Console: `com.zeteotrack.manager`.
- Llave de subida: `C:\Users\joffr\dev\keys\zeteotrack\upload-keystore.jks`, alias `zeteotrack`. La contraseña está en `key.properties` en esa misma carpeta, y `android/app/build.gradle.kts` la lee de ahí. Huella SHA-256: `4B:43:D7:69:B6:62:AD:E2:EA:C9:4F:B0:80:57:39:6C:AD:BB:40:BA:D4:99:1C:62:87:70:B4:ED:F1:30:0D:71`.
- Esa carpeta tiene que tener respaldo fuera de esta PC: sin la llave no se pueden subir actualizaciones (Google puede restablecer la llave de subida, pero tarda días).
- Compilar para Play: `flutter build appbundle --release`, que deja `build/app/outputs/bundle/release/app-release.aab`. En cada actualización sube `version:` en `pubspec.yaml` (el número después de `+` tiene que aumentar).

Si no se configura una llave de firma, la APK de release se firma con la llave de depuración. Sirve para instalarla directamente en los teléfonos, pero no para Google Play. Para publicar en Play Store hay que crear una llave de firma (ver `tool/brand.dart`, función `_createKeystore`) y apuntar `keystorePropertiesFile` en `android/app/build.gradle.kts` a ese archivo.

## Notificaciones push

**Cómo está configurado (2026-12-19):**
- **Servidor:** `NOTIFICATOR_TYPES` incluye `firebase`, y la cuenta de servicio está en `FIREBASE_SERVICE_ACCOUNT` dentro de `/opt/centinela/.env` (ver `deploy/docker-compose.yml`).
- **Web:** `src/lib/nativeApp.ts` guarda el token del teléfono en el atributo `notificationTokens` del usuario.
- **App:** envía el token FCM clásico (`getToken`, `onTokenRefresh`) y no el id de instalación (`onRegistered`). La razón: Traccar 6.14.5 no sabe enviar a ids de instalación, que tienen 22 caracteres.

Para que lleguen notificaciones de eventos (exceso de velocidad, geocercas, etc.) a esta app, el servidor Traccar debe enviar por Firebase con la cuenta de servicio del proyecto Firebase de Zeteotrack (`notificator.types` = `firebase` y `notificator.firebase.serviceAccount` en la configuración de Traccar).

## iOS (iPhone)

Cambios ya aplicados en `ios/` (2026-12-19):
- Nombre visible, identificador `com.zeteotrack.manager` y esquema de enlaces `com.zeteotrack.manager://`.
- Iconos de todos los tamaños, incluido el de 1024 px para App Store, generados desde el logo vectorial.
- Pantalla de arranque azul con el logo (`LaunchScreen.storyboard` y la imagen `LaunchLogo`).
- Mensajes de permisos en español.
- Se quitó el equipo de Apple de Traccar (`DEVELOPMENT_TEAM`).

Pendiente:
1. ~~Firebase~~ **Hecho (2026-12-19):** `ios/Runner/GoogleService-Info.plist` es el del proyecto `zeteotrack`; `lib/firebase_options.dart` y `firebase.json` también se actualizaron.
2. **Cuenta Apple Developer** (99 USD al año):
   - Poner su Team ID en `DEVELOPMENT_TEAM`.
   - Crear una llave APNs y subirla a Firebase (Configuración del proyecto → Cloud Messaging) para que lleguen las notificaciones al iPhone.
3. **Compilar en una Mac** (propia o en la nube: GitHub Actions o Codemagic). En Windows no se puede compilar para iOS.
