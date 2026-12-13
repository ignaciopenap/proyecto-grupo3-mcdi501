# Proyecto — Grupo 3: Estadística Computacional para la Toma de Decisiones (MCDI501)

**Magíster en Ciencia de Datos e Inteligencia Artificial — Universidad Andrés Bello (UNAB)**  
**Docente:** Dr. Jean Paul Maidana  
**Integrantes (Grupo 3):**
- Victoria Álvarez Pinto (`@victoria-eap`)
- Raúl Hormazábal Figueroa (`@Rulman75`)
- Ignacio Peña Pizarro (`@ignaciopenap`)

**Dataset del Proyecto:** *Framingham Heart Study* (`data/raw/framingham.csv`, $n = 4.238$ pacientes, 16 variables, predicción de riesgo de enfermedad coronaria a 10 años `TenYearCHD`).

---

## Estructura del Repositorio

| Carpeta | Contenido |
| :--- | :--- |
| `01-apuntes/Semana01/` | Cuadernos ejecutables de estudio de la Semana 1 |
| `02-diapositivas/` | Presentaciones de apoyo del curso |
| `03-evaluaciones/formativa-1-eda-inferencia/` | Cuaderno Jupyter (`Formativa1_Framingham_Codigo.ipynb`), figuras y reporte de la **Evaluación Formativa 1** |
| `03-evaluaciones/sumativa-1-analisis-exploratorio-inferencial/` | Cuaderno Jupyter (`Sumativa1_Framingham_Codigo.ipynb`), figuras y reporte de la **Evaluación Sumativa 1 (20 %)** |
| `03-evaluaciones/sumativa-2-validacion-simulacion-remuestreo/` | Cuaderno Jupyter (`Sumativa2_Framingham_Codigo.ipynb`), figuras, cifras validadas y reporte de la **Evaluación Sumativa 2 (20 %)** |
| `03-evaluaciones/formativa-2-modelamiento-predictivo/` | Cuaderno Jupyter (`Formativa2_Framingham_Codigo.ipynb`) y figura de evaluación de la **Evaluación Formativa 2 (0 %)** |
| `03-evaluaciones/sumativa-3-modelamiento-predictivo-integrado/` | Cuaderno maestro (`Sumativa3_Framingham_Codigo.ipynb`), 5 figuras e informe final integrado PDF de la **Evaluación Sumativa 3 (60 %)** |
| `04-plantillas/word/` | Plantillas oficiales de informe en formato Word |
| `data/raw/` | Dataset original `framingham.csv` |

## Configuración del entorno (Windows + Git Bash)

Requisito: Python 3 instalado desde python.org, con la opción "Add python.exe to PATH" marcada.

```bash
# 1. Clonar el repo (solo la primera vez)
git clone https://github.com/ignaciopenap/proyecto-grupo3-mcdi501.git
cd proyecto-grupo3-mcdi501

# 2. Crear el entorno virtual (solo la primera vez)
py -m venv .venv            # si "py" no existe: python -m venv .venv

# 3. Activar el entorno (cada vez que abras una terminal)
source .venv/Scripts/activate   # en macOS/Linux: source .venv/bin/activate

# 4. Instalar dependencias
python -m pip install -r requirements.txt
```

Sabrás que el entorno está activo porque aparece `(.venv)` en el prompt. Para salir: `deactivate`.

### Actualizar tu copia local
```bash
git pull origin main
```

### Problemas comunes
- `pip: command not found`: usa `python -m pip` en vez de `pip`.
- `py: command not found`: usa `python`. Si tampoco existe, reinstala Python marcando "Add to PATH" y reabre Git Bash.