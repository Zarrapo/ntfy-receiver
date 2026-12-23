# ntfy Receiver

Modificación no oficial de [ntfy Android](https://github.com/binwiederhier/ntfy-android),
basada en la etiqueta estable v1.25.2 (51730a0f06cebfad59f1b7bc0cb6d5c47082b032),
bajo Apache-2.0.

## Comportamiento

En Ajustes → Apariencia, la opción **Ocultar controles de publicación** está activada
por defecto. Oculta el botón flotante y la barra de mensajes de la vista de cada
canal. Al desactivarla, vuelve a aplicarse la preferencia original de la barra de
mensajes. La restricción es visual, no una política de seguridad: el servidor debe
asignar permisos de solo lectura si se quiere impedir realmente la publicación.

La variante F-Droid no utiliza Firebase. Se mantiene la recepción, suscripciones,
historial y resto de funcionalidades. La aplicación tiene identidad independiente
(`io.heckel.ntfy.receiver`; en compilaciones debug, `io.heckel.ntfy.receiver.debug`),
por lo que no reemplaza a ntfy oficial ni comparte automáticamente sus datos.

## Compilación y firma

La variante de distribución es F-Droid. Para compilarla en el ordenador de
desarrollo se necesita JDK 17, Android SDK 36 y acceso a los repositorios de
dependencias configurados en Gradle.

```bash
./gradlew :app:assembleFdroidRelease
```

El APK se genera sin firmar en `app/build/outputs/apk/fdroid/release/`.
El [flujo de GitHub Actions](.github/workflows/receiver-build.yml) ejecuta la
misma tarea al recibir cambios en `receive-only` o al iniciarlo manualmente.
El APK se puede descargar desde la ejecución con el nombre de artefacto
`ntfy-receiver-release-unsigned`.

El APK debe firmarse antes de instalarlo. Las actualizaciones de una versión
de distribución deben conservar la misma clave de firma. La clave definitiva
está pendiente y debe guardarse fuera del repositorio.

## Validación funcional pendiente en un dispositivo real

- Abrir un canal con el ajuste por defecto: no debe aparecer el lápiz ni la barra.
- Desactivar la opción: deben recuperarse ambos modos originales, según el ajuste de barra.
- Volver a activarla, regresar al canal y reiniciar la app: la elección debe persistir.
- Recibir una notificación en segundo plano desde un servidor ntfy y abrirla.
- Comprobar navegación gestual y de tres botones, sin contenido tapado ni huecos excesivos.
