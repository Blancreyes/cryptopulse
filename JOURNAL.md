# 📓 Learning Journal — Data Engineering Bootcamp

> Diario semanal de aprendizaje. Una entrada por semana, mínimo 200 palabras.  
> Idioma: español (los comentarios técnicos en código siempre en inglés).

---

## 📋 Cómo escribir cada entrada

Cada entrada tiene 4 secciones obligatorias:

1. **🛠️ Qué hice esta semana** — concreto, no genérico.
2. **💡 Qué entendí por primera vez** — un concepto, patrón o "aha moment".
3. **🤔 Qué me costó o no entendí del todo** — los huecos reales. Aquí no te censures.
4. **❓ Pregunta abierta** — algo que quieres explorar la próxima semana.

Opcionalmente: 🔗 enlaces o recursos que te ayudaron.

---

## 📅 Semana 1 — Setup del entorno + primer repo

**Fechas**: 21/05/2026 — 22/05/2026  
**Horas dedicadas**: 5

### 🛠️ Qué hice esta semana

Esta semana monté desde cero el entorno de desarrollo para todo el bootcamp y publiqué mi primer repo profesional en GitHub.

**Configuración base**: detecté que mi Python 3.14 era demasiado nuevo para el stack del bootcamp (dbt y PySpark aún no lo soportan), así que instalé Python 3.12.10 en paralelo usando el `py launcher` para alternar entre ambas sin contaminar el PATH. Instalé también Git 2.54.0 configurando con detalle las 14 pantallas del wizard (editor por defecto VSCode, rama `main`, line endings cross-platform, autenticación moderna con Git Credential Manager).

**El repo**: creé `cryptopulse` en GitHub (público, sin inicialización automática). Configuré Git para usar main y line endings CRLF/LF cross-platform

**Aprendiendo Markdown**: Crear el README, lo escribí a mano para internalizar la sintaxis: headers, blockquotes, badges shields.io, tablas, listas de roadmap con checkboxes...

**Cierre**: primer commit con formato Conventional Commits (`chore: initial project scaffolding`), conexión del remote, y push exitoso vía OAuth.

### 💡 Qué entendí por primera vez

**Qué es un entorno virtual.** Antes pensaba que las librerías de Python se instalaban "en el sistema" como cualquier programa. Hoy entendí que un venv es una copia aislada de Python+pip dentro de la carpeta de un proyecto, y que cada proyecto debe tener el suyo para evitar conflictos entre versiones de librerías. La demostración tangible fue ejecutar `python --version` dos veces: una sin venv (3.14) y otra con venv activado (3.12.10). Mismo comando, distinto resultado.

**El modelo de 3 zonas de Git.** Working directory → staging area → repository. El staging area no es complicación gratuita: te permite seleccionar qué cambios incluir en cada commit. Sin esto, todos tus cambios irían juntos a la fuerza.

**Conventional Commits.** Los mensajes de commit no son texto libre — tienen una convención (`chore:`, `feat:`, `fix:`, etc.) que comunica al revisor el TIPO de cambio en 5 letras. Es algo que los recruiters notan.

### 🤔 Qué me costó o no entendí del todo

**El modelo de 3 zonas de Git.** Entendí los nombres (working directory, staging area, repository) pero todavía no sé cuándo tendría una situación donde NO quiero hacer `git add .` sino solo `git add archivo_especifico`. Necesito un ejemplo donde la utilidad del staging se vuelva obvia.

**Por qué hubo que cambiar la Execution Policy.** Sé que era para permitir ejecutar `Activate.ps1`, pero no entendí qué problema de seguridad resuelve esa restricción. Si Windows bloquea scripts por defecto, ¿cuál es el ataque que está tratando de prevenir?

**La sintaxis de las tablas Markdown.** Sé escribir los pipes y separadores, pero las opciones de alineación con `:` y la formación correcta de tablas anchas me siguen costando.

### ❓ Pregunta abierta para la próxima semana

¿Cómo se organizan los proyectos Python con muchos archivos? Vi que mi `cryptopulse` tiene una carpeta `src/` vacía. Imagino que ahí irá código en archivos `.py`, pero ¿cómo se "llaman" entre ellos? ¿Y cómo funcionan los "imports" cuando hay archivos en distintas carpetas?

### 🔗 Recursos útiles

