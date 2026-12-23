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

El APK de distribución se firma localmente con `apksigner` y la clave del fork,
guardada en un archivo PKCS#12 (`.p12`). Para que Android acepte las
actualizaciones, se firma cada versión con la misma clave. El archivo, su copia
de seguridad y la contraseña se custodian fuera del repositorio.

## Distribución

Forgejo es el remoto de trabajo y replica el código y las etiquetas a GitHub.
Cada etiqueta identifica el código usado para compilar una versión. El
lanzamiento y su APK adjunto se publican por separado en Forgejo y en GitHub.

La carpeta local `releases/` guarda copias de los APK firmados y está excluida
de Git. La primera versión publicada, `v1.25.2-receiver.1`, está disponible
en [GitHub Releases](https://github.com/Zarrapo/ntfy-receiver/releases/tag/v1.25.2-receiver.1).

## Validación en Android

Con el APK firmado de la primera versión se comprobó en un móvil la recepción
de notificaciones en segundo plano y que el ajuste permite ocultar y volver a
mostrar los controles de publicación. Queda por comprobar la persistencia tras
reiniciar la app y el ajuste del espacio inferior con navegación por gestos y
por tres botones.
