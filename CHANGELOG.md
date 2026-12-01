# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [versionado semántico](https://semver.org/lang/es/):
`MAYOR.MENOR.PARCHE` — PARCHE para correcciones, MENOR para funciones nuevas, MAYOR para cambios incompatibles.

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
