# Bitácora · SteamScore
Una página por hito como máximo. Escrita mientras trabajaba.

## Hito 1 · RA3 · Modelo de machine learning

### Decisiones
| Fecha | Qué decidí | Por qué |
|---|---|---|
| 30 nov | Steam Games Dataset (Hugging Face, 124.146 juegos, MIT) | Muchas filas, números, texto y portadas para el Hito 3 |
| 4 dic | Objetivo: **precio** (regresión) en vez de reseñas | Corrección del profesor: otro compañero predice las reseñas |
| 4 dic | Fuera de `X` todo lo posterior al lanzamiento (reseñas, propietarios, horas, Metacritic, DLC) | La app se usa antes de publicar: sería fuga de datos |
| 9 dic | Quito gratis, > 70 \$, software y < 50 reseñas → 26.205 juegos | Otro modelo de negocio, programas caros y fichas poco fiables |
| 9 dic | Quito `tags`, `Family Sharing` y `Steam Trading Cards` | Vacía / la tiene el 99 % / llega cuando ya ha vendido (fuga) |
| 9 dic | One-hot de 16 géneros y 39 categorías (≥ 1 %) | Numerarlos inventaría un orden |
| 9 dic | Mido con **MAE** y elijo **SVR** (3,60 \$ en la comparación) | Es lo que le importa al estudio: cuántos dólares me equivoco |
| 14 dic | `C = 10`, `gamma = 0,01` con GridSearchCV (3 particiones) | Menor MAE en validación; con `gamma` mayor memoriza |
| 16 dic | K-Means por géneros con k = 6 | La bajada de inercia cae de 7,3 % a 1,8 % al pasar a 7 |
| 16 dic | Todo en un solo `modelos/modelo.joblib` (Pipeline + K-Means + columnas) | Lo pide la entrega; el notebook lo vuelve a cargar tras reiniciar |
| 16 dic | Anexo `prueba.ipynb` con 5 juegos reales, uno de 2026 | Ver si funciona fuera del notebook y con un juego nunca visto |

### Qué probé y qué salió
- Tontos: media → MAE 4,60 \$; mediana → 4,22 \$. Lineal → 3,95 \$.
- SVR ajustado en test: **MAE 3,49 \$**, R² 0,20 (17 % mejor que el tonto). Falla 1,88 \$ hasta 5 \$ y 20,43 \$ entre 20 y 70 \$: casi nunca predice más de 25 \$.
- K-Means: sin usar el precio, Estrategia y simulación sale el grupo más caro y Casual el más barato.
- Anexo: Vampire Survivors (4,99 \$) falla solo 0,20 \$; Mewgenics (2026, 29,99 \$) sale 12,81 \$, la predicción más alta pero corta, igual que el tramo caro del test.

### Problemas y cómo los resolví
- **Columnas engañosas**: `tags` vacía en todos (lo vi contando listas vacías) y los cromos, que son fuga.
- **Precios absurdos** (máx. 999,98 \$): eran software y ediciones para empresas; filtré por precio y por género.
- **Huecos disfrazados**: no había NaN pero sí listas vacías; quité los 75 juegos sin géneros o categorías.
- **SVR lento**: muestra de 10.000 para comparar y ajustar; todo el train solo para el modelo final.
- **Entorno**: `Set-ExecutionPolicy` para el `.venv`, `\$` en Markdown y *Reiniciar → Ejecutar todo* para evitar `NameError`.

### Uso de IA
He usado Claude durante todo el hito. Yo ejecuté cada paso, miré las salidas y decidí con los datos delante.

| Para qué la usé | Herramienta | Qué entendí o decidí yo |
|---|---|---|
| Dataset y repositorio (`.venv`, git, GitHub, `.gitignore`) | Claude | Por qué el `.venv` y los datos no se suben |
| Carga, limpieza, one-hot y train/test, explicado línea a línea | Claude | Las decisiones de limpieza, mirando las salidas |
| Notebook completo con la estructura del profesor (secciones 6–10) y anexo de pruebas | Claude | Lo ejecuté, revisé los resultados y escribí las respuestas con mis números |
| Explicarme MAE/RMSE/R², validación cruzada, `gamma` y el codo | Claude | Por qué MAE y por qué ajusto sin tocar el test |
| — | Propio | Detecté `tags` vacía y el software mezclado; elegí precio, filtros, SVR, `C`/`gamma`, k = 6 y nombres de grupos |

## Hito 2 · RA4
*(se rellena en enero)*

## Hito 3 · RA5
*(se rellena en febrero)*
