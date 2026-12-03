# Hoja de ruta colaborativa para la apertura gubernamental

Versión web e interactiva de la *Hoja de ruta colaborativa para la apertura gubernamental*, una guía práctica para gobiernos y organismos públicos subnacionales. Es parte del compromiso “Desarrollo de Capacidades para un Estado Abierto” del 6.º Plan de Acción Nacional de Gobierno Abierto 2025–2027.

## Qué incluye

- **01 · Estado Abierto:** los cuatro principios (transparencia, rendición de cuentas, participación ciudadana e innovación), con sus mecanismos, recomendaciones y prácticas a evitar.
- **02 · Casos prácticos:** experiencias de Luján de Cuyo, Comodoro Rivadavia, Zárate, la Ciudad de Buenos Aires y Jesús María, cada una con su ficha completa.
- **03 · Cómo desarrollar una iniciativa:** las cuatro fases (diagnóstico, diseño y planificación, implementación, y monitoreo y evaluación), con acciones, preguntas orientadoras y la plantilla de compromiso de OGP.
- **04 · Factores transversales** para sostener una iniciativa en el tiempo.
- **05 · Otras experiencias:** iniciativas de Santa Fe, La Rioja, Posadas y Río Negro recibidas a través del Formulario de Experiencias, con el mismo formato de ficha.
- **Ficha descargable** de la iniciativa en `.docx` editable, PDF y datos en `.csv`.

## Cómo funciona

- Es un sitio estático: un solo archivo, `index.html`, sin servidor ni base de datos.
- Lo que cada persona completa queda guardado solo en su navegador (`localStorage`). No se envía a ningún lado.
- Recursos externos:
  - Tipografías Montserrat y Lora, desde Google Fonts.
  - [html2pdf.js](https://github.com/eKoopmans/html2pdf.js), desde cdnjs, para generar el PDF.
  - [docx](https://github.com/dolanmiu/docx), desde jsDelivr, para generar el `.docx`.

  Las bibliotecas se descargan solo cuando alguien pide un archivo.

## Publicarlo con GitHub Pages

1. Crear un repositorio **público** (por ejemplo `hoja-de-ruta-estado-abierto`).
2. Subir `index.html` y este `README.md` a la rama `main`.
3. Ir a **Settings → Pages → Build and deployment**:
   - En **Source**, elegir **Deploy from a branch**.
   - Elegir la rama `main` y la carpeta `/ (root)`, y guardar.
4. En uno o dos minutos el sitio queda en `https://USUARIO.github.io/hoja-de-ruta-estado-abierto/`.

Para verlo en una computadora sin publicarlo, alcanza con abrir `index.html` en el navegador.

---

Dirección Nacional de Políticas de Gobierno Abierto · Secretaría de Innovación, Ciencia y Tecnología · Jefatura de Gabinete de Ministros
