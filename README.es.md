<div align="center">

<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/name-dark.svg"><img src="docs/img/name-light.svg" alt="FlyRank ML Lab" height="165"></picture></h1>

### ¿Cuántos días hay que mirar un artículo nuevo para saber si alguien lo va a encontrar?

28.<br>Una división dice qué artículos revisar primero, y un modelo con 32 datos no se ganó el lugar.

<a href="work/notebooks/capstone.ipynb"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/es/test-link-dark.svg"><img src="docs/img/es/test-link-light.svg" alt="Leer la prueba" height="46"></picture></a>
<a href="https://colab.research.google.com/github/wolkowyski/flyrank-ml-lab/blob/main/work/notebooks/w01_research_question.ipynb"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/es/colab-dark.svg"><img src="docs/img/es/colab-light.svg" alt="Abrir en Colab" height="46"></picture></a>

118.955 artículos, 75 variantes del modelo y dos meses cerrados, abiertos una sola vez.<br>El estudio completo está en [el paper](https://wolkowyski.github.io/flyrank-ml-lab/), también en [PDF](docs/paper.pdf). Está en inglés.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/python-dark.svg"><img src="docs/img/stack/python-light.svg" alt="Python" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/jupyter-dark.svg"><img src="docs/img/stack/jupyter-light.svg" alt="Jupyter" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/duckdb-dark.svg"><img src="docs/img/stack/duckdb-light.svg" alt="DuckDB" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/pandas-dark.svg"><img src="docs/img/stack/pandas-light.svg" alt="pandas" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/numpy-dark.svg"><img src="docs/img/stack/numpy-light.svg" alt="NumPy" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/scikitlearn-dark.svg"><img src="docs/img/stack/scikitlearn-light.svg" alt="scikit-learn" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/matplotlib-dark.svg"><img src="docs/img/stack/matplotlib-light.svg" alt="Matplotlib" height="34"></picture>&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/huggingface-dark.svg"><img src="docs/img/stack/huggingface-light.svg" alt="Hugging Face" height="34"></picture>

<a href="https://github.com/wolkowyski/flyrank-ml-lab/actions/workflows/smoke-test.yml"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/es/tests-dark.svg"><img src="docs/img/es/tests-light.svg" alt="Pruebas" height="34"></picture></a>
<a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/es/license-dark.svg"><img src="docs/img/es/license-light.svg" alt="Licencia MIT" height="34"></picture></a>

[English](README.md) · **Español**

</div>

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/es/rule-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/es/rule-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/es/rule-dark.svg">
  <img src="docs/img/es/rule-light.svg" alt="Tres artículos en sus primeros 28 días. El primero tuvo 28 impresiones desde el día 1, o sea 1 por día, y va segundo en la revisión. El segundo tuvo las mismas 28 desde el día 22, o sea 4 por día, y va tercero. El que nunca se vio va primero" width="100%">
</picture></p>

## La regla

> Dividí las impresiones de los primeros 28 días por los días que pasaron desde que el artículo apareció en el buscador. Los más bajos van primero.

Una impresión es una vez que Google le muestra el artículo a alguien. Los dos primeros de arriba tienen las mismas 28, y la regla los distingue.

| En sus primeros 28 días | Qué hacer | Artículos, marzo de 2026 | No encontrados después |
|---|---|:---:|:---:|
| Nunca se vio | Revisar que esté publicado | 3.728 | 88,8% |
| Menos de una impresión por día | Revisar el tema, el título y el texto | 3.916 | 97,6% |
| Una o más por día | Esperar | 16.759 | 55,4% |

*No encontrado* quiere decir sin clics desde Google entre el día 29 y el 56. Les pasó a dos de cada tres artículos de ese mes. La regla detecta el 52,9% de ellos, y ordenar solo por impresiones, el 46,8%. Sus motivos y sus errores están en [ML‑07](work/notebooks/w04_baseline_score.ipynb). En los nueve meses que miré, y en la prueba final, el segundo grupo va de 95% a 98% y el primero cambia más, de 74% a 96%.

## Por qué 28 días

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/es/days-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/es/days-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/es/days-dark.svg">
  <img src="docs/img/es/days-light.svg" alt="Artículos perdidos que detecta el modelo: 34% con 7 días, 44% con 14, 48% con 21 y 54% con 28" width="100%">
</picture></p>

En los ocho meses usados para elegir el modelo, cada semana de espera detecta más. Yo había apostado por 14 días, y no se cumplió. La regla también necesita la espera: el día 28 detecta 13,5 puntos más que el 21. Es un promedio: en tres de los ocho meses la última semana sumó menos de 2 puntos, y 28 días es la espera más larga que probé.

Junio de 2026 fue el último mes cerrado. Ahí la regla ganó 11,2 puntos en la última semana, así que la espera se sostiene. Es el único mes con ese criterio escrito antes de abrirlo. Con 7 días el modelo le sacó 7,5 puntos a la regla, con un intervalo de -7,8 a 23,4, así que el primer aviso no quedó probado. Las dos pruebas están en el [capstone](work/notebooks/capstone.ipynb).

## El modelo que no alcanzó

Lo elegí entre 75 variantes, y en los ocho meses usados para elegirlo detectó más que la regla. Antes de abrir enero de 2026 escribí cuánto necesitaba para quedarse: 5 puntos más.

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/es/test-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/es/test-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/es/test-dark.svg">
  <img src="docs/img/es/test-light.svg" alt="En los ocho meses usados para elegirlo, el modelo detecta 9,8 puntos más que la regla, con un intervalo de 4,6 a 16,2. En enero de 2026, abierto una sola vez, 2,4 puntos, de -5,1 a 17,1. Hacían falta 5" width="100%">
</picture></p>

Sacó 2,4, así que queda la regla. Y tenía una ventaja, porque podía aprender de meses posteriores de otros clientes: con lo que se sabía el 28 de enero, el día de la primera decisión, quedan iguales. Las barras muestran cuánto puede cambiar cada resultado con otros clientes. La prueba entera está en [ML‑08](work/notebooks/w05_model.ipynb).

## Los notebooks

Están en inglés, como las consignas.

| Tarea | Notebook | Qué salió |
|---|---|---|
| ML‑01 | [Primera mirada](notebooks/01_first_look_and_discovery.ipynb) y [un modelo que se puede leer](notebooks/02_your_first_readable_model.ipynb) | Las páginas chicas disparan el 32% de las alertas y pierden el 0,7% del tráfico |
| ML‑02 | [La pregunta](work/notebooks/w01_research_question.ipynb) | Con menos de 100 impresiones en el primer mes, el 89% no tuvo clics en el segundo |
| ML‑03 | [La pregunta como tarea](work/notebooks/w02_ml_task_framing.ipynb) | Una lista ordenada, con un tope a sus errores |
| ML‑04 | [El contrato de datos](work/notebooks/w03_data_contract.ipynb) | Qué se sabe el día 28, y cómo se ve una fuga del futuro |
| ML‑07 | [La regla](work/notebooks/w04_baseline_score.ipynb) | Tres acciones, y los diez grupos de artículos para revisar primero |
| ML‑08 | [El modelo contra la regla](work/notebooks/w05_model.ipynb) | 9,8 puntos arriba donde se eligió, 2,4 en el mes cerrado |
| ML‑09 | [La auditoría](work/notebooks/w06_validation_audit.ipynb) | 28 días para decidir, y quizás 7 para un primer aviso |
| ML‑10 | [El plan semanal](work/notebooks/w07_action_playbook.ipynb) | Qué abre primero un editor, con 8,4 aciertos de cada 10 en los meses pasados |
| Capstone | [La prueba final](work/notebooks/capstone.ipynb) | Los 28 días se sostuvieron en junio, y el aviso del día 7 no quedó probado |
| ML‑11 | [El paper](https://wolkowyski.github.io/flyrank-ml-lab/) | El estudio completo, con la teoría, las demostraciones y lo que miré después de las pruebas |
| ML‑12 | [Para otros lectores](work/notebooks/capstone.ipynb) | Una demo de cinco minutos, un post corto y un resumen para un empleador, al final del capstone |
| Complemento | [Una segunda mirada](work/notebooks/supplement.ipynb) | De dónde sale la última semana, y qué usa el modelo |

## Cómo se midió

- Son 118.955 artículos, y a cada uno le pone nota un modelo que nunca vio a su cliente.
- Los datos se arman dos veces, la segunda con una copia que termina el día 28. Si un solo artículo cambia, el notebook se corta.
- Cada orden puede señalar por error la misma parte de artículos buenos, del 1% al 20%, y el resultado es el promedio. Cualquier orden saca 10,5.

## Lo que no dice

- Los datos traen el día en que se creó el artículo, y no el día en que se publicó. Uno publicado tarde se ve igual que uno que nadie encuentra.
- El 11% de los que nunca se vieron se encontró después. Por eso la acción es mirar la página, y no borrarla.
- El modelo casi nunca encuentra a los artículos que tenían clics y dejaron de tenerlos.
- Son conteos observados. No dicen por qué un artículo no se encuentra, ni cómo ordena Google las páginas.

## Usarlo

Los notebooks de ML‑01 a ML‑03 usan una muestra que viene con el repositorio, y no piden cuenta.

```bash
git clone https://github.com/wolkowyski/flyrank-ml-lab.git
cd flyrank-ml-lab
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

Los demás leen la base completa, con un token de Hugging Face: los pasos están en [SETUP.md](SETUP.md). Sus salidas guardadas son de scikit-learn 1.6.1, y otra versión puede cambiar algunos números.

## Quién hizo qué

Soy Braian Wolkowyski, estudiante de Ingeniería en Sistemas de Información en la UTN FRRe, Argentina. Este es mi trabajo para el track de machine learning de la pasantía de FlyRank. Yo elegí la pregunta y los criterios, y corrí todos los notebooks que leen la base completa.

`scripts/`, `data/`, `skills/` y las guías de `docs/` vienen de la [plantilla de FlyRank](https://github.com/flyrank-bih/flyrank-ml-internship-starter), con licencia [MIT](LICENSE). Los datos no están bajo MIT: siguen [DATA_USE.md](DATA_USE.md).
