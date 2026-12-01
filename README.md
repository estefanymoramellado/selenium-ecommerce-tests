# Selenium E-commerce Tests

Suite de pruebas automatizadas **end-to-end (E2E)** para un sitio de e-commerce, desarrollada con **Selenium** y **pytest** en Python. Las pruebas automatizan los flujos principales de una tienda online —inicio de sesión, navegación de productos, carrito y checkout— cubriendo tanto casos exitosos como casos de error.

El sitio bajo prueba es [SauceDemo](https://www.saucedemo.com/), una aplicación de e-commerce diseñada específicamente para la práctica de automatización de pruebas.

---

## Tecnologías

- **Python 3** — lenguaje principal
- **Selenium** — automatización del navegador
- **pytest** — framework de ejecución de pruebas
- **Microsoft Edge** — navegador utilizado

---

## Estructura del proyecto

````
selenium-ecommerce-tests/
├── test_login.py        # Smoke test de acceso al sitio
├── test_saucedemo.py    # Suite E2E: login, inventario, carrito y checkout
└── README.md
````

---

## Pruebas implementadas

La suite cubre **7 pruebas**, combinando casos positivos y negativos:

### Smoke test (`test_login.py`)

1. **Apertura del sitio** — verifica que la aplicación carga correctamente y que la página de login está disponible antes de ejecutar el resto de la suite.

### Suite E2E (`test_saucedemo.py`)

2. **Login exitoso** — verifica que con credenciales válidas el usuario accede al inventario.
3. **Login con contraseña incorrecta** — caso negativo: verifica que aparece un mensaje de error y no se accede al inventario.
4. **Login con contraseña vacía** — caso negativo: verifica el manejo de un campo obligatorio vacío.
5. **Inventario muestra productos** — verifica que tras iniciar sesión se cargan productos en la página.
6. **Agregar producto al carrito** — verifica que al agregar un producto el contador del carrito se actualiza.
7. **Checkout completo** — automatiza el flujo de compra de punta a punta: login, agregar producto, ir al carrito, completar el formulario de datos y confirmar el pedido.

---

## Buenas prácticas aplicadas

- **Esperas explícitas** (`WebDriverWait` + `expected_conditions`) en lugar de pausas fijas, para pruebas más robustas y eficientes.
- **Fixture de pytest** para la gestión del navegador: abre el navegador antes de cada prueba y lo cierra al finalizar automáticamente.
- **Función de login reutilizable** parametrizada (`login(driver, usuario, password)`), que evita duplicación de código y permite probar distintos escenarios con la misma función.
- **Cobertura de casos positivos y negativos**, validando tanto el comportamiento esperado como el manejo de errores.

---

## Instalación y ejecución

### Requisitos previos
- Python 3 instalado
- Microsoft Edge instalado

### Pasos

1. **Clonar el repositorio**
````bash
   git clone https://github.com/estefanymoramellado/selenium-ecommerce-tests.git
   cd selenium-ecommerce-tests
````

2. **Crear y activar un entorno virtual**
````bash
   python -m venv venv
   venv\Scripts\activate      # Windows
   source venv/bin/activate   # Linux / macOS
````

3. **Instalar las dependencias**
````bash
   pip install selenium pytest
````

4. **Ejecutar las pruebas**
````bash
   pytest -v
````
   El parámetro `-v` muestra cada prueba con su resultado. Añade `-s` si quieres ver la salida en consola durante la ejecución.

---

## Resultado esperado

````
collected 7 items

test_login.py::test_abrir_saucedemo PASSED
test_saucedemo.py::test_login_exitoso PASSED
test_saucedemo.py::test_login_error PASSED
test_saucedemo.py::test_login_vacio PASSED
test_saucedemo.py::test_inventario_muestra_productos PASSED
test_saucedemo.py::test_agregar_producto_al_carrito PASSED
test_saucedemo.py::test_checkout_ok PASSED

7 passed
````

---

## Posibles mejoras futuras

- **Page Object Model (POM):** reorganizar el código separando la representación de cada página (selectores y acciones) de la lógica de las pruebas, para mejorar la mantenibilidad.
- **Ampliar la cobertura:** agregar más escenarios (ordenar productos, eliminar del carrito, validaciones adicionales del formulario).
- **Integración continua:** ejecutar la suite automáticamente con GitHub Actions en cada cambio.
- **Reportes:** generar reportes de ejecución de las pruebas.
````
````

**Sobre `requirements.txt`:** en el README pides `pip install selenium pytest` a mano. Sería mejor tener un `requirements.txt` en el repo (`pip freeze > requirements.txt`) y cambiar ese paso a `pip install -r requirements.txt`. Es un detalle pequeño, pero es la convención que un revisor técnico espera ver.

Sobre la sección "Mejoras futuras": déjala. Muchos la borran pensando que muestra debilidad. Muestra lo contrario — que sabes qué le falta a tu propio código, que es exactamente el criterio que se le pide a un QA.

---

## Próximos pasos accionables

1. Reemplaza el README y crea el `requirements.txt`.
2. Actualiza LinkedIn (cargo unificado + ISTQB + fechas Jul–Dic 2025).
3. Hero pill del portafolio: agrega Selenium; quita la columna "UX & Producto".
4. Avísame y arrancamos el **Paso 6: preparación de entrevistas**, empezando por cómo contar los 7 meses desde diciembre.