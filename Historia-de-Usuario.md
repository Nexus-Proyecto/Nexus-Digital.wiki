## Historias de Usuario

En esta sección se presentan las historias de usuario del proyecto Nexus Digital, elaboradas a partir de los requerimientos funcionales definidos para el sistema.

Cada historia describe una necesidad del usuario, junto con sus criterios de aceptación, permitiendo organizar y planificar las funcionalidades del proyecto bajo una metodología ágil Scrum.

[Historias de Usuario](https://docs.google.com/spreadsheets/d/1T1rxQKX3y8JrRFF_o8DLHEWEdfMxHyzJ/edit?gid=1746160461#gid=1746160461)


### US 01 - Registro e inicio de sesión

Como usuario de la plataforma,  
quiero registrarme e iniciar sesión con mis credenciales,  
para acceder a las funcionalidades personalizadas del sistema.

#### Criterios de aceptación
- El usuario puede registrarse ingresando nombre, email y contraseña.
- El sistema valida que el email no esté registrado previamente.
- El usuario puede iniciar sesión con credenciales válidas.
- El sistema muestra mensajes de error ante datos incorrectos.


### US 02 - Gestión de productos

Como vendedor,  
quiero crear, editar y eliminar productos,  
para administrar las publicaciones dentro de la plataforma.

#### Criterios de aceptación
- El usuario puede cargar nombre, descripción, precio y stock.
- El sistema permite editar productos existentes.
- El sistema permite eliminar productos publicados.
- Los cambios realizados se reflejan correctamente en la plataforma.


### US 03 - Búsqueda de productos

Como comprador,  
quiero buscar productos por nombre y aplicar filtros,  
para encontrar productos de manera rápida y organizada.

#### Criterios de aceptación
- El usuario puede buscar productos por nombre.
- El sistema permite filtrar por categoría.
- El sistema permite filtrar por rango de precios.
- La búsqueda muestra resultados que coinciden.


### US 04 - Gestión del carrito

Como comprador,  
quiero agregar productos al carrito y modificar sus cantidades,  
para gestionar mi compra antes de confirmarla.

#### Criterios de aceptación
- El usuario puede agregar productos al carrito.
- El sistema permite modificar cantidades.
- El sistema permite eliminar productos del carrito.
- El carrito actualiza automáticamente el subtotal y total.


### US 05 - Confirmación de compra

Como comprador,  
quiero confirmar la compra de los productos seleccionados,  
para generar una orden de compra correctamente.

#### Criterios de aceptación
- El sistema genera una orden de compra.
- El usuario puede visualizar el resumen antes de confirmar.
- El sistema registra la compra realizada.
- El sistema descuenta el stock correspondiente???


### US 06 - Historial de compras

Como usuario,  
quiero visualizar mi historial de compras,  
para consultar las operaciones realizadas anteriormente.

#### Criterios de aceptación
- El usuario puede acceder al historial de compras.
- El sistema muestra fecha, productos y total de cada compra.
- El historial se ordena cronológicamente????


### US 07 - Visualización de productos

Como comprador,  
quiero visualizar el detalle de un producto,  
para conocer sus características antes de comprar.

#### Criterios de aceptación
- El sistema muestra descripción del producto.
- El sistema muestra precio y disponibilidad.
- El sistema muestra información actualizada del stock???


### US 08 - Resumen del carrito

Como comprador,  
quiero visualizar el resumen del carrito antes de finalizar la compra,  
para verificar el total y los productos seleccionados.

#### Criterios de aceptación
- El sistema muestra listado de productos agregados.
- El sistema muestra cantidades seleccionadas.
- El sistema calcula el total de la compra.
- El usuario puede continuar o cancelar la compra.