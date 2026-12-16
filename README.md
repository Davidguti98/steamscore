# SteamScore

App de IA para estudios indie: **sugiere el precio de lanzamiento** de un juego de Steam a partir de lo que se sabe antes de publicarlo (géneros, categorías, logros, plataformas, idiomas), lo **agrupa con juegos parecidos** y, en el Hito 3, adivina su género a partir de la **portada**.

Proyecto de Big Data e IA · 2º DAW · IES Santiago Hernández · David Gutiérrez Bronte

## Datos
Steam Games Dataset (FronkonGames), licencia MIT: ver `datos/FUENTE.md`.

## Estructura
| Carpeta | Contenido |
|---|---|
| `notebooks/` | `hito1.ipynb`: limpieza, modelos, ajuste, K-Means y guardado (Hito 1) |
| `modelos/` | Modelos guardados con joblib (se generan al ejecutar el notebook) |
| `api/`, `app/` | Hito 2 |
| `docs/` | Propuesta del dataset |
| `bitacora.md` | Decisiones y uso de la IA |

## Instalación
```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

## Hito 1
Abrir `notebooks/hito1.ipynb`, elegir el kernel `.venv` y ejecutar **Reiniciar → Ejecutar todo**. La primera vez descarga los datos (unos 190 MB). Tarda unos minutos por el ajuste del SVR.

## Cómo arrancar la app
*(Se completa en el Hito 2.)*
