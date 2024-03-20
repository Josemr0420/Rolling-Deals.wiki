+---------------------+        +----------------------+       +--------------------------+       +------------------------+
|       Modelo        |        |        Vista         |       |        Controlador       |       |      Base de Datos      |
|---------------------|        |----------------------|       |--------------------------|       |------------------------|
| - Carritos Hot      |        | - Página de inicio   |       | - Gestión de rutas y     |       |    Tablas:              |
|   Wheels            |        | - Páginas de producto|       |   solicitudes HTTP       |       |    - Carritos Hot      |
| - Usuarios          | <----> | - Páginas de subasta | <---- | - Procesamiento de datos | <---- |    - Usuarios           |
| - Transacciones     |        | - Páginas de perfil  |       |   de usuarios            |       |    - Transacciones      |
| - Comentarios       |        | - Formularios        |       | - Interacción con el     |       |    - Comentarios        |
+---------------------+        | - Elementos de UI    |       |   modelo y la vista      |       +------------------------+
|      ^              |        |   ^                  |       |      ^                   |       |         ^                |
|      |              |        |   |                  |       |      |                   |       |         |                |
|      +--------------|--------|---+                  |       |      +-------------------|-------|---------|----------------+
|                     |        |                      |       |                          |       |         |                |
|      +--------------|------------------------------------|--------------------------|-------|---------|----------------+
|                     |        |                      |       |                          |       |         |                |
|                     |        +----------------------+       +--------------------------+       +------------------------+
