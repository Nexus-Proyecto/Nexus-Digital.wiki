## Historias de Usuario

En esta sección se presentan las historias de usuario del proyecto Nexus Digital, elaboradas a partir de los requerimientos funcionales definidos para el sistema.



[Historias de Usuario](https://docs.google.com/spreadsheets/d/1T1rxQKX3y8JrRFF_o8DLHEWEdfMxHyzJ/edit?gid=1746160461#gid=1746160461)


### US 01 - Registro de usuario:
Como visitante, 
quiero registrarme en la plataforma para crear una cuenta y acceder a las funcionalidades del sistema.


#### Criterios de aceptación
- Registro exitoso dado que el usuario se encuentra en el formulario de registro cuando completa todos los campos obligatorios con datos válidos entonces el sistema registra la cuenta correctamente y permite iniciar sesión.
- Campos obligatorios incompletos dado que el usuario accede al formulario de registro cuando intenta registrarse dejando campos obligatorios vacíos entonces el sistema muestra mensajes de validación y no permite completar el registro.
- Correo ya registrado dado que el usuario intenta registrarse con un correo existente cuando envía el formulario de registro entonces el sistema informa que el correo ya está registrado y bloquea el registro duplicado.
 


### US 02 - Inicio de sesión:
Como usuario registrado, 
quiero iniciar sesión con mi correo electrónico y contraseña para acceder a mi cuenta de forma segura.


#### Criterios de aceptación
- El usuario puede ingresar email y contraseña.
- El sistema valida credenciales.
- El sistema permite el acceso correctamente
- El sistema muestra errores ante datos inválidos.


### US 03 - Gestión de productos

Como vendedor, quiero crear, editar y eliminar productos, para administrar las publicaciones dentro de la plataforma.

#### Criterios de aceptación
- El usuario puede cargar nombre, descripción, precio y stock.
- El sistema permite editar productos.
- El sistema permite eliminar productos publicados.
- Los cambios realizados se reflejan correctamente en la plataforma.


### US 04 - Búsqueda de productos

Como comprador, quiero buscar productos por nombre y aplicar filtros, para encontrar productos de manera rápida y organizada.

#### Criterios de aceptación
- El usuario puede buscar productos por nombre.
- El sistema permite filtrar por categoría.
- El sistema permite filtrar por rango de precios.
- La búsqueda muestra resultados que coinciden.


### US 05 - Gestión del carrito

Como comprador, quiero agregar productos al carrito y modificar sus cantidades, para gestionar mi compra antes de confirmarla.

#### Criterios de aceptación
- El usuario puede agregar productos al carrito.
- El sistema permite modificar cantidades.
- El sistema permite eliminar productos del carrito.
- El carrito actualiza automáticamente el subtotal y total.


### US 06 - Confirmación de compra

Como comprador, quiero confirmar la compra de los productos seleccionados, para generar una orden de compra correctamente.

#### Criterios de aceptación
- El sistema genera una orden de compra.
- El usuario puede visualizar el resumen antes de confirmar.
- El sistema registra la compra realizada.
- El sistema descuenta el stock correspondiente???


### US 07 - Historial de compras

Como usuario, quiero visualizar mi historial de compras, para consultar las operaciones realizadas anteriormente.

#### Criterios de aceptación
- El usuario puede acceder al historial de compras.
- El sistema muestra fecha, productos y total de cada compra.
- El historial se ordena cronológicamente????


### US 08 - Visualización de productos

Como comprador, quiero visualizar el detalle de un producto, para conocer sus características antes de comprar.

#### Criterios de aceptación
- El sistema muestra descripción del producto.
- El sistema muestra precio y disponibilidad.
- El sistema muestra información actualizada del stock???


### US 09 - Resumen del carrito

Como comprador, quiero visualizar el resumen del carrito antes de finalizar la compra, para verificar el total y los productos seleccionados.

#### Criterios de aceptación
- El sistema muestra listado de productos agregados.
- El sistema muestra cantidades seleccionadas.
- El sistema calcula el total de la compra.
- El usuario puede continuar o cancelar la compra.