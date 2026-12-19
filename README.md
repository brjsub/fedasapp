# fedasapp

Aplicación para federados de la Federación Vasca de Actividades Subacuáticas (EHUIF): licencia digital, titulaciones, formación, logbook, seguro y pasos en caso de accidente.

Los datos se leen de la plataforma de federados de Playoff (fedas.playoffinformatica.com). El federado inicia sesión
en la página oficial de Playoff dentro de la app (con su reCAPTCHA). Si marca «Recordar», la app guarda usuario y
contraseña cifrados en el almacén seguro de Android y rellena ese mismo formulario las siguientes veces.
No hay API oficial: la app usa las mismas peticiones que la web de Playoff, así que un cambio en esa web puede romperla.

## Estructura

- `www/index.html`: la app completa (HTML, CSS y JS en un solo archivo).
- `android/`: proyecto Android generado con [Capacitor](https://capacitorjs.com).
- `.github/workflows/android.yml`: genera el APK y la Release al subir una etiqueta `vX.Y.Z`.

## Versiones

Se sigue [versionado semántico](https://semver.org/lang/es/) y los cambios se anotan en [CHANGELOG.md](CHANGELOG.md).
Para publicar una versión:

1. Cambia `version` en `package.json` (el APK toma de ahí versionName y versionCode).
2. Añade su sección en `CHANGELOG.md`.
3. Haz commit, crea la etiqueta `vX.Y.Z` y súbela: GitHub publica una Release con `fedas-app-vX.Y.Z.apk`.

## Descargar el APK

Versiones publicadas: pestaña **Releases** del repositorio.
APK de pruebas sin publicar versión: pestaña **Actions** → "Android APK" → **Run workflow**; al terminar, en **Artifacts**.
Es un APK de pruebas (debug), firmado siempre con la misma clave (`android/app/fedas-debug.keystore`) para que
cada versión se instale encima de la anterior. Para instalarlo en el móvil hay que permitir la instalación de apps de origen desconocido.

## Desarrollo local

```
npm install
npx cap sync android
npx cap open android   # abre Android Studio
```
