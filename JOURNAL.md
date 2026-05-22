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

### 🤔 Qué me costó o no entendí del todo

**El modelo de 3 zonas de Git.** Entendí los nombres (working directory, staging area, repository) pero todavía no sé cuándo tendría una situación donde NO quiero hacer `git add .` sino solo `git add archivo_especifico`. Necesito un ejemplo donde la utilidad del staging se vuelva obvia.

**Por qué hubo que cambiar la Execution Policy.** Sé que era para permitir ejecutar `Activate.ps1`, pero no entendí qué problema de seguridad resuelve esa restricción. Si Windows bloquea scripts por defecto, ¿cuál es el ataque que está tratando de prevenir?

**La sintaxis de las tablas Markdown.** Sé escribir los pipes y separadores, pero las opciones de alineación con `:` y la formación correcta de tablas anchas me siguen costando.

### ❓ Pregunta abierta para la próxima semana

### ❓ Pregunta abierta para la próxima semana

¿Cómo se organizan los proyectos Python con muchos archivos? Vi que mi `cryptopulse` tiene una carpeta `src/` vacía. Imagino que ahí irá código en archivos `.py`, pero ¿cómo se "llaman" entre ellos? ¿Y cómo funcionan los "imports" cuando hay archivos en distintas carpetas?

### 🔗 Recursos útiles

---

## 📅 Semana 2 — Python intermedio I: módulos, paquetes, imports, type hints

**Fechas**: __ — __  
**Horas dedicadas**: __

### 🛠️ Qué hice esta semana

### 💡 Qué entendí por primera vez

### 🤔 Qué me costó o no entendí del todo

### ❓ Pregunta abierta para la próxima semana

### 🔗 Recursos útiles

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
