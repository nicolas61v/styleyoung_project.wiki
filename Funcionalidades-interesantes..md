# Funcionalidades Interesantes

## Búsqueda en tiempo real con AJAX

Esta funcionalidad permite a los usuarios buscar productos de manera dinámica mientras escriben en el buscador. El sistema realiza un filtrado en los campos `nombre`, `marca`, `descripción`, `categoría`, `color` y `material`, devolviendo un máximo de 10 resultados en formato JSON. Mejora la experiencia del usuario al ofrecer sugerencias instantáneas sin recargar la página y devuelve datos útiles (id, nombre, marca, precio, categoría, color, stock y URL) para renderizar un listado de resultados en la interfaz.  
**Archivo:** `tienda/views.py` — **Línea de inicio:** 162

```python
def busqueda_ajax(request):
    """Vista AJAX para búsqueda de productos en tiempo real"""
    query = request.GET.get('q', '').strip()
    
    if len(query) < 2:
        return JsonResponse({'productos': [], 'count': 0})
    
    productos = Producto.objects.filter(
        Q(nombre__icontains=query) |
        Q(marca__icontains=query) |
        Q(descripcion__icontains=query) |
        Q(categoria__nombre__icontains=query) |
        Q(color__icontains=query) |
        Q(material__icontains=query)
    ).distinct()[:10]  # Limitar a 10 resultados
    
    productos_data = []
    for producto in productos:
        productos_data.append({
            'id': producto.id,
            'nombre': producto.nombre,
            'marca': producto.marca,
            'precio': str(producto.precio),
            'categoria': producto.categoria.nombre,
            'color': producto.color,
            'stock_total': producto.stock_total(),
            'url': f'/producto/{producto.id}/',
        })
    
    return JsonResponse({
        'productos': productos_data,
        'count': len(productos_data),
        'query': query
    })
```

## Top 3 productos más vendidos (Dashboard administrador)

En el panel de administrador se monta un dashboard con estadísticas clave: totales (productos, pedidos, categorías), productos con stock bajo, ventas del mes y, entre otros, un ranking dinámico de los tres productos más vendidos. Ese top se obtiene a través del método del modelo `Producto.get_top_vendidos(limit=3)`, lo que facilita identificar los productos con mayor rotación para decisiones de inventario y marketing.  
**Archivo:** `tienda/views.py` — **Línea de inicio:** 207

```python
@user_passes_test(es_admin)
def admin_dashboard(request):
    """Dashboard principal para administradores"""
    from django.db.models import Sum
    from django.utils import timezone
    from datetime import timedelta
    
    # Estadísticas básicas
    total_productos = Producto.objects.count()
    total_pedidos = Pedido.objects.count()
    total_categorias = Categoria.objects.count()
    
    # Productos con stock bajo (menos de 5 unidades)
    productos_stock_bajo = Producto.objects.filter(
        talla__stock__lt=5
    ).distinct().count()
    
    # Top 3 productos más vendidos (dinámico)
    top_productos = Producto.get_top_vendidos(limit=3)
    
    # Pedidos recientes (últimos 5)
    pedidos_recientes = Pedido.objects.order_by('-fecha_pedido')[:5]
    
    # Ventas del mes actual
    primer_dia_mes = timezone.now().replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    ventas_mes = Pedido.objects.filter(
        fecha_pedido__gte=primer_dia_mes,
        estado='entregado'
    ).aggregate(Sum('total'))['total__sum'] or 0
    
    # Pedidos completados del mes
    pedidos_completados_mes = Pedido.objects.filter(
        fecha_pedido__gte=primer_dia_mes,
        estado='entregado'
    ).count()
    
    return render(request, 'admin/dashboard.html', {
        'total_productos': total_productos,
        'total_pedidos': total_pedidos,
        'total_categorias': total_categorias,
        'productos_stock_bajo': productos_stock_bajo,
        'top_productos': top_productos,
        'pedidos_recientes': pedidos_recientes,
        'ventas_mes': ventas_mes,
        'pedidos_completados_mes': pedidos_completados_mes,
    })
```

## Reportes y estadísticas avanzadas

La vista de reportes para administradores ofrece análisis más profundos: permite consultar el top 10 de productos más vendidos, calcular ventas por categoría y ejecutar una acción para actualizar manualmente los contadores de ventas de todos los productos. Estas capacidades facilitan auditorías y reportes periódicos sin tocar la lógica CRUD básica.  
**Archivo:** `tienda/views.py` — **Línea de inicio:** 291

```python
@user_passes_test(es_admin)
def admin_reportes(request):
    """Reportes y estadísticas para administradores"""
    from django.db.models import Sum, Count
    
    # Actualizar contadores si se solicita
    if request.GET.get('actualizar') == 'ventas':
        productos_actualizados = Producto.actualizar_todas_las_ventas()
        messages.success(request, f'Se actualizaron los contadores de {productos_actualizados} productos.')
    
    # Top productos más vendidos (completo)
    top_productos = Producto.objects.filter(total_vendidos__gt=0).order_by('-total_vendidos')[:10]
    
    # Estadísticas por categoría
    ventas_por_categoria = Categoria.objects.annotate(
        total_vendidos=Sum('producto__total_vendidos')
    ).order_by('-total_vendidos')
    
    productos = Producto.objects.all()
    
    return render(request, 'admin/reportes.html', {
        'productos': productos,
        'top_productos': top_productos,
        'ventas_por_categoria': ventas_por_categoria
    })
```

## Autenticación diferenciada para administradores

Además del inicio de sesión general, el sistema incluye un login específico para administradores. En esta vista, solo se permite el acceso a los usuarios con permisos de staff (`user.is_staff`). Si un usuario sin esos privilegios intenta iniciar sesión, se bloquea el acceso y se muestra un mensaje de error. Esta diferenciación añade una capa extra de seguridad en el manejo de la plataforma.  
**Archivo:** `usuarios/views.py` — **Línea de inicio:** 53

```python
def login_admin(request):
    """Vista específica para login de administradores"""
    form = LoginForm()
    
    if request.method == 'POST':
        form = LoginForm(request.POST)
        if form.is_valid():
            email = form.cleaned_data['email']
            password = form.cleaned_data['password']
            
            user = authenticate(request, username=email, password=password)
            if user is not None and user.is_staff:
                login(request, user)
                return redirect('/admin-panel/')
            else:
                messages.error(request, 'Acceso denegado. Solo administradores pueden acceder.')
    
    return render(request, 'auth/login_admin.html', {'form': form})
```
