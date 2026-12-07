# Leyendas del Mictlán — proyecto de Android

Este es el juego completo empaquetado como app de Android. El juego entero
(27 personajes, 20 escenarios, modo tutorial y controles táctiles) vive en
`app/src/main/assets/game.html` y funciona **sin internet**: no pide ningún
permiso, ni siquiera el de red.

- Paquete: `mx.mictlan.leyendas`
- Funciona desde **Android 5.0** en adelante
- Horizontal forzado, pantalla completa sin barras, el botón "atrás" pausa

---

## Cómo sacar el APK sin instalar nada (lo más fácil)

GitHub lo compila solo y gratis. No necesitas Android Studio ni una computadora
potente; de hecho puedes hacerlo casi todo desde el teléfono.

1. Entra a <https://github.com> y crea una cuenta si no tienes.
2. Crea un repositorio nuevo (botón **New**). Ponle el nombre que quieras y
   déjalo público.
3. Sube **todo el contenido de esta carpeta** (con el botón
   *uploading an existing file*). Importante: sube también la carpeta oculta
   `.github`, que es la que trae las instrucciones de compilado.
4. Ve a la pestaña **Actions**. Verás que empieza solo un trabajo llamado
   *Construir APK*. Tarda unos 3 o 4 minutos.
5. Cuando termine (palomita verde) tienes el APK en dos lados:
   - en la pestaña **Releases**, con enlace directo para abrir desde el
     teléfono; o
   - al final de la página del trabajo, en **Artifacts**.

## Si prefieres Android Studio

Abre esta carpeta con *Open an existing project* y dale a **Run** o a
*Build > Build Bundle(s) / APK(s) > Build APK(s)*. El APK sale en
`app/build/outputs/apk/debug/`.

## Desde una terminal con el SDK de Android instalado

```bash
gradle assembleDebug
# el resultado queda en app/build/outputs/apk/debug/app-debug.apk
```

---

## Instalarlo en el teléfono

El APK va firmado con la llave de depuración, que sirve perfecto para
instalarlo uno mismo (no sirve para subirlo a la Play Store).

1. Pasa el archivo `.apk` al teléfono (cable, WhatsApp a ti mismo, Drive…).
2. Ábrelo. Android va a avisar que viene de un "origen desconocido": dale
   permiso al navegador o al administrador de archivos que lo abrió.
3. Listo, queda con su icono de calavera en el cajón de apps.

## Qué hay en cada parte

| Archivo | Para qué sirve |
|---|---|
| `app/src/main/assets/game.html` | El juego completo, un solo archivo |
| `app/src/main/java/.../MainActivity.java` | Abre el juego a pantalla completa |
| `app/src/main/AndroidManifest.xml` | Nombre, icono, orientación horizontal |
| `app/src/main/res/mipmap-*/` | El icono en sus distintos tamaños |
| `.github/workflows/apk.yml` | La receta que usa GitHub para compilarlo |

Para actualizar el juego más adelante sólo hay que reemplazar
`game.html` y subir el cambio: GitHub vuelve a generar el APK.

---

La tipografía incrustada es **Press Start 2P**, de Cody "CodeMan38" Boisclair,
usada bajo la SIL Open Font License 1.1.
