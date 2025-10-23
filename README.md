Propósito del proyecto: 

El objetivo de la siguiente pre-entrega de proyecto es aplicar los conocimientos adquiridos hasta la Clase 8 del curso, demostrando mi capacidad para automatizar flujos básicos del sitio https://www.saucedemo.com, utilizando Selenium WebDriver y Python poniendo en práctica lo aprendido sobre interacción con elementos web, estrategias de localización y validación de estados en la página.

Funcionalidades Automatizadas:

Login Automático con credenciales válidas.
Validación de acceso a la página de inventario.
Verificación de productos visibles y título de página.
Agregar un producto al carrito y validar el contador.
Navegar al carrito y comprobar el producto agregado.

Tecnologías utilizadas: 

Python como lenguaje principal.
Pytest para estructura de testing.
Selenium WebDriver para automatización del navegador.
WebDriver Manager para Manejo automático del driver.
Pytest-HTML para la generación de reportes HTML.
Git y GitHub para control de versiones y repositorios.

Estructura del proyecto:

pre-entrega-automation-testing-Samanta-Schleich/ │ ├── tests/ │ └── test_login.py │ └── test_inventory.py │ ├── utils.py #Funciones auxiliares y setup │ ├── report.html #Reporte generado por pytest │ ├── assets/ │ └── style.css │ ├── conftest.py │ ├── run_test.py #Argumentos para ejecutar pruebas: archivos + reporte HTML │ ├── README.md

Instalar dependencias:

pip install selenium
pip install pytest
pip install webdriver-manager
pip install pytest-html

Ejecutar todos los tests con reporte HTML:

pytest -v --html=reports/report.html --self-contained-html
Ejecutar un test específico:

pytest tests/test_inventory.py -v
Reporte de Resultados:

Al finalizar la ejecución, se genera un reporte HTML con el detalle de:

Casos ejecutados.
Resultados (passed/failed).
Tiempos de ejecución.
Capturas en caso de error (si corresponde).
Objetivo del Proyecto:

El propósito de esta automatización es:

Aplicar buenas prácticas en Selenium WebDriver.
Utilizar Pytest con una estructura modular.
Validar el comportamiento del sitio web desde la perspectiva del usuario.
Preparar el entorno para futuras automatizaciones avanzadas.

Autora: Samanta Schleich - Proyecto Automatización QA

pre-entrega-automation-testing-Samanta-Schleich/readme.md at main