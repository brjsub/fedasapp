# fedasapp

Aplicación para federados de FEDAS: licencia digital, titulaciones, formación, logbook, seguro y pasos en caso de accidente.

Prototipo con datos de ejemplo: todavía no está conectado a la base de datos de Playoff.

## Estructura

- `www/index.html`: la app completa (HTML, CSS y JS en un solo archivo).
- `android/`: proyecto Android generado con [Capacitor](https://capacitorjs.com).
- `.github/workflows/android.yml`: genera el APK en cada push a `main`.

## Descargar el APK

En GitHub, pestaña **Actions** → última ejecución de "Android APK" → **Artifacts** → `fedas-app-debug`.
Es un APK de pruebas (debug): para instalarlo en el móvil hay que permitir la instalación de apps de origen desconocido.

## Desarrollo local

```
npm install
npx cap sync android
npx cap open android   # abre Android Studio
```
