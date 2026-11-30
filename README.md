# SGD SEFIN · Aplicación web

Portal web del Sistema Gestor de Datos (SGD) SEFIN. Se conecta a la API de Google Apps Script que administra el Google Sheet «base datos SEFIN».

- **Archivo único:** `index.html` (incluye estilos, código y el escudo).
- **API configurada:** al inicio del bloque `<script>`, en `CONFIG.API_URL`.
- **Versión:** 1.0.0

## Publicar en GitHub Pages

1. Inicie sesión en GitHub y pulse **New repository**.
   - Nombre sugerido: `sgd-sefin`
   - Visibilidad: la que corresponda (GitHub Pages en repositorios privados requiere un plan de pago).
2. En el repositorio, pulse **Add file → Upload files**, arrastre `index.html` y `README.md` y pulse **Commit changes**.
3. Vaya a **Settings → Pages**.
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` y carpeta `/ (root)` → **Save**
4. Espere uno o dos minutos. La dirección del portal aparecerá en esa misma página, con la forma `https://SU-USUARIO.github.io/sgd-sefin/`.

También puede abrir `index.html` directamente con doble clic en su computadora; funciona igual.

## Cambiar la dirección de la API

Si vuelve a implementar la API con **«Nueva implementación»**, la URL cambia. Para actualizarla:
1. Abra `index.html` en GitHub y pulse el lápiz (editar).
2. Busque `API_URL:` y reemplace la dirección.
3. Pulse **Commit changes**.

Para no tener que cambiarla, actualice la API con **Gestionar implementaciones → editar → Nueva versión**.

## Funciones

| Área | Descripción |
|---|---|
| Inicio de sesión | Usuario y contraseña de la hoja «usuarios». La sesión dura 6 horas y se cierra al cerrar el navegador. |
| Inicio | Indicadores (clientes activos, pedidos, saldo por cobrar, facturas vencidas, stock bajo), accesos rápidos y facturas con saldo. |
| Menú en acordeón | Cada módulo muestra sus operaciones según el rol: Listar, Agregar, Modificar, Eliminar. |
| Listados | Búsqueda, filtro por estado, orden por columna, paginación, ver detalle y exportación a CSV (hasta 500 registros). |
| Agregar / Modificar | Formularios generados a partir del esquema de la API, con listas desplegables para clientes, productos y proveedores. |
| Pedidos y compras | Documento con varias líneas; precio, costo y tasa de impuesto se toman del producto si se dejan vacíos. |
| Facturas | Basta con elegir el pedido; la API completa cliente, montos, vencimiento y número. |
| Eliminar | Confirmación con opción de eliminación definitiva o de marcar como inactivo/anulado. |
| Encabezado | Inicio, buscar, nuevo pedido, facturas, avisos (facturas con saldo), ayuda y cierre de sesión. |

**Roles:** Administrador = todas las operaciones y la gestión de usuarios. Asistente = listar, agregar y modificar.

## Pendientes antes del uso oficial

1. Confirmar con la SEFIN la autorización para usar el escudo nacional y los colores institucionales.
2. Verificar el número CAI de facturas contra el rango autorizado por el SAR.
3. Cambiar las contraseñas de prueba de la hoja «usuarios» por contraseñas seguras.
