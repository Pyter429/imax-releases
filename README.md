<div align="center">
  <img src="imagenes/logo.svg" width="96" alt="Logotipo de Imax">
  <h1>Imax</h1>
  <p>Visualizador y editor de imágenes para Windows 11.<br>Rápido, ligero y sin conexión: tus fotos no salen de tu equipo.</p>
  <p><a href="https://github.com/Pyter429/imax-releases/releases/latest"><b>Descargar la última versión</b></a></p>
</div>

![Imax con una imagen abierta y las miniaturas de la carpeta](imagenes/visor.png)

## Qué puedes hacer

**Ver y ordenar**
- Recorrer una carpeta con miniaturas, zoom, pantalla completa y presentación.
- Buscar fotos por el texto que contienen, encontrar repetidas y comparar dos lado a lado.
- Cambiar el tamaño, el formato o el nombre de muchas fotos a la vez, siempre en copias.

**Editar**
- Recortar, enderezar, ajustar la luz y el color, aplicar filtros y anotar.
- Mejora automática que analiza cada foto y comparación con el original.
- Quitar el fondo de un retrato y poner un color u otra imagen.
- Preparar fotos tamaño infantil, pasaporte o credencial, y hojas listas para imprimir.

**Trabajar con documentos**
- Enderezar y limpiar la foto de una hoja, y juntar varias en un PDF con texto que se puede buscar.
- Tapar teléfonos, correos, CURP, RFC o tarjetas antes de compartir.
- Añadir tu firma o una marca de agua, copiar el texto y leer códigos QR y de barras.
- Abrir archivos PDF, y reducir una foto para que quepa en un correo o trámite.

| Filtros y ajustes | Buscar por texto |
|---|---|
| ![Editor con los filtros](imagenes/filtros.png) | ![Búsqueda de la palabra «recibo»](imagenes/buscar.png) |

![Foto de un recibo de ejemplo, enderezada y con el teléfono y el correo tapados](imagenes/tapar.png)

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
- Imax solo se conecta a internet para buscar y descargar versiones nuevas en GitHub. Las busca sola una vez al día como mucho, y puedes apagarlo en el menú `⋯`.
- Las actualizaciones van firmadas y nunca se instalan sin tu permiso.
- El original no cambia hasta que guardas, y lo que eliminas va a la Papelera.

## Atajos principales

| Acción | Atajo | Acción | Atajo |
|---|---|---|---|
| Abrir | `Ctrl+O` | Documento | `D` |
| Anterior / siguiente | `←` / `→` | PDF | `P` |
| Ajustar / tamaño real | `0` / `1` | Copiar el texto | `X` |
| Pantalla completa | `F11` | Buscar por texto | `Ctrl+F` |
| Editar | `E` | Comparar dos fotos | `K` |
| Mejora automática | `M` | Buscar repetidas | `B` |
| Girar | `R` | Cambiar varias fotos | `G` |
| Guardar | `Ctrl+S` | Reducir para enviar | `L` |

## Conviene saber

- La interfaz está solo en español.
- Abrir un PDF convierte sus páginas en imágenes: el PDF nuevo no conserva enlaces ni formularios. No abre los que tienen contraseña.
- El lector de texto puede equivocarse o saltarse algún renglón, sobre todo con letra a mano. Antes de compartir un documento con datos tapados, revísalo.
- Las medidas de las fotos para trámites son las habituales. Confirma siempre las que pide tu trámite.

## Preguntas frecuentes

**¿Cómo lo actualizo?** Imax avisa cuando hay una versión nueva. También puedes usar **Buscar actualizaciones** en el menú `⋯`.

**¿Cómo lo desinstalo?** En **Configuración → Aplicaciones → Aplicaciones instaladas**. Tus fotos no se tocan.

**¿Dónde está el código?** Este repositorio solo contiene los instaladores; el código no es público. Las licencias de las bibliotecas que usa Imax están en `LICENCIAS.txt`, en la carpeta de instalación.

<sub>Las capturas usan imágenes y datos inventados.</sub>
