# Next Code Barbería — Panel administrativo

## Abrir
Extrae el ZIP y abre `startbootstrap-sb-admin-2-gh-pages/index.html` con Live Server. Mantén las carpetas `css`, `js`, `vendor` e `img` dentro de la carpeta del proyecto.

## Navegación directa
- `index.html`: panel principal conservado.
- `citas.html`: registrar, buscar, editar/actualizar y cancelar citas.
- `servicios.html`: catálogo de servicios y productos, alta y eliminación.
- `barberos.html`: equipo, datos de contacto, horarios y alta/eliminación.
- `clientes.html`: perfiles con historial demostrativo de citas y compras.
- `horario.html`: apertura y cierre por día de la semana.

Los enlaces del menú son directos, sin los dropdowns de Administración, Gestión y Páginas. Los archivos genéricos de esos menús fueron retirados.

## Nota importante
Las páginas nuevas tienen datos de ejemplo y funciones que operan en el navegador; no persisten tras recargar y no están conectadas a Django/MongoDB. Para producción, valida permisos y conecta los formularios con tus vistas y modelos. Los archivos de inicio de sesión/registro/recuperación y 404 se conservan como páginas auxiliares.
