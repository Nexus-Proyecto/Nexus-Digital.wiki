## Historias de Usuario

En esta sección se presentan las historias de usuario del proyecto Nexus Digital, elaboradas a partir de los requerimientos funcionales definidos para el sistema. Se adjunta link de US con: ID, título, historia completa, criterios de aceptación, prioridad y estimación en story points.




[Historias de Usuario](https://docs.google.com/spreadsheets/d/1T1rxQKX3y8JrRFF_o8DLHEWEdfMxHyzJ/edit?gid=1746160461#gid=1746160461)


### US 01 - Registro de usuario:
Como visitante, 
quiero registrarme en la plataforma para crear una cuenta y acceder a las funcionalidades del sistema.


#### Criterios de aceptación
**CA- 01** Registro exitoso dado que el usuario se encuentra en el formulario de registro cuando completa todos los campos obligatorios con datos válidos entonces el sistema registra la cuenta correctamente y permite iniciar sesión.

**CA- 02** Campos obligatorios incompletos dado que el usuario accede al formulario de registro cuando intenta registrarse dejando campos obligatorios vacíos entonces el sistema muestra mensajes de validación y no permite completar el registro.

**CA- 03** Correo ya registrado dado que el usuario intenta registrarse con un correo existente cuando envía el formulario de registro entonces el sistema informa que el correo ya está registrado y bloquea el registro duplicado.
 

***


### US 02 - Inicio de sesión:
Como usuario registrado, 
quiero iniciar sesión con mi correo electrónico y contraseña para acceder a mi cuenta de forma segura.


#### Criterios de aceptación
**CA- 01** Inicio de sesión exitoso dado que el usuario posee una cuenta registrada cuando ingresa correctamente su correo y contraseña entonces el sistema permite el acceso a su cuenta.

**CA-02** Credenciales incorrectas: dado que el usuario se encuentra en el formulario de inicio de sesión cuando ingresa credenciales inválidas entonces el sistema muestra un mensaje de error y deniega el acceso.

**CA- 03** Usuario no registrado dado que el usuario no posee una cuenta registrada cuando intenta iniciar sesión entonces el sistema informa que el usuario no existe y recomienda registrarse.


***


### US 03 - Gestión de productos

Como vendedor, quiero crear, editar y eliminar productos, para administrar las publicaciones dentro de la plataforma.

#### Criterios de aceptación
**CA- 01** Creación de producto dado que el vendedor accede al formulario de publicación cuando completa nombre, descripción, precio y stock del producto entonces el sistema registra el producto y lo publica correctamente.

**CA- 02** Edición de producto dado que el vendedor posee productos publicados cuando modifica la información de un producto existente entonces el sistema actualiza los datos correctamente.

**CA- 03** Eliminación de producto dado que el vendedor posee productos publicados cuando selecciona la opción eliminar producto entonces el sistema elimina la publicación correctamente.


***

### US 04 - Búsqueda de productos

Como comprador, quiero buscar productos por nombre y aplicar filtros, para encontrar productos de manera rápida y organizada.

#### Criterios de aceptación
**CA- 01** Búsqueda por nombre dado que el comprador accede al catálogo de productos cuando ingresa el nombre de un producto en el buscador entonces el sistema muestra resultados coincidentes.

**CA- 02** Filtrado por palabra clave dado que el comprador visualiza productos disponibles cuando aplica un filtro por palabra clave entonces el sistema muestra únicamente productos con esa palabra.


***


### US 05 - Gestión del carrito

Como comprador, quiero agregar productos al carrito y modificar sus cantidades, para gestionar mi compra antes de confirmarla.

#### Criterios de aceptación
**CA- 01** Agregar productos al carrito dado el comprador visualiza un producto disponible cuando selecciona la opción agregar al carrito entonces el sistema agrega el producto correctamente.

**CA- 02** Modificar cantidad de productos dado que el comprador tiene productos agregados en el carrito cuando modifica la cantidad de un producto entonces el sistema actualiza automáticamente el subtotal y total de la compra.

**CA- 03** Eliminar producto del carrito dado que el comprador posee productos en el carrito
 cuando selecciona la opción de eliminar entonces el sistema elimina elimina producto y actualiza el total del carrito.


***

### US 06 - Confirmación de compra

Como comprador, quiero confirmar la compra de los productos seleccionados, para generar una orden de compra correctamente.

#### Criterios de aceptación
**CA- 01** Confirmar compra correctamente dado que el comprador tiene productos cargados en el carrito
 cuando confirma la compra entonces el sistema genera una orden de compra y registra la operación.

**CA- 02** Visualizar resumen antes de confirmar dado que el comprador accede al proceso de compra cuando revisa el resumen del pedido
 entonces el sistema muestra productos, cantidades y total final antes de confirmar.

**CA- 03** Actualización de stock dado que la compra fue realizada exitosamente cuando el sistema procesa la orden entonces el stock de los productos comprados se actualiza automáticamente.


***

### US 07 - Historial de compras

Como usuario, quiero visualizar mi historial de compras, para consultar las operaciones realizadas anteriormente.

#### Criterios de aceptación
**CA- 01** Visualizar historial de compras dado que el usuario inició sesión en la plataforma
 cuando accede a la sección “Historial de compras” entonces el sistema muestra todas las compras realizadas anteriormente.

**CA- 02** Visualizar detalle de compras dado que el usuario consulta una compra realizada cuando selecciona una orden específica
 entonces el sistema muestra fecha, productos comprados y total de la operación.


***

### US 08 - Visualización de productos

Como comprador, quiero visualizar el detalle de un producto, para conocer sus características antes de comprar.

#### Criterios de aceptación
**CA- 01** Ver detalle de producto dado que el comprador navega por la plataforma cuando selecciona un producto entonces el sistema muestra nombre, descripción, precio y disponibilidad.

**CA- 02** Mostrar disponibilidad de stock dado que el comprador accede al detalle de un producto cuando consulta la información disponible
 entonces el sistema muestra el stock actualizado del producto.

**CA- 03** Producto sin stock dado que un producto no posee stock disponible cuando el comprador visualiza el detalle entonces el sistema informa que el producto se encuentra agotado.


***

### US 09 - Resumen del carrito

Como comprador, quiero visualizar el resumen del carrito antes de finalizar la compra, para verificar el total y los productos seleccionados.

#### Criterios de aceptación
**CA- 01** Visualizar resumen de compra dado que el comprador tiene productos agregados al carrito cuando accede al resumen del carrito entonces el sistema muestra listado de productos, cantidades y subtotal.

**CA- 02** Cálculo automático del total dado que existen productos cargados en el carrito cuando el comprador modifica cantidades o elimina productos entonces el sistema recalcula automáticamente el total de la compra.

**CA- 03** Continuar o cancelar compra dado que el comprador visualiza el resumen del carrito cuando decide continuar o cancelar la compra
 entonces el sistema permite avanzar al proceso de pago o regresar a la tienda.
***
