# Wiki del Proyecto: Reglas y Convenciones de Programación

Este documento establece las directrices de codificación para nuestro proyecto. El objetivo es asegurar que el código base se mantenga consistente, legible y mantenible. Todo el código existente ya sigue estas reglas, y cualquier contribución nueva debe adherirse a ellas.

## 1. Vistas y Lógica de Negocio

### 1.1. Las vistas para API/AJAX deben usar `JsonResponse`
Toda vista diseñada para ser consumida por JavaScript en el frontend debe devolver una respuesta en formato JSON. Se utilizará `JsonResponse` para encapsular los datos en un diccionario predecible.

**Cumplimiento en el código:** La función `busqueda_ajax` implementa este patrón, devolviendo un diccionario con claves como `productos`, `count` y `query`.

### 1.2. La lógica de negocio compleja se abstrae en los Modelos
Las vistas deben ser "delgadas" y delegar operaciones de datos complejas a los modelos o sus managers. Esto centraliza la lógica y hace que las vistas sean más fáciles de leer.

**Cumplimiento en el código:** En `admin_dashboard`, en lugar de construir la consulta para los productos más vendidos, simplemente se llama al método `Producto.get_top_vendidos(limit=3)`. De igual forma, la actualización de contadores se delega a `Producto.actualizar_todas_las_ventas()` en la vista `admin_reportes`.

### 1.3. Las vistas administrativas deben estar protegidas
El acceso a las vistas del panel de administración debe estar restringido a usuarios con permisos de administrador. Para esto, se utilizará el decorador `@user_passes_test` con una función que valide si el usuario es `is_staff`.

**Cumplimiento en el código:** Las vistas `admin_dashboard` y `admin_reportes` están correctamente protegidas con `@user_passes_test(es_admin)`.

### 1.4. Separar flujos de autenticación cuando sea necesario
Si existen roles con necesidades de acceso distintas (como clientes y administradores), se deben crear vistas de inicio de sesión separadas para manejar la autenticación y autorización de forma explícita.

**Cumplimiento en el código:** La función `login_admin` gestiona exclusivamente el acceso de administradores, verificando explícitamente que `user.is_staff` sea verdadero después de una autenticación exitosa.

## 2. Consultas a la Base de Datos (ORM de Django)

### 2.1. Utilizar `Q objects` para búsquedas con `OR`
Para construir consultas de filtrado que involucren múltiples campos con una condición `OR`, se deben emplear los objetos `Q`.

**Cumplimiento en el código:** La `busqueda_ajax` realiza un filtrado complejo a través de los campos `nombre`, `marca`, `descripcion`, etc., utilizando `Q(...) | Q(...)`.

### 2.2. Usar `aggregate` y `annotate` para cálculos
Para realizar cálculos estadísticos como sumas, promedios o conteos, se deben usar las funciones del ORM `aggregate()` y `annotate()`. Esto delega el procesamiento a la base de datos, lo cual es más eficiente.

**Cumplimiento en el código:** La vista `admin_dashboard` calcula las ventas del mes con `.aggregate(Sum('total'))`. La vista `admin_reportes` calcula las ventas por categoría usando `.annotate(total_vendidos=Sum(...))`.

### 2.3. Optimizar consultas para evitar resultados duplicados
Cuando una consulta que atraviesa relaciones (JOINs) pueda generar filas duplicadas, se debe usar `.distinct()` para asegurar que cada objeto aparezca solo una vez.

**Cumplimiento en el código:** La consulta en `busqueda_ajax` y la de `productos_stock_bajo` utilizan `.distinct()` para garantizar resultados únicos.

### 2.4. Limitar el número de resultados directamente en la consulta
Para paginación o para obtener un "top N" de resultados, la limitación debe hacerse a nivel de la base de datos usando slicing en el QuerySet (`[:N]`).

**Cumplimiento en el código:** Las consultas en `busqueda_ajax` (`[:10]`), `admin_dashboard` para `pedidos_recientes` (`[:5]`) y `admin_reportes` para `top_productos` (`[:10]`) aplican esta regla.

## 3. Calidad y Legibilidad del Código

### 3.1. Todas las funciones deben tener un `docstring`
Cada función o vista debe comenzar con un `docstring` (`"""..."""`) que explique de forma concisa su propósito.

**Cumplimiento en el código:** Todas las funciones proporcionadas (`busqueda_ajax`, `admin_dashboard`, `admin_reportes`, `login_admin`) tienen un `docstring` claro.

### 3.2. Usar comentarios para explicar la lógica clave
Se deben añadir comentarios en línea para aclarar decisiones importantes, el propósito de un bloque de código o para facilitar la lectura de la lógica.

**Cumplimiento en el código:** Se observan comentarios claros como `# Limitar a 10 resultados` o `# Estadísticas básicas` que organizan y explican el código en las vistas.

### 3.3. Estructurar el contexto de la plantilla de forma clara
Al renderizar una plantilla, el diccionario de contexto debe estar bien organizado, con claves descriptivas que sean fáciles de entender y usar en el template.

**Cumplimiento en el código:** El diccionario de contexto en `admin_dashboard` y `admin_reportes` utiliza nombres de variables claros y autoexplicativos (`total_productos`, `productos_stock_bajo`, `ventas_por_categoria`).