# Escuela de Conductores CR — Landing Web

Sitio web informativo desarrollado para **Escuela de Conductores CR** (Estación Central, Santiago de Chile), enfocado en presentar sus cursos de manejo, ubicación, horarios y conversión directa mediante WhatsApp.

**Sitio en producción:** [https://escuela-conductores-cr.vercel.app/](https://escuela-conductores-cr.vercel.app/)

## Características

- **Catálogo de cursos:** detalle de modalidades Normal, Semi-Intensivo e Intensivo.
- **Contacto directo:** botón de agendamiento inmediato hacia WhatsApp con mensaje prellenado.
- **Ubicación y horarios:** mapa embebido de Google Maps, datos de contacto y enlaces a redes sociales.
- **Galería automática:** carrusel liviano en JavaScript puro sin dependencias externas.
- **SEO local básico:** metadatos geográficos (`CL-RM`), verificación de Google Search Console, `robots.txt` y `sitemap.xml`.

## Stack

- **Frontend:** HTML5, CSS3, JavaScript vanilla, Font Awesome.
- **Despliegue:** Vercel (sitio estático).

## Estructura del proyecto

```text
.
├── index.html          # Estructura semántica y carrusel
├── styles.css          # Estilos responsive y animaciones
├── robots.txt          # Directivas para motores de búsqueda
├── sitemap.xml         # Mapa del sitio para indexación SEO
└── *.png / *.jpg / .ico # Recursos gráficos y favicon
```

## Ejecución local

Al ser un sitio estático sin paso de compilación, basta con abrir `index.html` o levantar un servidor local:

```bash
python -m http.server 8000
```

Luego abrir `http://localhost:8000` en el navegador.

## Autor

**Matías Ziade** — [GitHub](https://github.com/Locmat) · [LinkedIn](https://www.linkedin.com/in/matias-ziade-parada-469332401)
