<div align="center">
  <img src="imagenes/logo.svg" width="96" alt="Logotipo de Imax">
  <h1>Imax</h1>
  <p>Visualizador y editor de imágenes para Windows 11.<br>Rápido, ligero y sin conexión: tus fotos no salen de tu equipo.</p>
  <p><a href="https://github.com/Pyter429/imax-releases/releases/latest"><b>Descargar la última versión</b></a> · <a href="#english">English</a></p>
</div>

![Imax con una imagen abierta y las miniaturas de la carpeta](imagenes/visor.png)

## Qué puedes hacer

**Ver y ordenar**
- Seguir donde estabas al abrir Imax, y tener tus carpetas en una Galería por meses.
- Marcar favoritas y reunir fotos en álbumes sin moverlas ni copiarlas.
- Restaurar fotos de la Papelera de Windows.
- Recorrer una carpeta con miniaturas, zoom, pantalla completa y presentación.
- Arrastrar una foto a una carpeta o a otro programa para copiarla.
- Buscar fotos por el texto que contienen, encontrar repetidas y comparar dos lado a lado.
- Cambiar el tamaño, el formato o el nombre de muchas fotos a la vez, siempre en copias.

**Editar**
- Recortar, enderezar, corregir la perspectiva, ajustar la luz y el color, aplicar filtros y anotar.
- Mejora automática que analiza cada foto y comparación con el original.
- Corregir el color con niveles y cuentagotas de negro, gris y blanco. Imax puede buscar esos tonos en la foto por ti.
- Cambiar solo un color de la foto, como los azules del cielo, sin tocar los demás.
- Ajustar por separado a la persona y al fondo, y guardar tus propios ajustes para usarlos en otras fotos.
- Llevar una foto a formato cuadrado, 4:5, 9:16 o 16:9 sin recortarla.
- Desenfocar el fondo de un retrato o dejarlo en blanco y negro, o quitarlo y poner un color u otra imagen, con un modelo opcional que separa mejor el pelo.
- Preparar fotos tamaño infantil, pasaporte o credencial, y hojas listas para imprimir.

**Trabajar con documentos**
- Enderezar y limpiar la foto de una hoja o una credencial, y juntar varias en un PDF con texto que se puede buscar.
- Tapar teléfonos, correos, CURP, RFC o tarjetas antes de compartir.
- Añadir tu firma o una marca de agua, copiar el texto y leer códigos QR y de barras.
- Abrir archivos PDF, y reducir una foto para que quepa en un correo o trámite.

![Galería con las fotos ordenadas por meses](imagenes/galeria.png)

| Filtros y ajustes | Buscar por texto |
|---|---|
| ![Editor con los filtros, con la imagen original a la izquierda y la cambiada a la derecha](imagenes/filtros.png) | ![Búsqueda de la palabra «recibo»](imagenes/buscar.png) |

**Corregir el color con un toque:** Imax marca en la foto el negro, el blanco y los grises, y tú tocas los que quieras.

| Buscar tonos | Antes y después |
|---|---|
| ![Niveles, con el punto negro, el blanco y tres grises marcados sobre la imagen](imagenes/tonos.png) | ![La misma imagen, apagada a la izquierda y corregida a la derecha](imagenes/niveles.png) |

**De una foto torcida a un documento limpio**, con el teléfono y el correo tapados:

![Imax detecta la hoja en la foto de un recibo de ejemplo, la endereza y tapa el teléfono y el correo](imagenes/documento.gif)

## Instalar

