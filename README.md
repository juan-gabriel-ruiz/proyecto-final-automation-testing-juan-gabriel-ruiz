# Framework de Automatización de Pruebas (UI & API) – Proyecto Final

Solución integral de testing automatizado desarrollada en **Python** que unifica pruebas funcionales de interfaz web (**UI**) con **Selenium WebDriver** sobre [SauceDemo](https://www.saucedemo.com) y validación de servicios REST (**API**) con **Requests** sobre [JSONPlaceholder](https://jsonplaceholder.typicode.com).

El proyecto implementa el patrón de diseño **Page Object Model (POM)**, ejecución parametrizada mediante fuentes de datos externas, generación automática de reportes HTML con evidencia visual ante fallos y registro detallado de logs.

---

## Stack Tecnológico
- **Lenguaje:** Python 3.10+
- **Framework de Pruebas y Reportes:** Pytest + `pytest-html`
- **Automatización Web (UI):** Selenium WebDriver (Google Chrome)
- **Automatización de Servicios (API):** Requests
- **Control de Versiones e Integración Continua:** Git, GitHub y GitHub Actions

---

## Arquitectura del Proyecto
```text
proyecto-final-automation-testing-juan-gabriel-ruiz/
├── .github/workflows/    # Pipeline de CI/CD en GitHub Actions
├── data/                 # Sets de datos externos para parametrización (CSV y JSON)
├── pages/                # Clases Page Object Model (BasePage, Login, Inventory, Cart, Checkout)
├── reports/              # Salida de ejecución: reporte HTML, archivo de logs y capturas de fallo
├── tests/
│   ├── api/              # Casos de prueba sobre endpoints REST (GET, POST, DELETE, encadenamiento)
│   └── ui/               # Casos de prueba end-to-end de interfaz web
├── utils/                # Configuración global, lectura de archivos y sistema de logging
├── conftest.py           # Fixtures de ciclo de vida del navegador y hooks de captura ante fallos
├── pytest.ini            # Configuración de ejecución, marcadores y generación de reporte HTML
└── requirements.txt      # Dependencias del proyecto
```

---

## Instalación y Configuración

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/juan-gabriel-ruiz/proyecto-final-automation-testing-juan-gabriel-ruiz.git
   cd proyecto-final-automation-testing-juan-gabriel-ruiz
   ```

2. **Crear y activar el entorno virtual:**
   ```bash
   python -m venv .venv
   # En Windows (Git Bash):
   source .venv/Scripts/activate
   # En Linux / macOS:
   source .venv/bin/activate
   ```

3. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```
   > **Nota:** Es necesario contar con Google Chrome instalado localmente. Selenium Manager gestiona la descarga y compatibilidad del driver de forma automática.

---

## Ejecución de las Pruebas

Ejecutar la suite completa:
```bash
pytest
```

Filtrar por categoría utilizando los marcadores configurados en `pytest.ini`:
```bash
pytest -m ui              # Ejecuta únicamente las pruebas de interfaz (Selenium)
pytest -m api             # Ejecuta únicamente las pruebas de servicios (Requests)
pytest -m negative        # Ejecuta solo los escenarios negativos (UI y API)
```

Ejecutar en modo *headless* (sin interfaz gráfica, ideal para entornos CI):
```bash
HEADLESS=true pytest
```

---

## Interpretación de Reportes y Evidencias

Al finalizar cada corrida, el framework genera automáticamente los siguientes artefactos dentro de `reports/`:

- **`reports/report.html`:** Reporte visual autocontenido con el resumen de ejecución, estado de cada test (`PASSED` / `FAILED`), tiempos de duración y capturas de pantalla incrustadas en caso de error.
- **`reports/test_run.log`:** Registro cronológico detallado (`DEBUG` / `INFO` / `ERROR`) de cada paso ejecutado por los Page Objects y peticiones HTTP para facilitar la depuración.
- **`reports/screenshots/`:** Imágenes `.png` capturadas automáticamente en el instante en que falla una prueba de UI, nombradas con formato `<YYYYMMDD_HHMMSS>_<nombre_del_test>.png`.

---

## Alcance y Escenarios Cubiertos

- **Pruebas de UI (SauceDemo):**
  - Autenticación *data-driven* desde `data/login_data.csv` (usuario válido, usuario bloqueado, credenciales incorrectas y campos vacíos).
  - Cierre de sesión (*logout*) y verificación de redirección.
  - Gestión del carrito de compras: incorporación y eliminación de productos con validación de contador.
  - Ordenamiento de catálogo por precio (menor a mayor) y verificación numérica.
  - Flujo completo de compra (*checkout* exitoso) y validaciones de campos obligatorios mediante datos en `data/checkout_data.json`.

- **Pruebas de API (JSONPlaceholder):**
  - Consulta de recursos existentes (`GET` – HTTP 200) validando esquema y contenido JSON.
  - Consulta de recursos inexistentes (`GET` – escenario negativo HTTP 404).
  - Creación de nuevos registros (`POST` – HTTP 201) y eliminación (`DELETE` – HTTP 200).
  - Encadenamiento de peticiones: obtención dinámica de un `userId` para filtrar sus publicaciones asociadas.

---

## Principios de Diseño y Escalabilidad

- **Independencia de pruebas:** El fixture `driver` instancia una sesión limpia de navegador por cada función de test, evitando dependencias de estado entre ejecuciones.
- **Separación de responsabilidades:** Los selectores y acciones sobre el DOM residen exclusivamente dentro de `pages/`, manteniendo los archivos de `tests/` enfocados en el flujo de negocio y las aserciones.
- **Extensibilidad:** Para incorporar nuevas pruebas, basta con extender o crear una clase en `pages/`, añadir los datos requeridos en `data/` y definir los casos correspondientes en `tests/`.