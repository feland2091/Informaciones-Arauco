# Informaciones Arauco

Sitio web estático para Informaciones Arauco. Está construido con HTML, CSS y JavaScript sin framework ni proceso de compilación, por lo que se puede publicar directamente desde GitHub en Netlify.

## Verlo en VS Code

Abre esta carpeta en VS Code y abre `index.html` en el navegador. También puedes usar la extensión Live Server.

## Publicarlo con GitHub y Netlify

1. Crea un repositorio en GitHub y sube los archivos de esta carpeta.
2. En Netlify, selecciona **Add new site → Import an existing project** y conecta el repositorio.
3. Deja el comando de build vacío. Usa `.` como directorio de publicación (también está configurado en `netlify.toml`).
4. Despliega. Luego puedes vincular el dominio `informacionesarauco.cl` desde la configuración de dominios de Netlify.

## Antes de publicar

- Cambia los enlaces genéricos de Facebook e Instagram en `index.html` por los perfiles oficiales.
- Reemplaza el monograma provisional por el logo oficial cuando esté disponible.
- Actualiza la nota destacada con una noticia real. La web no publica noticias automáticamente.
- Confirma autorización y condiciones de uso de las imágenes enlazadas en la galería. Puedes reemplazarlas por imágenes propias en una carpeta `assets/`.
- Edita los espacios comerciales y los nombres/descripciones de los planes en `index.html` según la oferta vigente.

## Archivos

- `index.html`: contenido y secciones.
- `styles.css`: diseño adaptable para teléfonos y pantallas grandes.
- `script.js`: menú móvil y año del pie de página.
- `netlify.toml`: configuración de publicación directa.
- `assets/logo-informaciones-arauco.jpg`: logo institucional utilizado en el encabezado y el pie de página.
