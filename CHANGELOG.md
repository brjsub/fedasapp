# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [versionado semántico](https://semver.org/lang/es/):
`MAYOR.MENOR.PARCHE` — PARCHE para correcciones, MENOR para funciones nuevas, MAYOR para cambios incompatibles.

## [0.4.0] - 2026-12-19

### Cambiado
- La app pasa a ser la de la Federación Vasca de Actividades Subacuáticas (EHUIF): logo, nombre, colores,
  icono y pantalla de carga. El fondo son las olas del logo.
- Se instala encima de la 0.3.0 y conserva el logbook y el acceso guardado.

## [0.3.0] - 2026-12-01

### Añadido
- Opción «Recordar usuario y contraseña en este móvil»: tras un acceso correcto se guardan cifrados en el
  almacén seguro de Android y las siguientes veces la app rellena la página oficial de Playoff y pulsa ACCEDER
  (el reCAPTCHA de Playoff se ejecuta igual). Botón para olvidar los datos guardados.

### Corregido
- «La aplicación no se ha instalado debido a un conflicto con un paquete» al actualizar: los APK se firmaban con
  una clave distinta en cada compilación. Ahora todas usan la misma clave. **Hay que desinstalar una vez la versión
  anterior** (se pierde el logbook guardado en el móvil); a partir de esta, las actualizaciones se instalan encima.

### Cambiado
- Navegador integrado: `@capgo/inappbrowser` (permite rellenar el formulario de Playoff) en lugar de `@capacitor/inappbrowser`.

## [0.2.1] - 2026-12-01

### Corregido
- La compilación del APK de la 0.2.0 fallaba: el navegador integrado exige Android 8.0 o superior (minSdk 26).
  Esta es la primera versión publicada con la conexión a Playoff.

## [0.2.0] - 2026-12-01

### Añadido
- Conexión real con fedas.playoffinformatica.com: el federado inicia sesión en la página oficial de Playoff
  dentro de la app y se muestran sus datos reales (ficha, licencia, historial de licencias, titulaciones,
  cursos impartidos y enlace a los materiales de instructor).
- Número de versión visible en la app.
- Versionado: la versión de `package.json` se aplica al APK y cada etiqueta `vX.Y.Z` publica una Release con el APK.

## [0.1.0] - 2026-12-01

### Añadido
- Prototipo con datos de ejemplo: licencia digital, titulaciones, formación, logbook, seguro y pasos en caso de accidente.
- Proyecto Android con Capacitor, icono y pantalla de carga con el logo FEDAS.