1. Descarga el archivo `Imax-…-setup.exe` desde [la última versión](https://github.com/Pyter429/imax-releases/releases/latest).
2. Ábrelo y sigue los pasos. No necesita permisos de administrador.
3. Para abrir tus fotos con doble clic: clic derecho en una foto, **Abrir con**, **Elegir otra aplicación**, Imax y **Siempre**.

**Si Windows muestra un aviso de «editor desconocido»:** aparece porque Imax todavía no tiene un certificado de pago. Comprueba que lo descargaste de esta página y elige **Más información** y **Ejecutar de todas formas**.

<details>
<summary>Comprobar que la descarga es auténtica</summary>

En PowerShell, en la carpeta de la descarga:

```powershell
Get-FileHash .\Imax-*-setup.exe
```

El resultado debe coincidir con el archivo `SHA256.txt` de la misma versión, sin importar las mayúsculas.
</details>

**Requisitos:** Windows 11 de 64 bits. El instalador ocupa unos 8 MB.

## Formatos

- **Abre:** JPEG, PNG, WebP, GIF, BMP, ICO, AVIF, SVG, TIFF, HEIC y PDF.
- **Guarda:** JPEG, PNG, WebP, BMP, TIFF y PDF.

HEIC, el formato de los iPhone, necesita los complementos de Windows para ese formato.

## Privacidad

- Las fotos, los documentos y la firma se procesan en tu equipo. No hay cuentas, anuncios ni estadísticas de uso.
- Imax solo se conecta a internet para buscar y descargar versiones nuevas en GitHub y, si tú lo pides, el modelo que mejora los bordes al quitar el fondo. Las versiones las busca sola cada vez que la abres, y puedes apagarlo en la **Configuración** de Imax (`Ctrl+,`).
- Las actualizaciones van firmadas y nunca se instalan sin tu permiso.
- El original no cambia hasta que guardas, y lo que eliminas va a la Papelera. Solo se borra para siempre si lo pides desde la pantalla Papelera, que pregunta antes.

## Atajos principales

| Acción | Atajo | Acción | Atajo |
|---|---|---|---|
| Abrir | `Ctrl+O` | Documento | `D` |
| Anterior / siguiente | `←` / `→` | PDF | `P` |
| Ajustar / tamaño real | `0` / `1` | Copiar el texto | `X` |
| Pantalla completa | `F11` | Buscar por texto | `Ctrl+F` |
| Editar | `E` | Comparar dos fotos | `K` |
| Mejora automática | `M` | Buscar repetidas | `B` |
| Favorita | `H` | Añadir a un álbum | `A` |
| Volver a Inicio | `Alt+Inicio` | Menú de una foto | `Mayús+F10` |
| Girar | `R` | Cambiar varias fotos | `G` |
| Guardar | `Ctrl+S` | Reducir para enviar | `L` |
| Configuración | `Ctrl+,` | Todos los atajos | `F1` |

## Conviene saber

- La interfaz está en español, inglés y portugués de Brasil. Usa el idioma de Windows, y puedes cambiarlo en la **Configuración** de Imax (`Ctrl+,`).
- **Mejorar bordes**, al quitar el fondo, descarga un modelo de 182 MB la primera vez y necesita unos 2,5 GB de memoria libre mientras trabaja. Si no los hay, Imax te lo dice y te ayuda a conseguirlos. Sin el modelo, el recorte rápido funciona igual. Con él, eliges una vez bordes rápidos o mejorados e Imax lo recuerda.
- **Guardar como** recuerda la carpeta que elijas para las copias y nunca sobrescribe otra foto por su cuenta.
- Abrir un PDF convierte sus páginas en imágenes: el PDF nuevo no conserva enlaces ni formularios. No abre los que tienen contraseña.
- El lector de texto puede equivocarse o saltarse algún renglón, sobre todo con letra a mano. Antes de compartir un documento con datos tapados, revísalo.
- Las medidas de las fotos para trámites son las habituales. Confirma siempre las que pide tu trámite.

## Preguntas frecuentes

**¿Cómo lo actualizo?** Imax avisa cuando hay una versión nueva. También puedes usar **Buscar actualizaciones** en el menú `⋯`.

**¿El antivirus interrumpe las actualizaciones?** Algunos, como AVG, analizan cada versión nueva porque todavía la conocen pocas personas, y pueden detener el instalador. Lo más sencillo es esperar a que termine el análisis y volver a pulsar **Actualizar**. Si se repite, puedes añadir estas dos carpetas a las excepciones del antivirus:

| Carpeta | Qué contiene |
|---|---|
| `%LOCALAPPDATA%\Imax` | El programa |
| `%LOCALAPPDATA%\com.imax.app\actualizar` | El instalador que descarga Imax. Aparece con la primera actualización desde la 0.1.2 |

Para ver la ruta completa, pega cada una en la barra de direcciones del Explorador y pulsa `Entrar`. En AVG están en **Menú → Configuración → General → Excepciones**; si te pide una ruta, termínala en `\*` para incluir lo que hay dentro.

Es opcional: el antivirus dejará de revisar esas carpetas, así que añade solo esas dos, nunca `Descargas` ni el disco entero, y descarga Imax únicamente desde esta página.

**¿Cómo lo desinstalo?** En la configuración de Windows: **Configuración → Aplicaciones → Aplicaciones instaladas**. Tus fotos no se tocan.

**¿Dónde está el código?** Este repositorio solo contiene los instaladores; el código no es público. Las licencias de las bibliotecas que usa Imax están en `LICENCIAS.txt`, en la carpeta de instalación.

## English

**Imax is a fast, lightweight image viewer and editor for Windows 11.** Your photos are processed on your device and never uploaded.

> The interface is available in English, Spanish and Brazilian Portuguese. It follows your Windows language, and you can change it in **Settings** (`Ctrl+,`).

- **View and organize:** pick up where you left off, browse folders or a gallery sorted by month, mark favorites, make albums without moving your photos, restore photos from the Recycle Bin, search photos by the text in them, find duplicates and compare two photos side by side.
- **Edit:** crop, straighten, fix perspective, fit a photo to a square, 4:5, 9:16 or 16:9 format without cropping, adjust light and color for the whole photo or just the person or the background, save your own adjustments, set levels with black, gray and white eyedroppers, change a single color, apply filters, annotate, and blur the background of portraits, turn it black and white or remove it, with an optional model for finer hair and edges (182 MB download, needs about 2.5 GB of free memory).
- **Scan documents:** straighten a photo of a page or ID card, hide personal data, add your signature and create searchable PDFs.
- **Convert:** resize, rename or change the format of many photos at once, always as copies.

**Correct color with one tap:** Imax marks the black, the white and the grays in the photo, and you tap the ones you want. The screenshots show the interface in Spanish.

| Find tones | Before and after |
|---|---|
| ![Levels, with the black point, the white point and three grays marked on the image](imagenes/tonos.png) | ![The same image, dull on the left and corrected on the right](imagenes/niveles.png) |

**Install:** download `Imax-…-setup.exe` from the [latest release](https://github.com/Pyter429/imax-releases/releases/latest) and open it. Requires 64-bit Windows 11; no administrator rights needed. Windows may warn about an unknown publisher because Imax does not have a paid certificate yet.

**Antivirus interrupting updates?** Some, such as AVG, scan every new version and may stop the installer. Wait for the scan to finish and try again. If it keeps happening, you can add `%LOCALAPPDATA%\Imax` and `%LOCALAPPDATA%\com.imax.app\actualizar` to its exceptions. This is optional: your antivirus will stop checking those two folders.

**Privacy:** no accounts, ads or usage tracking. Imax only connects to GitHub to check for and download updates and, if you ask for it, the model that refines edges when removing the background. It checks for updates each time it opens, and you can turn that off. Updates are signed and never install without your permission.

<sub>Las capturas usan imágenes y datos inventados.</sub>
