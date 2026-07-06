# 📋 Gestión Info

Sistema CRUD desarrollado en **Python** para la gestión de usuarios desde la consola, con persistencia de datos en formato **JSON** y visualización de la información mediante **Pandas**.

Este proyecto fue realizado como práctica para reforzar conceptos fundamentales de Python, organización de proyectos y manejo de archivos.

---

## 🚀 Características

- ✅ Crear usuarios.
- 📄 Listar todos los usuarios.
- ✏️ Actualizar información de un usuario.
- 🗑️ Eliminar usuarios.
- 🔍 Buscar usuarios por nombre.
- 💾 Persistencia de datos utilizando archivos JSON.
- 📊 Visualización de datos mediante DataFrames de Pandas.
- ✔️ Validación de datos antes de almacenarlos.
- 🧪 Pruebas unitarias incluidas.

---

## 🛠️ Tecnologías utilizadas

- Python 3.10+
- Pandas
- JSON
- unittest

---

## 📁 Estructura del proyecto

```text
Repaso-Python/
│
├── data/
│   └── records.json          # Base de datos en formato JSON
│
├── src/
│   ├── main.py               # Punto de entrada
│   ├── menu.py               # Menú interactivo
│   ├── service.py            # Lógica del CRUD
│   ├── file.py               # Lectura y escritura del JSON
│   ├── integration.py        # Integración con Pandas
│   └── validate.py           # Validaciones de datos
│
├── test/
│   ├── __init__.py
│   └── tests.py              # Pruebas unitarias
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Requisitos

Antes de ejecutar el proyecto asegúrate de tener instalado:

- Python 3.10 o superior
- pip

Puedes verificar tu versión con:

```bash
python --version
```

---

## 📥 Instalación

Clona el repositorio:

```bash
git clone https://github.com/Emanuel-24/Repaso-Python.git
```

Ingresa a la carpeta del proyecto:

```bash
cd Repaso-Python
```

Instala las dependencias:

```bash
pip install -r requirements.txt
```

---

## ▶️ Ejecución

Desde la carpeta principal ejecuta:

```bash
python src/main.py
```

Al iniciar aparecerá un menú interactivo similar al siguiente:

```text
=== MENU PRINCIPAL ===

1. Crear usuario
2. Listar usuarios
3. Actualizar usuario
4. Eliminar usuario
5. Buscar usuario por nombre
6. Salir
```

---

## 💾 Persistencia de datos

Toda la información se almacena automáticamente en:

```text
data/records.json
```

No es necesario utilizar una base de datos externa.

---

## ✔️ Validaciones implementadas

El sistema verifica que:

- El ID sea un número entero.
- No existan IDs duplicados.
- El nombre sea válido.
- El correo electrónico tenga un formato correcto.
- No existan correos electrónicos repetidos.

En caso de error se muestran mensajes descriptivos sin detener la aplicación.

---

## 📊 Visualización de datos

Los usuarios se muestran utilizando **Pandas**, lo que permite presentar la información de manera organizada en formato tabular.

Ejemplo:

```text
 id   nombre           email
 1    Juan Pérez       juan@email.com
 2    María López      maria@email.com
```

---

## 🧪 Ejecutar pruebas

Para ejecutar las pruebas unitarias:

```bash
python -m unittest test.tests
```

---

## 📚 Conceptos de Python aplicados

Durante el desarrollo del proyecto se implementaron conceptos como:

- Variables
- Funciones
- Módulos
- Organización de proyectos
- Tipado con Type Hints
- `*args`
- `**kwargs`
- Manejo de excepciones
- Comprensión de listas
- Manipulación de archivos JSON
- Programación modular
- Persistencia de datos
- Validación de información
- Pruebas unitarias
- Integración con bibliotecas externas (Pandas)

---

## 🎯 Objetivo del proyecto

Este proyecto tiene como finalidad practicar el desarrollo de aplicaciones CRUD en Python siguiendo una estructura modular, aplicando buenas prácticas de programación y separación de responsabilidades.

---

## 👨‍💻 Autor

**Emanuel Lara**

GitHub:
https://github.com/Emanuel-24

---

## 📄 Licencia

Este proyecto se encuentra disponible con fines educativos y de aprendizaje.
