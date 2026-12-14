# Publicar la extensión en la Chrome Web Store

Guía para subir **Manga Tracker** como extensión **no listada** (_unlisted_), que es como se la
vas a pasar a tus amigos: no aparece en búsquedas ni en el catálogo, pero cualquiera con el
enlace la instala con un clic desde Chrome, Brave, Edge, Opera o Vivaldi.

Lo que hay acá: el porqué de cada paso, los textos exactos para copiar y pegar, y qué me tenés
que devolver cuando termines.

---

## 0. Lo que cuesta y lo que cubre

|             |                                                                                |
| ----------- | ------------------------------------------------------------------------------ |
| Costo       | **5 USD, una sola vez**                                                        |
| Alcance     | La **cuenta**, no la extensión: podés publicar hasta **20 items** con ese pago |
| Ya lo tenés | Sí — tu cuenta de desarrollador está creada                                    |
| Revisión    | Una extensión _unlisted_ pasa **la misma revisión** que una pública            |

Fuente: [Register your developer account](https://developer.chrome.com/docs/webstore/register)
y [Prepare to publish: set up distribution](https://developer.chrome.com/docs/webstore/cws-dashboard-distribution).

---

## 1. Generar el paquete

```bash
cd ~/Documents/Git/manga-tracker-extension
bun run zip:store
```

Queda en `.output/manga-tracker-extension-<versión>-chrome.zip` (~150 KB).

> En PowerShell el prefijo `STORE_BUILD=1` no funciona; ahí es
> `$env:STORE_BUILD=1; bunx wxt zip`. El script asume shell tipo Unix a propósito: publicar
> es algo que hacés una vez y desde el Mac.

**Por qué un script aparte y no el `zip` de siempre:** la tienda **rechaza** una primera subida
cuyo manifest declare `key` — el error es literalmente _"key field not allowed in manifest"_. Ese
`key` es lo que le da a la extensión cargada a mano su id fijo
(`cfjiinlnepkmlaafdclmlpjbmpofplop`), así que no se puede borrar del repo: `zip:store` lo saca
sólo del paquete de tienda, y el build local lo conserva.

Consecuencia directa: **la tienda te asigna un id distinto**. Ya lo hizo:
`acopmmaenbjdpcjcaiadcpdniomkikbd`, publicada el 10 de agosto de 2026. Por eso el backend
acepta una lista de ids (`EXTENSION_IDS`) en vez de uno solo, y por eso los dos —el local y el
publicado— siguen conviviendo sin que haya que elegir.

**Los dos ids se quedan así, a propósito.** Se puede converger —pegando la public key de la
tienda en `UNPACKED_KEY` de `wxt.config.ts`, que es lo que este documento daba antes por
pendiente— pero no arregla nada: el backend ya acepta las dos
(`DEFAULT_EXTENSION_IDS` en `src/lib/cors.ts`), así que ninguna de las dos versiones queda
muda. Y cuesta algo real: con ids distintos podés tener instalada la publicada **y** una copia
local a la vez, que es exactamente lo que hace falta para probar un cambio sin desinstalar la
que usás todos los días. Un id compartido pondría a las dos a disputarse el mismo lugar.

Si algún día hiciera falta, la public key de la tienda no hay que ir a buscarla a la consola:
viaja dentro de la extensión instalada, en el manifest que el navegador deja en disco
(`…/Extensions/<id>/<versión>/manifest.json`). El id es su hash, así que se comprueba sola:

```bash
echo -n "<key>" | base64 -d | shasum -a 256 | cut -c1-32 | tr '0-9a-f' 'a-p'
```

**Y una restricción que condiciona todo lo demás:** una versión en revisión **no se puede
reemplazar**. Hay que esperar a que la tienda termine, y volver a subir mientras tanto
reinicia el reloj y puede marcar la cuenta. De ahí que los cambios se junten en un lote en vez
de subirse de a uno.

Podés comprobar el paquete antes de subirlo:

```bash
unzip -p .output/manga-tracker-extension-*-chrome.zip manifest.json | grep -c '"key"'
# tiene que imprimir 0
```

---

## 2. Subirlo

1. Entrá al [Developer Dashboard](https://chrome.google.com/webstore/devconsole).
2. **Add new item** → arrastrá el `.zip`.
3. Cuando termine de procesarlo, te deja en la ficha (_Store listing_).

---

## 3. La ficha — textos para copiar

### Nombre

```
Manga Tracker
```

### Resumen (_summary_, máximo 132 caracteres — este usa 115)

```
Registra qué manga y qué capítulo estás leyendo y lo guarda en tu propia computadora. Sin cuentas y sin servidores.
```

### Descripción detallada

Arranca diciendo qué hace, que es lo que pide Google, y dedica un bloque entero a que
**necesita la aplicación de escritorio**: sin eso, quien la instale ve "Sin conexión" y
concluye que está rota.

```
Manga Tracker lleva la cuenta de qué manga y qué capítulo estás leyendo, y lo guarda en tu
propia computadora. Sin cuenta, sin registro y sin servidores.

CÓMO FUNCIONA

• Vos elegís qué sitios se trackean. La extensión pide permiso para un sitio sólo cuando
  apretás "Trackear este sitio"; un sitio que no habilitaste nunca es leído.
• En los sitios habilitados detecta sola el manga y el capítulo mientras leés, y lo registra
  solo.
• Reconoce sin configurar nada los sitios hechos con los temas más usados (Madara,
  MangaThemesia). Si un sitio tiene un diseño que confunde a la detección, lo calibrás con
  dos clics: marcás dónde está el título y dónde el número de capítulo.
• El ícono te dice de un vistazo si el capítulo quedó guardado. Si la detección se equivoca,
  lo corregís o lo guardás a mano desde la ventanita.
• "Seguir leyendo": tus últimas series a un clic, con su portada.
• Si querés, cuenta un capítulo recién cuando lo leíste (tiempo en la página y cuánto
  bajaste), y no apenas lo abrís. Se activa desde la aplicación.
• Podés pausar el tracking cuando quieras, y las ventanas privadas no se registran.
• Tu historial queda en la aplicación Manga Tracker de tu computadora, en una base de datos
  local, con la biblioteca completa y los capítulos leídos de cada serie.

IMPORTANTE: NECESITA LA APLICACIÓN DE ESCRITORIO

Esta extensión es la mitad que vive en el navegador. La otra mitad es una aplicación que
corre en tu propia computadora y es la que guarda tu biblioteca. Sin ella instalada, la
extensión indica "Sin conexión" y las lecturas esperan en el navegador hasta que esté.

Se instala desde: https://github.com/gastonlarap-a11y/manga-tracker-desktop/releases/latest

PRIVACIDAD

Tus lecturas sólo se envían a http://localhost, es decir a tu propia máquina. Lo único
que la extensión descarga de internet es la página de la serie y la imagen de portada,
desde los sitios que vos habilitaste, para mostrar la portada. No hay cuentas, ni
telemetría, ni analítica, ni servicios de terceros. No se recolecta ni se comparte
ningún dato.

CÓDIGO ABIERTO

Todo lo anterior se puede verificar leyendo el código:
• Extensión: https://github.com/gastonlarap-a11y/manga-tracker-extension
• Aplicación: https://github.com/gastonlarap-a11y/manga-tracker-desktop
• Servidor local que instala: https://github.com/gastonlarap-a11y/manga-tracker-api
```

### Categoría

`Productivity` (o `Fun`, pero Productivity es lo que menos fricción genera en revisión).

### Idioma

Español (Latinoamérica).

### Campos adicionales

Los tres son opcionales; dos valen la pena.

| Campo                      | Qué poner                                                                                                                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL oficial                | **Ninguna.** Exige verificar la propiedad del dominio en Google Search Console, y `github.com` no es tuyo. Sólo agrega una insignia de editor verificado — no justifica registrar un dominio. |
| URL de la página principal | `https://github.com/gastonlarap-a11y/manga-tracker-extension`                                                                                                                                 |
| URL de asistencia          | `https://github.com/gastonlarap-a11y/manga-tracker-extension/issues`                                                                                                                          |

Las dos últimas no son trámite: la ficha afirma que la extensión no manda datos y que es
código abierto, y el enlace al repositorio es la prueba — para el revisor tanto como para
quien la instala. Y la URL de asistencia manda los problemas a Issues, donde se pueden
responder, en vez de a una reseña de una estrella que no se puede contestar.

---

## 4. Imágenes

| Recurso             | Medida                                                           | ¿Obligatorio?                            |
| ------------------- | ---------------------------------------------------------------- | ---------------------------------------- |
| Ícono de tienda     | 128×128 PNG                                                      | Sí — subí `public/icon/128.png` tal cual |
| Captura de pantalla | **1280×800** (o 640×400) PNG, sin bordes redondeados ni márgenes | **Sí, al menos una**                     |
| Small promo tile    | 440×280                                                          | No, y para _unlisted_ no sirve de nada   |
| Marquee             | 1400×560                                                         | No                                       |

### El ícono

El dibujo vive en `docs/icon.svg` — un libro abierto con un marcador. De ahí salen los cinco
PNG, y por eso el fuente está versionado: un PNG suelto no se puede volver a editar.

Los tamaños **no** son el mismo recorte, y la diferencia importa:

- **16, 32, 48, 96** — barra del navegador. El dibujo llena el lienzo, porque a 16 px cada
  píxel de margen es un 6% del ícono.
- **128** — ficha de la tienda y diálogo de instalación. Acá Google pide el dibujo de **96 px
  centrado con 16 px de margen transparente** por lado, sin borde ni sombra propia: la
  interfaz agrega las suyas y un ícono que ya trae borde queda con dos.

Regenerarlos (Chrome headless rasteriza el SVG; no hace falta instalar nada más):

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
cd docs
for s in 16 32 48 96; do
  sed "s/width=\"128\" height=\"128\" viewBox=\"0 0 128 128\"/width=\"$s\" height=\"$s\" viewBox=\"16 16 96 96\"/" icon.svg > /tmp/icon-$s.svg
  "$CHROME" --headless --disable-gpu --hide-scrollbars --default-background-color=00000000 \
    --force-device-scale-factor=1 --screenshot="../public/icon/$s.png" --window-size=$s,$s /tmp/icon-$s.svg
done
"$CHROME" --headless --disable-gpu --hide-scrollbars --default-background-color=00000000 \
  --force-device-scale-factor=1 --screenshot="../public/icon/128.png" --window-size=128,128 icon.svg
```

---

## 4b. Las capturas de pantalla

**Qué mostrar.** Con una alcanza; tres cuentan la historia completa:

1. El popup abierto sobre un capítulo, con "Conectado" y el capítulo detectado — la función.
2. El popup en un sitio recién habilitado, con el botón de activar el seguimiento — le muestra
   al revisor que el acceso es **opt-in sitio por sitio**. Eso ayuda en la revisión.
3. El dashboard con la biblioteca — qué se obtiene a cambio.

Las de 0.2.0 son cinco: capítulo guardado, el aviso antes de habilitar un sitio, la
calibración, la biblioteca y el historial de una serie. Se generaron sobre el popup, el overlay
y el dashboard reales con **datos inventados** — series ficticias, sitios `.example` (dominio
reservado) y portadas generadas: ni una lectura real ni el nombre de un sitio existente, que en
una ficha pública podría leerse como afiliación.

**Cómo sacarla.** El popup se cierra al perder el foco, así que captura con retraso: corrés el
comando, tenés 8 segundos para abrir el popup, dispara solo.

```bash
screencapture -T 8 -x ~/Desktop/cap1.png
```

**Cómo convertirla, que es donde rebota.** Una captura de macOS trae **canal alfa**
(`sips -g hasAlpha` responde `yes`) y la tienda pide 24 bits **sin** alfa. Pasar a JPEG lo
resuelve de raíz, porque el formato no tiene canal alfa:

```bash
sips -s format jpeg -s formatOptions 92 -Z 1280 ~/Desktop/cap1.png --out ~/Desktop/store1.jpg
sips -c 800 1280 ~/Desktop/store1.jpg
```

La primera línea escala a 1280 de ancho; la segunda recorta al centro para dejar 800 de alto.
**En ese orden y no `-z 800 1280`**, que fuerza las dos medidas a la vez y deforma la imagen
cuando la pantalla no es exactamente 16:10.

Verificar antes de subir:

```bash
sips -g pixelWidth -g pixelHeight -g hasAlpha ~/Desktop/store1.jpg
# pixelWidth: 1280 · pixelHeight: 800 · hasAlpha: no
```

---

## 5. Privacidad — la parte que más rechazos genera

### URL de la política

```
https://github.com/gastonlarap-a11y/manga-tracker-extension/blob/main/PRIVACY.md
```

Ese archivo ya está en el repo. Tiene que ser **público** para que Google lo pueda leer.

### Propósito único (_single purpose_)

```
Manga Tracker records which manga chapter the user is reading on sites the user has
explicitly enabled, and stores it in a companion application running on the user's own
computer.
```

### Justificación de cada permiso

Copiá cada una en su campo. Están en inglés a propósito: las lee un revisor de Google.

**`storage`** (texto ampliado en 0.2.0; el permiso es el mismo)

```
Stores, locally in the browser: the port the companion application on the user's own
computer listens on, a cache of the per-site parsing rules and detection settings that
application serves, the user's own choices in the popup (tracking paused, whether private
windows are recorded, notices dismissed), and readings made while that application was not
answering, kept only until they are delivered to it over localhost. Nothing stored is sent
anywhere else.
```

**`alarms`** (desde 0.1.3)

```
Retries delivering readings that could not reach the companion application on the
user's own computer, for example while it restarts after an update. The alarm exists
only while such readings are waiting, fires once a minute, and is cleared as soon as
they are delivered.
```

**`activeTab`**

```
Reads the title and chapter markers of the tab the user is currently reading, in order to
identify the manga and chapter. Only used on sites the user has explicitly enabled.
```

**`scripting`**

```
Injects the detection content script into the sites the user has enabled tracking for, and
the two-click calibration overlay when the user chooses to calibrate a site manually.
```

**`host_permissions` — `http://localhost:5150/*` a `http://localhost:5159/*`** (desde 0.1.4;
antes era `http://localhost/*`)

```
Readings are sent only to the companion application running on the same machine, over the
loopback interface. Its installer picks whichever of ports 5150-5159 is free, so the
extension requests exactly those ten ports on localhost and no other. This grants no access
to any remote server.
```

**Permisos opcionales — `https://*/*` y `http://*/*`**

```
Requested at runtime, one site at a time, only when the user turns on tracking for that
site. They are declared as optional_host_permissions precisely so that no broad access is
granted at install time: a site the user never enabled is never accessed. On an enabled
site they let the extension read the tracked page and download the series' cover image
from that site.
```

### Declaración de uso de datos

Marcá **que NO se recolecta** ninguna de las categorías (información personal identificable,
salud, financiera, autenticación, comunicaciones personales, ubicación, historial web,
actividad del usuario, contenido del sitio web).

> Ojo con "contenido del sitio web": la extensión **lee** el título y el capítulo de la página,
> pero _recolectar_ en el vocabulario de la tienda significa **transmitir fuera del dispositivo
> del usuario**, y acá nada sale de la máquina. Si preferís pecar de prudente, marcá "Website
> content" y explicá en la descripción que sólo va a localhost — el resultado suele ser una
> revisión más lenta pero igual de aprobable.

Y las tres casillas del final:

- ✅ No vendo ni transfiero los datos a terceros, salvo en los casos aprobados.
- ✅ No uso ni transfiero los datos para fines ajenos a la funcionalidad principal.
- ✅ No uso ni transfiero los datos para determinar solvencia ni para préstamos.

---

## 6. Distribución

En **Distribution**:

- **Visibility** → **Unlisted**.
- **Distribution** → _All regions_ (no cambia nada para un enlace directo, y evita preguntas).

Después: **Submit for review**.

---

## 7. Publicar una actualización

La primera versión se aprobó el 2026-08-10 con la id `acopmmaenbjdpcjcaiadcpdniomkikbd`, que
ya está en `EXTENSION_IDS` (backend) y en `StoreURL` (app de escritorio). La 0.2.0 se envió a
revisión el 2026-10-01 (paquete de `main` en `50dc00f`, con la descripción y las capturas de
este documento). Cada versión nueva:

1. Subir `version` en `package.json` en un PR propio: la tienda sólo acepta una versión mayor
   que la publicada.
2. `bun run zip:store` y, **enseguida**, `bun run build`. El primero deja en `.output/chrome-mv3`
   un manifest sin `key`, y una copia unpacked cargada desde ahí cambiaría de id al recargarla.
3. **Package → Upload new package** con `.output/manga-tracker-extension-<versión>-chrome.zip`.
4. Si cambió algún permiso: su justificación en **Privacy practices** (sección 5), y la tabla
   de `PRIVACY.md` en el mismo PR que el permiso. Un permiso con advertencia de instalación
   desactiva la extensión hasta que cada usuario lo acepte; uno sin advertencia, como
   `alarms`, se instala en silencio.
5. **Submit for review**. Con "publicar automáticamente" desmarcado queda lista para publicar
   durante 30 días. Una versión en revisión no se puede reemplazar: si hay que corregir algo,
   es otra versión y la revisión vuelve a empezar.

Las dos ids siguen siendo una decisión, no una tarea pendiente: el build unpacked conserva su
`key` y el de la tienda no la lleva.

### 0.2.1 — lo que cambia en la ficha

Nada. Sólo arreglos de detección, todos en el código empaquetado; se envió a revisión el
2026-12-14 (paquete de `main` con la versión en 0.2.1).

- **Permisos: los mismos que 0.2.0.** `wxt.config.ts`, de donde sale el manifest, no cambió
  desde el paquete de 0.2.0 (`50dc00f`). Verificarlo igual:
  `unzip -p .output/manga-tracker-extension-0.2.1-chrome.zip manifest.json`.
- **Privacy practices, descripción y capturas:** sin cambios.
- Lo que trae: una página que el sitio responde con error (404…) ya no se guarda como lectura,
  un nombre que es sólo la marca del sitio se descarta, y el "Leer" delante del nombre se quita
  también cuando el slug del sitio va con las palabras pegadas (lectorxd).

### 0.2.0 — lo que cambia en la ficha

Pensada para no tener que volver a subir otra en mucho tiempo: lo que antes costaba una
versión (una palabra nueva para "capítulo", un sitio que cambió de dominio, un tema de sitio,
el umbral de confianza, un aviso) ahora llega con la app de escritorio, por
`GET /api/extension-config` y `GET /api/site-rules`.

- **Permisos: los mismos que 0.1.4.** La insignia del ícono (`action.setBadgeText`), abrir
  la biblioteca o el siguiente capítulo (`tabs.create`) y la lista de sitios
  (`permissions.getAll`) no piden ninguno. Verificarlo antes de subir:
  `unzip -p .output/manga-tracker-extension-0.2.0-chrome.zip manifest.json` contra el de 0.1.4.
- **Privacy practices:** cambiar sólo el texto de `storage` por el de arriba. La declaración
  de datos no cambia: todo sigue yendo a localhost.
- **"¿Usás código remoto?" → No.** La configuración que llega del backend es JSON — palabras,
  números, expresiones regulares y selectores CSS que el código empaquetado interpreta —, y
  sólo desde `localhost`. Ningún script se descarga ni se evalúa.
- **Descripción:** opcional, el texto de la sección 3 ya trae las funciones nuevas.
- **Divulgación dentro de la extensión** (política vigente desde el 2026-08-01): antes de
  «Trackear este sitio» el popup dice qué se lee y que queda en la computadora; el permiso
  del sitio, pedido por Chrome con un gesto de la persona, es el consentimiento. Si un
  revisor pregunta: _"Before the user enables a site, the popup states what is read (the
  manga name and chapter of pages opened on that site) and that it is stored only in the
  companion application on the user's computer; the user then grants the site permission
  through Chrome's own prompt."_
