# Bitácora · SteamScore
Una página por hito como máximo. Escrita mientras trabajaba.

## Hito 1 · RA3 · Modelo de machine learning

### Decisiones
| Fecha | Qué decidí | Por qué |
|---|---|---|
| 30 nov | Elijo el Steam Games Dataset (Hugging Face, 124.146 juegos, licencia MIT) | Muchas filas, datos numéricos, texto e imágenes de portada para el Hito 3 |
| 4 dic | Cambio el objetivo de "reseñas muy positivas" a **precio** (regresión) | El profesor validó la propuesta con cambios: otro compañero predice las reseñas con el mismo dataset |
| 4 dic | Saco de `X` todo lo que se sabe después del lanzamiento (reseñas, propietarios, tiempo de juego, Metacritic, DLC) | La app se usa antes de publicar: sería fuga de datos. Las reseñas solo sirven para filtrar |
| 9 dic | Quito juegos gratis, de más de 70 \$, el software y los de menos de 50 reseñas | Los gratis tienen otro modelo de negocio; por encima de 70 \$ había programas de 3D y ediciones para empresas; menos de 50 reseñas = fichas poco fiables |
| 9 dic | Quito `tags`, `Family Sharing` y `Steam Trading Cards` | `tags` estaba vacía en todos; `Family Sharing` la tiene el 99 %; los cromos llegan cuando el juego ya ha vendido (fuga) |
| 9 dic | One-hot de géneros (16) y categorías (39, solo las de al menos un 1 %) | El modelo solo entiende números; numerar los géneros 1, 2, 3 inventaría un orden |
| 9 dic | Mido con **MAE** | Es lo que le importa al estudio: cuántos dólares me equivoco. El RMSE lo dominan los pocos juegos caros |
| 9 dic | Me quedo con el **SVR** | Mejor MAE de la comparación (3,60 \$) |
| 14 dic | `C = 10`, `gamma = 0,01` con GridSearchCV (3 particiones) | Menor MAE en validación (≈ 3,74 \$); con `gamma` mayor memoriza |
| 16 dic | K-Means por géneros con k = 6 | La bajada de inercia cae de 7,3 % a 1,8 % al pasar de 6 a 7 |
| 16 dic | Añado un anexo (`prueba.ipynb`) que carga el modelo y lo prueba con 5 juegos reales, uno de ellos de 2026 (Mewgenics) | Comprobar que funciona fuera del notebook y con un juego que no ha visto nunca. Acierta en lo barato (Vampire Survivors, falla 0,20 \$) y se queda corto en lo caro, igual que en la sección 7 |

### Qué probé y qué salió
- Modelos tontos: decir siempre la media (6,22 \$) → MAE 4,60 \$; siempre la mediana → 4,22 \$. Regresión lineal → 3,95 \$ (R² 0,20).
- Comparación con una muestra de 10.000 (función de RS03B): SVR 3,60 \$ · lineal 3,98 \$ · KNN 4,09 \$ · árbol 4,09 \$ · tonto 4,65 \$. La lineal tiene mejor RMSE: el SVR acierta mejor los baratos y falla más en los caros.
- GridSearch sobre el SVR: en test, de 3,60 a **3,49 \$** de MAE y el R² de 0,14 a 0,20. Mejora un 17 % al mejor tonto.
- Por tramos: 1,88 \$ de error hasta 5 \$ y 20,43 \$ entre 20 y 70 \$. Casi nunca predice más de 25 \$.
- K-Means: el precio confirma los grupos aunque no lo usé. Estrategia y simulación es el más caro (mediana 5,87 \$) y casual el más barato (2,79 \$).

### Problemas y cómo los resolví
- **Columnas que parecían útiles y no lo eran**: `tags` vacía en los 124.146 juegos (lo comprobé contando listas vacías, como avisó el profesor) y `Steam Trading Cards`, que es fuga de datos aunque no lo parezca.
- **Precios absurdos**: el máximo era 999,98 \$. Al mirar los 10 más caros vi que eran software y ediciones para empresas, y además que había software barato mezclado con los juegos. Los filtré por precio y por género.
- **Huecos disfrazados**: no había NaN, pero sí listas vacías. Después de filtrar quedaban 75 juegos sin géneros o categorías y los quité. `full_audio_languages` vacía no es un hueco: significa que no hay doblaje.
- **El SVR tardaba mucho**: muestra de 10.000 juegos para comparar y ajustar, y todo el train solo para el modelo final.
- **El primer K-Means con 5 grupos** no salía del codo: miré cuánto bajaba la inercia en cada paso y el corte estaba en 6.
- **Errores de entorno**: PowerShell no dejaba activar el `.venv` (lo arreglé con `Set-ExecutionPolicy`), los `$` se convertían en fórmulas en Markdown (los escribí como `\$`) y tras reiniciar el kernel salían `NameError` (ejecuto siempre *Reiniciar → Ejecutar todo*).

### Uso de IA
He usado la IA (Claude) durante todo el hito, como se pedía. Lo que he hecho yo es ejecutar cada paso, mirar la salida, decidir con los datos delante y no seguir sin entender por qué salía cada cosa.

| Para qué la usé | Qué herramienta | Qué entendí o decidí yo |
|---|---|---|
| Elegir dataset y montar el repositorio (`.venv`, git, GitHub, `.gitignore`) | Claude | Qué es cada cosa y por qué el `.venv` y los datos no se suben |
| Código de carga, limpieza, one-hot y separación train/test, paso a paso con explicación de cada línea | Claude | Qué hace cada celda; las decisiones de limpieza las tomé mirando las salidas |
| Montar el notebook completo con la estructura del ejemplo del profesor (secciones 6 a 10) | Claude | Lo ejecuté, revisé los resultados y escribí las respuestas con mis números |
| Explicarme MAE/RMSE/R², validación cruzada, `gamma` y el método del codo | Claude | Por qué uso MAE y por qué elijo los hiperparámetros sin tocar el test |
| — | Revisión propia | Detecté que `tags` estaba vacía, que los juegos de 999 \$ eran software y que había software mezclado con los juegos |
| — | Decisiones propias | Precio como objetivo tras la corrección; filtros y tope de 70 \$; SVR; `C` y `gamma` mirando la curva; k = 6 mirando el codo; nombres de los grupos |
| Anexo de pruebas: montar `prueba.ipynb` y buscar los datos de Steam de los juegos | Claude | Lo ejecuté, comprobé que acierta en lo barato y falla en lo caro, y redacté las conclusiones |

## Hito 2 · RA4
*(se rellena en enero)*

## Hito 3 · RA5
*(se rellena en febrero)*
