# Programa de Servicio Social, Prácticas Profesionales y Homólogos · FGR

Sitio web informativo del Programa de Servicio Social, Prácticas Profesionales y Homólogos de las Unidades Administrativas de la Fiscalía General de la República. Contiene dos páginas, diseñadas para verse en celular:

| Archivo | Página | Uso |
| --- | --- | --- |
| `index.html` | Guía del programa | Beneficios, requisitos, postulación en 5 pasos, durante el servicio, preguntas frecuentes, informes y domicilios. |
| `catalogo.html` | Catálogo de carreras, programas y actividades | Búsqueda por nombre o actividad, exploración por área, listado A–Z y ficha de actividades de cada carrera. |

Las dos páginas están enlazadas entre sí: desde la ficha de cada carrera se llega a la guía, y desde la guía se llega al catálogo.

## Contenido del repositorio

```
index.html          Guía del programa (página principal)
catalogo.html       Catálogo de carreras
.nojekyll           Indica a GitHub Pages que publique los archivos tal como están
README.md           Este archivo
img/                Imágenes de las diapositivas, carruseles y ejemplos
  carreras/         107 fichas de carrera (archivos 007.webp a 113.webp)
  guia/             Encabezado, pie, portada y fotos del inmueble
  carrusel/         Capturas paso a paso (ANUIES, Oficialía Mayor, IMSS, IMSS-Bienestar, CURP, formato)
  expediente/       Ejemplo de expediente integrado (difuminado)
```

No modifique los nombres de las carpetas ni de los archivos: las páginas los buscan con esos nombres exactos.

## Cómo publicarlo en GitHub Pages (desde el navegador)

1. Inicie sesión en GitHub con la cuenta institucional que administrará el sitio.
2. Cree un repositorio nuevo: botón **New repository**. Asigne un nombre, por ejemplo `servicio-social-fgr`, márquelo como **Public** y active **Add a README file**. Seleccione **Create repository**.
3. En el repositorio, seleccione **Add file › Upload files**.
4. Suba los archivos en **tres partes**, porque GitHub permite subir hasta 100 archivos a la vez desde el navegador:
   - **Parte 1:** arrastre `index.html`, `catalogo.html`, `.nojekyll` y la carpeta `img` **sin** la subcarpeta `carreras` (es decir, los 7 archivos sueltos de `img` y las carpetas `guia`, `carrusel` y `expediente`). Escriba un mensaje, por ejemplo «Sitio web: guía y catálogo», y seleccione **Commit changes**.
   - **Parte 2:** vuelva a **Add file › Upload files** y arrastre los archivos `007.webp` a `060.webp` de `img/carreras`. Antes de confirmar, verifique que la ruta indicada sea `img/carreras/`; si no lo es, súbalos arrastrando la carpeta `carreras` con solo esos archivos. Seleccione **Commit changes**.
   - **Parte 3:** repita con los archivos `061.webp` a `113.webp`.
   - Si sube este `README.md`, reemplazará el que creó GitHub en el paso 2.
5. Active la publicación: **Settings › Pages**. En **Build and deployment**, en **Source**, seleccione **Deploy from a branch**; en **Branch**, seleccione `main` y la carpeta `/ (root)`. Seleccione **Save**.
6. Espere unos minutos y actualice la página de **Settings › Pages**: aparecerá la dirección del sitio, con la forma `https://NOMBRE-DE-LA-CUENTA.github.io/servicio-social-fgr/`.

Alternativa: con la aplicación **GitHub Desktop** se puede subir la carpeta completa en un solo paso, sin el límite de 100 archivos.

## Direcciones para los códigos QR del díptico

- Guía del programa: `https://NOMBRE-DE-LA-CUENTA.github.io/servicio-social-fgr/`
- Catálogo de carreras: `https://NOMBRE-DE-LA-CUENTA.github.io/servicio-social-fgr/catalogo.html`

Genere los códigos QR después de publicar y pruebe cada uno con un celular antes de imprimir.

## Cómo actualizar datos

Los datos generales (correos, teléfono, domicilios y enlaces) están al inicio del código de cada página, en la sección `DATOS GENERALES`. Si cambia alguno, edítelo **en los dos archivos** (`index.html` y `catalogo.html`): en GitHub, abra el archivo, seleccione el ícono del lápiz (**Edit this file**), haga el cambio y seleccione **Commit changes**. El sitio se actualiza en unos minutos.

## Privacidad

- El sitio no recopila ni envía datos. Los asistentes de correo y de envío arman los textos en el dispositivo de cada persona; la lista de documentos solo se recuerda en ese mismo navegador.
- Los ejemplos usan datos ficticios. Las capturas y el expediente de ejemplo tienen los datos personales ocultos o difuminados.

## Fuentes de la información

- Requisitos para Servicio Social y/o Prácticas Profesionales y Formato de Solicitud, publicados por la Oficialía Mayor de la FGR.
- Correos de la Administración Especializada de Vinculación y Servicio Social.
- Catálogo de Carreras, Programas y Actividades 2027.

Si algún dato cambia, prevalece lo que indiquen los documentos vigentes publicados por la Oficialía Mayor y los correos de la Administración.
