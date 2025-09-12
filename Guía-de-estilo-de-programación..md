# Guía de estilo de programación

Este documento presenta la **guía de estilo recomendada** para el proyecto. Su objetivo es promover un código más claro, legible y consistente entre todos los desarrolladores. No es obligatorio que todo el código existente la cumpla todavía, pero se recomienda aplicarla progresivamente en nuevas contribuciones y refactorizaciones.

## Principios generales
- El código debe ser **fácil de leer y mantener**.
- La **consistencia** es más importante que la preferencia personal.
- Mantener las funciones y vistas lo más **simples y cortas** posible.
- Documentar las funciones y vistas clave con **docstrings** que expliquen su propósito.

## Convenciones de nombres
- **Clases** → `CamelCase` (ejemplo: `ProductoView`).
- **Funciones y métodos** → `snake_case` (ejemplo: `get_top_vendidos`).
- **Variables** → `snake_case` (ejemplo: `precio_total`).
- **Constantes** → `MAYUSCULAS_CON_GUION_BAJO` (ejemplo: `MAX_ITEMS`).

## Formato del código
- Indentación de **4 espacios**, nunca usar tabuladores.
- Máximo **79 caracteres por línea**.
- Dejar **dos líneas en blanco** entre definiciones de clases y **una línea en blanco** entre funciones.
- Agrupar los imports en este orden:
  1. Librerías estándar de Python.
  2. Librerías de terceros.
  3. Módulos locales del proyecto.

Ejemplo:
```python
import os
from django.db import models
from .models import Producto
```

## Estilo en vistas y modelos
- En **vistas**, evitar lógica demasiado extensa; cuando sea necesario, separar en funciones auxiliares.
- En **modelos**, incluir un método `__str__` para que las instancias tengan una representación legible.
- Usar `docstrings` descriptivos en funciones y vistas, por ejemplo:
```python
def busqueda_ajax(request):
    """Realiza una búsqueda en tiempo real y retorna coincidencias en formato JSON."""
```

## Buenas prácticas recomendadas
- Escribir **comentarios claros y breves** solo cuando el código no sea evidente por sí mismo.
- Evitar duplicación de código creando **funciones reutilizables**.
- Manejar errores usando **excepciones específicas** en lugar de `except Exception`.
- Mantener los archivos organizados y evitar mezclar responsabilidades en una sola función.

---

> Esta guía sirve como referencia recomendada para futuros desarrolladores del proyecto. Aunque no todo el código actual la cumple, seguirla ayudará a mantener un estilo uniforme y a mejorar la calidad del software a medida que evolucione.
