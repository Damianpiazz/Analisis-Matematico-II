# 📐 Análisis Matemático II — Laboratorios y Trabajos Prácticos

**Material de la cursada: de las EDO de primer orden a los campos vectoriales.**

Notebooks de Jupyter con el desarrollo matemático, la simulación y la verificación numérica de los trabajos prácticos — cada fórmula contrastada contra `sympy`/`scipy` y cada resultado reproducible con *Run All*.

![Python](https://img.shields.io/badge/Python_3.13-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-4D77CF?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![SymPy](https://img.shields.io/badge/SymPy-3B5526?logo=sympy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/JupyterLab-F37626?logo=jupyter&logoColor=white)

---

## 📖 Resumen de la teoría

Toda la cursada sigue un mismo hilo: **primero se resuelve el problema de forma analítica, después se verifica numéricamente y al final se visualiza.**

1. **Ecuaciones diferenciales ordinarias (TP 01A y 01B)** — se clasifican y resuelven EDO de primer orden (separables, lineales, exactas, factor integrantes) y de segundo orden (coeficientes constantes, coeficientes indeterminados con resonancia, variación de parámetros). Cada solución se verifica sustituyéndola en la EDO con residual numérico ≈ 0.
2. **Funciones de varias variables (TP 02 y 03)** — dominios, conjuntos de nivel y superficies; límites dobles, trayectorias y continuidad (discontinuidad evitable vs. esencial).
3. **Derivación en varias variables (TP 04 a 07)** — derivadas parciales y ecuación de Laplace; incrementos, diferenciales y diferenciabilidad; regla de la cadena multivariable y derivación implícita.
4. **Geometría y optimización (TP 08 a 10)** — funciones vectoriales y geometría diferencial de curvas (recta tangente, plano osculador, curvatura y torsión); gradiente, derivada direccional, plano tangente y recta normal; extremos relativos y absolutos con multiplicadores de Lagrange.
5. **Diseño de experiencias (DOE/MSR)** — diseños factoriales y de superficie de respuesta (CCD), metodología de superficies de respuesta y optimización multi-respuesta sobre funciones de respuesta ajustadas.
6. **Integrales múltiples (TP 10 a 13)** — integrales dobles (recintos, Fubini, áreas y volúmenes, coordenadas polares, superficie alabeada) e integrales triples en cartesianas, cilíndricas y esféricas, con aplicaciones mecánicas (masa, centro de masa, momento de inercia).
7. **Campos vectoriales (TP 14)** — operadores diferenciales (gradiente, divergencia, rotacional), campos conservativos y potenciales, e integrales de línea y de superficie.

La regla de oro de todo el repositorio: **ninguna fórmula se da por buena sin verificación numérica** (residuos y diferencias del orden de 10⁻¹⁶, a nivel de coma flotante, con `assert` en cada notebook).

---

## ✨ ¿Qué hay acá?

| TP | Notebook | Tema |
|---|---|---|
| 01A | `01-tp01a-edo-primer-orden.ipynb` | 🔁 EDO de primer orden: separables, lineales, exactas |
| 01B | `02-tp01b-edo-segundo-orden.ipynb` | ⚖️ EDO de segundo orden: homogéneas, resonancia, variación de parámetros |
| 02 | `03-tp02-funciones-varias-var.ipynb` | 🗻 Funciones de varias variables: superficies y curvas de nivel |
| 03 | `04-tp03-limites-continuidad.ipynb` | 🎯 Límites dobles, trayectorias y continuidad |
| 04 | `05-tp04-derivadas-parciales.ipynb` | 📈 Derivadas parciales y ecuación de Laplace |
| 05 | `06-tp05-incrementos-diferenciales.ipynb` | 📏 Incrementos, diferenciales y diferenciabilidad |
| 06 | `07-tp06-regla-cadena-implicita.ipynb` | 🌳 Regla de la cadena multivariable y derivación implícita |
| 07 | `08-tp07-funciones-vectoriales.ipynb` | 🌀 Funciones vectoriales y geometría diferencial de curvas |
| 08 | `09-tp08-gradiente-plano-tangente.ipynb` | 🧭 Gradiente, derivada direccional, plano tangente y recta normal |
| 09 | `10-tp09-extremos-lagrange.ipynb` | ⛰️ Extremos relativos y absolutos, multiplicadores de Lagrange |
| 10 | `11-tp10-integrales-dobles.ipynb` | 🟦 Integrales dobles: recintos y teorema de Fubini |
| 11 | `12-tp11-integrales-dobles-evalu.ipynb` | 📐 Integrales dobles: áreas, volúmenes, polares y superficie alabeada |
| 12 | `13-tp12-integrales-triples.ipynb` | 🧊 Integrales triples en coordenadas cartesianas |
| 13 | `14-tp13-cilindricas-esfericas.ipynb` | 🌐 Coordenadas cilíndricas y esféricas, aplicaciones mecánicas |
| 14 | `15-tp14-campos-vectoriales.ipynb` | 🌊 Campos vectoriales: divergencia, rotacional, integrales de línea y superficie |
| — | `08-DOE-MSR-Optimizacion.ipynb` | 🧪 DOE, superficies de respuesta y optimización multi-respuesta |

Cada notebook contiene el marco teórico en markdown, el desarrollo matemático resuelto paso a paso, la verificación numérica con `assert` y las figuras generadas con Matplotlib/Plotly.

---

## 🚀 Puesta en marcha

Requisitos: **Python 3.11+** (el entorno del repo usa 3.13).

```bash
# 1. Crear y activar el entorno virtual
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Registrar el kernel (opcional, para que el kernel "am2-env" apunte a este venv)
python -m ipykernel install --user --name am2-env

# 4. Abrir JupyterLab y ejecutar cualquier notebook
jupyter lab
```

Cada notebook es autocontenido: se ejecuta de arriba a abajo (*Run All*) y genera todas sus figuras. El kernel del repo es `am2-env` (display name *AM2 (venv)*).

---

## 📌 Convenciones

- **Verificación numérica**: ninguna fórmula del TP se da por buena sin contrastarla numéricamente (`assert` sobre residuos, diferenciales o integrales contra el valor simbólico con `sympy`).
- **LaTeX en figuras**: el mathtext de Matplotlib no soporta `\le`/`\ge`; se usa `\leq`/`\geq`. Las etiquetas con fórmulas usan strings raw (`r"..."`) para no corromper los escapes.
- **Figuras**: Matplotlib para estáticas (render inline con `%matplotlib inline`), Plotly para superficies interactivas (TP 08-DOE).
- **Dependencias adicionales a `requirements.txt`**: los notebooks usan además `pandas` y `plotly`, ya presentes en el entorno.
- **Idioma**: prosa y teoría en español; identificadores y comentarios de código en español también, siguiendo el estilo de los notebooks.
