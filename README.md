# 🧭 Trayectoria de IA: Analítica de Datos

Repositorio de apoyo para la clase **"IA para analítica de datos"** del Diplomado de IA para Docentes (EAFIT). Aquí están el código base de la app, los datasets del taller y la guía interactiva paso a paso.

- **Arquitectura del taller:** GitHub (control de versiones) → Streamlit (prototipado) → OpenAI (IA)
- **Duración de la sesión:** 2 horas
- **Perfil de los participantes:** docentes de distintas áreas (salud, humanidades, ingeniería, matemáticas), con tres rutas según su comodidad con el código: Explorador, Integrador y Experto.

## 📁 Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `main_app.py` | App en Streamlit con 4 pestañas: **1 · Carga de datos**, **2 · EDA estándar** (con muchas gráficas), **3 · Análisis de datos** (cuantitativo y cualitativo) y **4 · Análisis con IA**. Tiene un menú izquierdo (API Key, modelo, parámetros) y un bloque `# EXTENSIÓN` en la pestaña 3 donde las rutas Integrador y Experto agregan su propio código. |
| `requirements.txt` | Librerías necesarias para el despliegue (`streamlit`, `pandas`, `openai`, `plotly`, `numpy`). |
| `maestro.csv` | Dataset completo — 200 estudiantes, base de la que se derivan las tres vistas por nivel. |
| `basico.csv` | Vista recortada para la ruta Explorador (id, nota final, comentario). |
| `medio.csv` | Vista recortada para la ruta Integrador (participación, horario, nota final). |
| `experto.csv` | Vista completa para la ruta Experto, con ruido intencional (nulos y un valor en texto) para forzar limpieza de datos. |

Los datos son generados para fines pedagógicos de este taller; no corresponden a estudiantes reales.

## 🚀 Cómo empezar

Elige una de las dos rutas para tener tu propia copia editable:

### Opción A — Haz un fork de este repositorio
1. Da clic en **Fork** (arriba a la derecha de esta página).
2. Elige tu cuenta de GitHub como destino.
3. Confirma que tu copia haya quedado **pública** (Settings → visibilidad).

### Opción B — Crea tu propio repositorio desde cero
1. Ve a [github.com/new](https://github.com/new), nómbralo y marca **Public**.
2. Crea `main_app.py` y `requirements.txt` copiando el contenido de este repositorio.
3. Sube los 4 archivos CSV.

## ☁️ Desplegar en Streamlit Community Cloud

1. Entra a [share.streamlit.io](https://share.streamlit.io) con tu cuenta de GitHub.
2. **Create app** → elige tu repositorio (el fork o el que creaste) → *Main file path*: `main_app.py` → **Deploy**.
3. En el menú lateral de la app, introduce tu clave vigente en **Clave de API de OpenAI**. Debe aparecer «Llave detectada». Si administras el despliegue, también puedes guardar la clave en **Settings → Secrets** con esta entrada:

   ```toml
   OPENAI_API_KEY = "tu-clave-de-openai"
   ```

   Cada análisis que use el secreto del despliegue se cobra al proyecto de OpenAI asociado a esa clave.
4. En la pestaña **1 · Carga de datos** elige uno de los CSV (o súbelo) y recorre las pestañas en orden: primero 2 (EDA), luego 3 (análisis) y al final 4 (IA).

## 📘 Guía interactiva del taller

La guía paso a paso (con las 3 misiones, el diagrama de flujo, autoevaluación y material de apoyo) vive en:

🔗 *https://trayectoria-ia-eafit.netlify.app/*

## 🧠 Sobre el modelo de IA

La app llama a la API Responses de OpenAI con `gpt-4.1-mini` como modelo predeterminado. El menú lateral permite elegir `gpt-4.1`, ajustar la creatividad en ambos modelos y limitar las filas que se envían a la IA. También puedes escribir el ID de otro modelo disponible en tu proyecto que admita la API Responses.

Para ejecutarla localmente, instala las dependencias con `python -m pip install -r requirements.txt` e inicia la app con `python -m streamlit run main_app.py`. Puedes configurar la clave mediante la variable de entorno `OPENAI_API_KEY`, el archivo local `.streamlit/secrets.toml` o el campo de la barra lateral. Git ignora el archivo local de secretos.

## ✍️ Autor

**Jorge Iván Padilla Buriticá**
📧 [jipadillab@eafit.edu.co](mailto:jipadillab@eafit.edu.co)
🔗 [linkedin.com/in/jipadilla](https://www.linkedin.com/in/jipadilla)

## 📄 Uso

Material de uso académico para el Diplomado de IA para Docentes (EAFIT). Puedes usarlo, adaptarlo y compartirlo para fines educativos citando al autor.