- **Antes de subir**, cargar el build unpacked (`bun run install:local`) en Chrome y en Brave
  y calibrar a mano un sitio real: el arreglo de los clics del overlay se verificó con una
  reproducción del DOM de WXT en Chrome, no con la extensión cargada.

---

## 8. Si la rechazan

Los motivos habituales y qué hacer:

| Rechazo                               | Qué significa                                         | Arreglo                                           |
| ------------------------------------- | ----------------------------------------------------- | ------------------------------------------------- |
| _"key field not allowed in manifest"_ | Subiste el zip de `bun run zip`, no el de `zip:store` | Regenerar con `zip:store`                         |
| _Purple Potassium_ (permisos)         | Falta o no convence una justificación                 | Ampliar el campo del permiso señalado             |
| _Blue Argon_ (MV3)                    | Requisitos de Manifest V3                             | Poco probable acá: no hay código remoto ni `eval` |
| Falta política de privacidad          | La URL no era pública o no se abría                   | Verificar que el repo esté público                |

**La revisión no bloquea la entrega.** Mientras tanto, la app de escritorio instala la extensión
en modo guiado (copia la carpeta, abre `chrome://extensions` y muestra los pasos), que es
exactamente lo que hacés hoy a mano. La URL de la tienda es configuración de la app, no código:
el día que la aprueben pasa al modo de un clic sin publicar una versión nueva.
