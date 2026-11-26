# Team Challenge · Sprint 03-04 — Catálogo de películas

Análisis del dataset MovieLens con Pandas, enriquecimiento de 10 películas con la API de TMDB y resúmenes en español con Gemini.

## Estructura

```
TC_01_Sprint_03_04/
├── Team_Challenge_sprint03_04.ipynb   # Notebook con las partes 1, 2 y 3
├── data/                              # CSV de partida (movies, ratings, tags, links)
├── requirements.txt
├── .env.example                       # Variables de entorno necesarias (sin valores)
└── .gitignore
```

La carpeta `data_output/` no se sube al repositorio: se genera al ejecutar el notebook.

## Cómo ejecutarlo

1. Clonar el repositorio y entrar en la carpeta del ejercicio:

   ```bash
   git clone https://github.com/yordi33/ejercicio_TeamChallengue.git
   cd ejercicio_TeamChallengue/bootcamp_AI_Engineering_05_26/Team_Challenges/TC_01_Sprint_03_04
   ```

2. Crear y activar un entorno virtual e instalar las dependencias:

   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Mac/Linux
   pip install -r requirements.txt
   ```

3. Configurar las claves. Copiar `.env.example` como `.env` y rellenar:

   - `TMDB_READ_ACCESS_TOKEN`: Read Access Token de [TMDB](https://www.themoviedb.org/settings/api).
   - `GEMINI_API_KEY`: clave de [Google AI Studio](https://aistudio.google.com/).

   Si no hay `.env`, el notebook pide las claves al ejecutarse con `getpass`. El `.env` está en `.gitignore` y nunca se sube.

4. Abrir `Team_Challenge_sprint03_04.ipynb` desde esta carpeta (las rutas a `data/` son relativas), seleccionar el kernel del entorno virtual y ejecutar todas las celdas en orden.