**Visitados durante el setup:**
- [Python 3.12.10 release](https://www.python.org/downloads/release/python-31210/)
- [Git for Windows](https://git-scm.com/download/win)
- [Mi repo cryptopulse](https://github.com/Blancreyes/cryptopulse)

**Para profundizar:**
- [Conventional Commits spec](https://www.conventionalcommits.org/)
- [Markdown Guide cheat sheet](https://www.markdownguide.org/cheat-sheet/)
- [Python venv docs](https://docs.python.org/3/library/venv.html)

---

## 📅 Semana 2 — Python intermedio I: módulos, paquetes, imports, type hints

**Fechas**: 22/05/2026 — 23/05/2026  
**Horas dedicadas**: 4

### 🛠️ Qué hice esta semana

Esta semana di el salto de "ejecutar scripts sueltos" a entender cómo se organiza un proyecto Python real con múltiples archivos que se comunican entre sí. Construí un mini-proyecto (`week2-modules`) en un sandbox separado del repo principal de CryptoPulse para no contaminar el portfolio con experimentos.

**Módulos e imports básicos**: empecé creando dos archivos sueltos, `mate.py` (con funciones `sumar` y `restar`) y `calculadora.py` (que importa desde mate y usa sus funciones). Ejecuté `mate.py` directamente y descubrí que no producía output — eso me dejó claro la diferencia entre **definir** funciones y **ejecutarlas**. Un módulo de Python es una "biblioteca" de definiciones reutilizables, no un script de instrucciones.

**Paquetes y `__init__.py`**: refactoricé el mini-proyecto a una estructura con dos paquetes: `operaciones/` (con `aritmetica.py` y `geometria.py`) y `presentacion/` (con `formato.py`). Cada carpeta tiene su `__init__.py` vacío, que es el archivo "mágico" que convierte una carpeta en paquete Python. Aprendí la sintaxis de dot notation: `from operaciones.aritmetica import sumar, restar`.

**El patrón `if __name__ == "__main__":`**: hice un mini-experimento añadiendo `print(f"__name__ = {__name__}")` a `aritmetica.py` y ejecuté el archivo de dos formas (directamente y vía import desde calculadora). Vi con mis ojos cómo `__name__` toma valores distintos según el contexto. Después apliqué el patrón profesional para que cada módulo tenga su demo que solo se ejecuta cuando se lanza directamente.

**Type hints y Pylance**: añadí type hints (`a: int | float`, `-> str`) a todas las funciones del proyecto. Activé Pylance type checking en modo `basic` y vi en directo cómo VSCode subraya errores de tipo antes de ejecutar el código. Hice también el experimento de probar `"hola" + "mundo"` en el REPL para entender por qué Python no protege por defecto contra tipos incorrectos.

**Entregable cumplido**: 3 módulos en 2 paquetes, importándose entre sí, con type hints en todas las funciones, y patrón `__main__` aplicado.

### 💡 Qué entendí por primera vez

**La diferencia entre definir y ejecutar**. Hasta esta semana pensaba que "correr un archivo .py" significaba siempre ver output. Ahora entiendo que un archivo puede ser solo definiciones reutilizables (un módulo) o un punto de entrada que orquesta lógica (un script). Esa distinción cambia cómo organizo el código.

**Por qué los type hints son metadatos, no validación**. Esto me sorprendió mucho. Esperaba que Python lanzara un error al pasar tipos incorrectos, pero no — los type hints son anotaciones que las herramientas (Pylance, mypy) usan para avisar, pero Python en sí no las verifica en runtime. Eso es Python siendo dinámico por diseño.

**El patrón orquestador**. Después de refactorizar, `calculadora.py` no contiene lógica de cálculo ni de formato — solo coordina. La lógica vive en los paquetes. Esa separación de responsabilidades es lo que hace que un proyecto pueda escalar sin volverse caótico.

### 🤔 Qué me costó o no entendí del todo

**El propósito real de `__init__.py` vacío**. Entiendo que su presencia convierte una carpeta en paquete, pero no termino de tener intuición sobre cuándo y por qué se le añade contenido. La explicación dice "para controlar qué se exporta", pero no he visto un caso concreto donde lo use.

**La sintaxis multi-línea de funciones con type hints largos**. Visualmente la entiendo (cada parámetro en su línea, trailing comma, paréntesis cerrando a indentación cero), pero todavía no es automática para mí — la tengo que copiar mirando el patrón.

**`int | float` vs `float` cuando hay numeric tower**. Mencionaste que técnicamente `float` aceptaría `int` por subclase virtual, pero usamos `int | float` para ser explícitos. La intuición sobre cuándo ser explícito y cuándo confiar en el numeric tower aún no la tengo clara.

### ❓ Pregunta abierta para la próxima semana

En Semana 3 vamos a ver clases. Vengo arrastrando una duda desde antes: si los módulos ya me permiten agrupar funciones y los paquetes me permiten agrupar módulos, ¿cuándo merece la pena crear una clase en vez de añadir más funciones a un módulo? ¿Qué problema resuelve una clase que un módulo no?

### 🔗 Recursos útiles

- [PEP 8 — Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [PEP 484 — Type Hints](https://peps.python.org/pep-0484/)
- [Python docs: Modules](https://docs.python.org/3/tutorial/modules.html)
- [Pylance documentation](https://github.com/microsoft/pylance-release)

---

## 📅 Semana 3 — Python intermedio II: clases, excepciones, context managers, pathlib

**Fechas**: __ — __  
**Horas dedicadas**: __

### 🛠️ Qué hice esta semana

### 💡 Qué entendí por primera vez

### 🤔 Qué me costó o no entendí del todo

### ❓ Pregunta abierta para la próxima semana

### 🔗 Recursos útiles

---

## 📅 Semana 4 — SQL fundamentals I: SELECT, WHERE, JOIN, GROUP BY, NULL

**Fechas**: __ — __  
**Horas dedicadas**: __

### 🛠️ Qué hice esta semana

### 💡 Qué entendí por primera vez

### 🤔 Qué me costó o no entendí del todo

### ❓ Pregunta abierta para la próxima semana

### 🔗 Recursos útiles

---

## 📅 Semana 5 — SQL fundamentals II + Checkpoint 0

**Fechas**: __ — __  
**Horas dedicadas**: __

### 🛠️ Qué hice esta semana

### 💡 Qué entendí por primera vez

### 🤔 Qué me costó o no entendí del todo

### ❓ Pregunta abierta para la próxima semana

### 🔗 Recursos útiles

---

## 🏁 Cierre del Bloque 0

_(Al final de Semana 5, después de pasar el Checkpoint)_

### 📊 Auto-evaluación
- Python intermedio: __ / 10
- SQL básico: __ / 10
- Git/GitHub: __ / 10
- Confianza general: __ / 10

### 🎯 Lo que sé hacer ahora que no sabía hace 5 semanas

### 🧱 Lo que aún me incomoda

### 🚀 Listo para entrar al Bloque A?
