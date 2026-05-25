# 🧪 Suite de Pruebas E2E — Sauce Demo

> Proyecto de automatización de pruebas end-to-end para [Sauce Demo](https://www.saucedemo.com/), validando flujos críticos de la aplicación: login, catálogo de productos y carrito de compras.

---

## 📋 Tabla de Contenidos

- [Propósito](#-propósito)
- [Tecnologías](#-tecnologías)
- [Instalación](#-instalación)
- [Ejecutar las pruebas](#-ejecutar-las-pruebas)
- [Casos de prueba](#-casos-de-prueba)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Licencia](#-licencia)

---

## 🎯 Propósito

Este proyecto contiene una suite de pruebas automatizadas end-to-end (E2E) desarrolladas con **Selenium WebDriver** y **pytest** para verificar el comportamiento correcto de la aplicación web Sauce Demo.

Los flujos cubiertos son:

- ✅ Autenticación de usuarios
- ✅ Visualización del catálogo de productos
- ✅ Agregado de productos al carrito de compras

---

## 🛠️ Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| Python | ≥ 3.9 | Lenguaje principal |
| pytest | ≥ 7.0 | Framework de testing |
| Selenium WebDriver | ≥ 4.0 | Automatización del navegador |
| WebDriverWait | — | Esperas explícitas (incluido en Selenium) |

---

## ⚙️ Instalación

### 1. Cloná el repositorio

```bash
git clone https://github.com/tu-usuario/tu-repositorio.git
cd tu-repositorio
```

### 2. Creá y activá un entorno virtual

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows
```

### 3. Instalá las dependencias

```bash
pip install -r requirements.txt
```

> **Requisito adicional:** es necesario tener instalado el navegador correspondiente (Chrome, Firefox, etc.) y su WebDriver compatible. Con Selenium 4+ el driver puede gestionarse automáticamente via `selenium-manager`.

---

## 🧪 Ejecutar las pruebas

### Correr toda la suite

```bash
pytest
```

### Correr un archivo específico

```bash
pytest tests/test_login.py
pytest tests/test_carrito.py
```

### Con salida detallada

```bash
pytest -v
```

### Con reporte de cobertura

```bash
pytest --cov=. --cov-report=term-missing
```

### Detener al primer fallo

```bash
pytest -x
```

---

## 📝 Casos de prueba

| Test | Descripción |
|---|---|
| `test_login` | Verifica que el login con credenciales válidas redirige al inventario y muestra el título "Products" |
| `test_catalogo_productos` | Valida que el catálogo carga al menos un producto y que el primero es "Sauce Labs Backpack" |
| `test_agregar_al_carrito` | Agrega el primer producto al carrito, verifica el contador (badge) y que el producto aparece correctamente en el carrito |

### Credenciales de prueba utilizadas

| Campo | Valor |
|---|---|
| Usuario | `standard_user` |
| Contraseña | `secret_sauce` |

---

## 📁 Estructura del proyecto

```
tu-repositorio/
├── tests/
│   └── test_flujos.py         # Casos de prueba E2E
├── utils/
│   └── helpers.py             # Función auxiliar login()
├── conftest.py                # Fixture del driver de Selenium
├── requirements.txt           # Dependencias del proyecto
└── README.md
```

---

## 📄 Licencia

Este proyecto está bajo la licencia [MIT](LICENSE).
