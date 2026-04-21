# Gestion Info

Sistema CRUD en consola para gestionar usuarios con persistencia en JSON.

## Caracteristicas

- Crear, listar, actualizar y eliminar usuarios.
- Persistencia de datos en `data/records.json`.
- Validaciones de `id`, `nombre` y `email`.
- Vista tabular con `pandas`.
- Menu interactivo en consola.
- Pruebas basicas incluidas.

## Requisitos

- Python 3.10 o superior
- Dependencias del archivo `requirements.txt`

## Instalacion

```bash
pip install -r requirements.txt
```

## Ejecucion

Desde la carpeta `gestion-info`:

```bash
python src/main.py
```

## Pruebas

```bash
python -m unittest test.tests
```
