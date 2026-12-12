# SGC: Sistema de Gestión y Control

Prototipo **académico** para controlar inventarios e incidencias operativas de una cadena de distribución. Es un proyecto universitario: no tiene afiliación con ninguna empresa y todos los datos son de prueba.

## Qué incluye

- **Pedidos y clientes:** registro de pedidos con su detalle, pagos y órdenes de despacho.
- **Inventario:** stock por producto y órdenes de reabastecimiento.
- **Incidencias:** devoluciones y tickets de soporte.
- **Auditoría:** registro de acciones por usuario.
- **Roles:** grupos de seguridad (por ejemplo, Ejecutivo Comercial) con acceso según función.
- **Dashboard** de gestión con indicadores.

## Cómo se trabajó

Metodología **Scrum**. Rol: Scrum Master y diseño de sistemas y requisitos.

## Tecnología

Python, Django, base de datos relacional (SQLite en desarrollo).

## Cómo ejecutarlo

```bash
pip install django
python manage.py migrate
python seed.py          # carga datos de prueba y roles
python manage.py runserver
```

Variables opcionales: `DJANGO_SECRET_KEY` y `DJANGO_DEBUG` (`0` para desactivar el modo debug).
