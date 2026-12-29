# Cellcom Shield Mobile

**Herramienta para técnicos que revisa, limpia y prepara celulares y Smart TV Android desde otro celular, sin PC y sin root.**

Desarrollada por [Cellcom Technology](https://www.cellcomweb.com.ar), Reconquista, Santa Fe, Argentina.

[**Descargar la última versión**](https://github.com/Sabalero23/CellcomShield-Mobile/releases/latest)

> La versión 0.9.0 es la primera publicada y todavía está en etapa de pruebas.

## Qué hace

| Herramienta | Para qué sirve |
|---|---|
| **Adware** | Encuentra las apps que muestran publicidad, detecta cuál la está mostrando en ese momento y permite desactivarlas, eliminarlas o restaurarlas. |
| **Pantalla remota** | Muestra la pantalla del equipo y permite manejarlo desde el celular del técnico. |
| **Instalar APK** | Instala apps en el equipo conectado. |
| **Smart TV** | Control remoto, apps, bloqueo de publicidad por DNS, pantalla de inicio, TV Detox, Wi-Fi, ajustes y preparación completa con un botón. |
| **Diagnóstico** | Revisa batería, memoria, temperatura, sensores, cámaras y señal, suma pruebas guiadas y arma un informe en PDF para el cliente. |
| **Optimizar** | Libera espacio, cierra apps, acelera las animaciones y desactiva apps de fábrica. |
| **Copia de seguridad** | Guarda fotos, WhatsApp, contactos, documentos y apps, y los restaura en el mismo equipo o en otro. |
| **Historial** | Guarda los equipos atendidos, los datos del cliente y los trabajos hechos. |

## Requisitos

**Celular del técnico**
- Android 8.0 o superior.
- Para conectar por cable: que sea compatible con USB OTG.

**Equipo del cliente**
- Celular, tablet, Smart TV o TV box con Android.
- Depuración USB o Depuración inalámbrica activada.

## Instalación

1. Desde el celular, abrí la [última versión](https://github.com/Sabalero23/CellcomShield-Mobile/releases/latest) y descargá el archivo `.apk`.
2. Abrilo. Si Android lo pide, permití que el navegador instale apps.
3. Tocá **Instalar**.

La app avisa cuando hay una versión nueva. También se puede buscar a mano en **Herramientas → Licencia y versión**.

## Formas de conectar

- **Cable USB OTG:** el celular del técnico va del lado del adaptador OTG.
- **Wi-Fi:** con código QR o código de 6 dígitos (Android 11 o superior), o con la dirección IP. Los dos equipos tienen que estar en la misma red.
- **Shizuku:** para usar las herramientas en el propio celular.

El equipo siempre pide autorización la primera vez. En la sección **Guías** de la app están los pasos para activar la depuración según la marca.

## Limitaciones

- No usa root, así que no puede copiar los datos internos de las apps, como sesiones, partidas o chats que no estén en la copia local de WhatsApp.
- Las llamadas y los SMS se guardan como planilla para consulta y no se restauran.
- Algunas marcas limitan ciertas funciones. En Xiaomi, Redmi y POCO hace falta activar además «Depuración USB (Ajustes de seguridad)».
- El Wi-Fi de un TV se maneja desde la app a partir de Android 11.

## Privacidad

Las fotos, los contactos, las copias, los informes y el historial de los clientes quedan en el celular del técnico. Salen de ahí solo si el técnico los guarda en otro lado o los comparte.

La app se conecta a Internet para:

- **Licencia:** envía el código del celular del técnico, su marca y modelo, la fecha de inicio de la prueba y la versión de la app.
- **Base de adware:** descarga la lista compartida. Al eliminar una app envía el nombre del paquete y el modelo del equipo. Se puede desactivar.
- **GitHub:** busca actualizaciones y descarga las apps para TV que elija el técnico.

Las copias de seguridad y los historiales exportados no llevan contraseña: conviene guardarlos en un lugar seguro y borrarlos cuando ya no hagan falta.

## Licencia de uso

Cellcom Shield Mobile es un programa comercial de Cellcom Technology. Incluye **30 días de prueba** con todas las funciones. Para seguir usándolo se necesita una licencia por celular:

1. En la app, entrá en **Herramientas → Licencia y versión**.
2. Tocá **Copiar el código**.
3. Enviáselo a Cellcom Technology desde [www.cellcomweb.com.ar](https://www.cellcomweb.com.ar).
4. Pegá la licencia que recibas y tocá **Activar**.

## Uso responsable

Usá la app solo en equipos propios o con autorización de su dueño. Antes de eliminar apps o borrar datos, hacé una copia de seguridad.

## Componentes de terceros

| Componente | Licencia |
|---|---|
| AndroidX, Jetpack Compose y Kotlin Coroutines | Apache 2.0 |
| Conscrypt | Apache 2.0 |
| ZXing | Apache 2.0 |
| Shizuku API | MIT |
| Barlow Semi Condensed | SIL OFL 1.1 |

Las funciones de TV Detox están basadas en [TV Detox](https://github.com/ansub/tv-detox) (MIT). Las apps que se instalan en el TV pertenecen a sus autores y se descargan de sus publicaciones oficiales.

Android es una marca de Google LLC. Las demás marcas pertenecen a sus dueños. Este proyecto no está asociado con ellas.

---

© 2026 Cellcom Technology · [www.cellcomweb.com.ar](https://www.cellcomweb.com.ar)
