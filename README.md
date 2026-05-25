# Conversor Premium de Markdown a Word (.docx) 📝🎨

Una aplicación web interactiva de página única (SPA), 100% cliente, diseñada para convertir archivos de Markdown (`.md`) a documentos de Microsoft Word (`.docx`) preservando perfectamente su estilo, estructura y maquetado original de forma limpia, profesional y libre de distorsiones.

---

## 🚀 Características Clave

- 💻 **100% en Cliente (Privacidad Total)**: Todo el procesamiento del Markdown, la carga de imágenes y la compilación a Word ocurren directamente dentro de tu navegador de manera local. Tus datos e imágenes nunca viajan a servidores externos.
- 👁️ **Vista Previa 1:1 Interactiva**: Simulación física en tiempo real de una página física A4 de Word con sombras elegantes. Observa exactamente cómo lucirá tu documento final impreso mientras escribes o personalizas el estilo.
- 🎨 **Personalización Avanzada**:
  - **Plantillas Preestablecidas**: *Informe Técnico, Académico (APA), Moderno/Comercial y Editorial*.
  - **Tipografías Profesionales**: *Inter, Lora (Serif), Calibri (Estándar Office), Arial, Georgia, Garamond y Courier New*.
  - **Paleta de Acentos**: Cambia dinámicamente el color de los títulos seleccionando de una paleta preestablecida o usando un selector hexadecimal libre.
  - **Márgenes e Interlineados**: Configuración interactiva de márgenes (Normal, Estrecho, Ancho) e interlineados (Sencillo 1.15, Estándar 1.5, o Doble 2.0).
- 🖼️ **Galería e Incrustación de Imágenes**:
  - Carga masiva de capturas o imágenes locales en paralelo.
  - **Emparejamiento Inteligente (Fuzzy Matching)**: La app decodifica y empareja de forma inteligente los enlaces de imágenes relativas del markdown (`img/captura.png`) con las imágenes cargadas en la galería de la app, resolviendo automáticamente caracteres de URL.
  - **Conservación de Aspecto Proporcional**: Las imágenes se incrustan en el `.docx` a escala proporcional perfecta conservando su relación de aspecto original para evitar estiramientos o distorsiones.
- 📄 **Portada y Tabla de Contenidos Automática**:
  - Generación de portadas comerciales estructuradas en la primera página con título, subtítulo, autor y fecha.
  - Tabla de contenidos interactiva que se inserta de forma ordenada mediante guías de puntos.
- 🔗 **Encabezados y Pies de Página Inteligentes**: Configuración de textos opcionales para cabecera y pie de página con numeración secuencial de páginas. Si se dejan vacíos, se omiten de manera limpia y sin dejar áreas en blanco.

---

## 🛠️ Cómo Utilizar

Dado que es una aplicación totalmente autónoma y autogestionada, no requiere instalación de dependencias, servidores Node ni configuraciones locales complejas:

1. **Clona el Repositorio**:
   ```bash
   git clone https://github.com/JuanPabloSp/Conversor-.md-a-.doc.git
   ```
2. **Abre la Aplicación**:
   Navega en tu explorador de archivos y haz **doble clic** sobre el archivo **`index.html`** (o arrástralo directamente a una pestaña de Google Chrome o Microsoft Edge).
3. **Carga y Convierte**:
   - Haz clic en **Importar .md** en la cabecera del editor para cargar cualquier archivo Markdown de tu computadora.
   - Si tu archivo contiene imágenes, súbelas de forma conjunta en la sección **Galería de Imágenes** (en el panel lateral izquierdo).
   - Ajusta tipografías y colores en el panel izquierdo.
   - Haz clic en **Exportar a Word (.docx)** en la esquina superior derecha para descargar tu archivo final estructurado de inmediato.
