# Documentación del Sistema: Generador de Evaluaciones 2026

## 1. Descripción General
El **Generador de Evaluaciones 2026** es una aplicación web impulsada por Inteligencia Artificial diseñada para automatizar y agilizar la creación de evaluaciones académicas para docentes. El sistema permite al profesorado generar exámenes personalizados ingresando parámetros como nivel educativo, curso, materia y fuente de datos (documentos, imágenes, temas o texto libre), y luego compilar automáticamente la evaluación en un archivo estructurado de Microsoft Word (.docx).

**Autor / Organización:** ICG Software Group / Israel Condori Gonzales

---

## 2. Arquitectura del Sistema
El sistema sigue una arquitectura *Serverless* (sin servidor tradicional), diseñada para ser hospedada e integrada a través de **Netlify**.

### 2.1. Frontend (Cliente)
*   **HTML5 & CSS3:** Estructuración de la interfaz. Estilizado base y animaciones a través de un archivo `style.css` personalizado.
*   **Tailwind CSS:** Framework de utilidades para un diseño moderno, responsivo y rápido. Cargado vía CDN.
*   **JavaScript (Vanilla JS):** Lógica del cliente (`script.js`, `login.js`), manejo del DOM, control de eventos, lecturas y preprocesamiento de archivos (mammoth.js para leer docx).
*   **Lucide Icons:** Biblioteca de iconos ligeros utilizados en toda la interfaz.

### 2.2. Backend (Netlify Functions)
Utiliza funciones Serverless ejecutadas en entornos Node.js proporcionados por Netlify (`netlify/functions/`).
*   **`get-keys.js`:** Endpoint seguro que lee las variables de entorno (`process.env`) del servidor y provee de forma segura las claves API (API Keys) de Google Gemini al frontend para procesar las solicitudes.
*   **`generate-eval-word.js`:** Función fundamental que recibe el contenido generado (en Markdown) por la IA, lo procesa, formatea y genera dinámicamente un archivo binario `.docx` utilizando librerías como `docx`. Implementa algoritmos de conversión (como transpilar LaTeX a OMML) para soportar ecuaciones matemáticas nativas.

### 2.3. Inteligencia Artificial
*   **Google Gemini (Gemini 2.5 Flash):** Modelo principal utilizado para procesar el contexto (archivos, textos, instrucciones) y generar las preguntas y respuestas bajo las directrices de los prompts preestablecidos. El sistema implementa un mecanismo de "rotación de claves" para alta disponibilidad.

---

## 3. Características Principales

*   **Ingreso de Fuentes Múltiples:**
    *   **Documento:** Soporta subida de archivos Word (.docx) y PDF.
    *   **Texto Manual:** Permite pegar bloques grandes de teoría directamente en el navegador.
    *   **Imágenes:** Procesamiento multimodal para capturas de pantalla o fotos (por ejemplo, de ejercicios matemáticos) apoyado por IA.
    *   **Tema:** Generación a través de un concepto o tema específico.
*   **Personalización Académica:** Nivel educativo (Primaria, Secundaria, Superior), selección del número de preguntas (límite duro de 35) y tipo de preguntas (Opción múltiple, Verdadero/Falso, Desarrollo, etc.).
*   **Protección y Seguridad:** Sistema de Login simple en el cliente y protección básica contra copia/inspección (deshabilitación parcial de clics derechos y atajos del navegador). Las API keys de IA se almacenan como secretos en el Backend.
*   **Renderizado de Fórmulas:** Integración avanzada para que las fórmulas y notaciones científicas (devueltas en LaTeX por la IA) sean incrustadas de forma nativa en los archivos DOCX generados, permitiendo al docente editarlas en Office.
*   **Solucionario Automatizado:** Al generar el documento Word, el sistema incluye automáticamente una sección dedicada a la Hoja de Respuestas.

---

## 4. Estructura de Archivos
```text
/ (Raíz del proyecto)
├── index.html           # Interfaz de usuario principal y estructura web.
├── script.js            # Lógica central del Frontend, manejo de peticiones IA e interfaz.
├── login.js             # Lógica de la pantalla de acceso.
├── style.css            # Hoja de estilos personalizados (animaciones, componentes).
├── netlify.toml         # Archivo de configuración de Netlify (rutas y configuraciones de build).
├── package.json         # Dependencias para las funciones backend (docx, etc.).
├── .env                 # (No subido a Git) Variables de entorno locales.
├── /img/                # Directorio de recursos estáticos (logos, iconos).
│   ├── logo.png         # Logo institucional.
│   └── icono.png        # Favicon multiplataforma.
└── /netlify/functions/  # Backend Serverless.
    ├── get-keys.js          # Endpoint GET para obtener las Keys.
    └── generate-eval-word.js# Endpoint POST creador del archivo Word final.
```

---

## 5. Flujo de Funcionamiento
1.  **Autenticación:** El usuario ingresa la contraseña configurada en `login.js`.
2.  **Configuración:** El docente define los datos referenciales y el método de entrada de contenido.
3.  **Procesamiento Local:** Si sube un DOCX, el navegador usa `mammoth.js` para extraer texto base. Si es PDF/Imagen, se convierte a Base64.
4.  **Generación con IA:** `script.js` realiza el llamado local a `get-keys` para obtener una clave API e inicia la petición directa a la API de Gemini enviando un riguroso prompt pedagógico.
5.  **Recepción de Datos:** La IA devuelve la evaluación estructurada en texto Markdown.
6.  **Creación del Documento:** El front envía este Markdown mediante POST a `/generate-eval-word`. El servidor parsea el texto, detecta tablas, listas, fórmulas LaTeX, y ensambla un objeto DOCX.
7.  **Descarga:** El endpoint retorna un buffer del archivo final, y el navegador dispara la descarga para el usuario.

---

## 6. Despliegue (Deployment) y Mantenimiento

El entorno actual está configurado para un flujo de Integración Continua (CI/CD) a través de **GitHub** y **Netlify**.

### 6.1. Actualizar el código
Cualquier cambio realizado en los archivos debe ser registrado y enviado al repositorio:
```bash
git add .
git commit -m "Descripción de tu mejora"
git push origin main
```

### 6.2. Despliegue Automático
1.  Netlify monitorea la rama `main` en GitHub.
2.  Al detectar un "Push", Netlify ejecuta automáticamente un build.
3.  Instala las dependencias de `package.json` necesarias para las funciones backend.
4.  Publica el nuevo Frontend e instancia de nuevo las Serverless Functions.

### 6.3. Variables de Entorno (Environment Variables)
Las variables sensibles como las `GEMINI_API_KEY` (o claves múltiples) NO deben estar en el repositorio por seguridad (excluidas en `.gitignore`).
Deben configurarse en: **Panel de Control de Netlify -> Site Configuration -> Environment Variables**.
