# Diseño

A continuación, si describe brevemente cada uno de los elementos de diseño.

## Requisitos
Los requisitos se especificaron a través de historias de usuario. En total, se identificaron 19 historias de usuario, que cubren las funcionalidades de la aplicación tanto para clientes como para proveedores. Cabe mencionar que estas historias de usuario se especificaron suponiendo la existencia de un front-end hipotético, el cual no está incluido dentro del alcance del presente proyecto. La especificación de las historias de usuario se encuentra en el documento Bioway/Diseño/Requisitos/Historias de Usuario.pdf.

## Diseño de Componentes

### Componentes
Se dividió el sistema en los siguientes componentes:
- Microservicio Products: Servicio REST encargado de manejar los datos de los productos y todas las operaciones que los involucran, excepto la búsqueda.
- Servicio SOAP ProductSearch: Servicio SOAP que realiza la búsqueda de productos.
- Microservicio Customers: Servicio REST encargado de manejar los datos de los clientes y todas las operaciones que los involucran.
- Microservicio Purchases: Servicio REST encargado de manejar los datos de las compras realizadas y todas las operaciones que los involucran.
- Microservicio Carts: Servicio REST encargado de manejar los datos de los carritos de compra y todas las operaciones que los involucran.
- Microservicio Suppliers: Servicio REST encargado de manejar los datos de los proveedores y todas las operaciones que los involucran.
- Microservicio Identity: Servicio REST encargado de manejar la autenticación de los usuarios.
- Microservicio Payment: Servicio REST que simula el pago de una compra.
- API Gateway: Único punto de entrada o "fachada" del sistema. Recibe las solicitudes de los clientes y las delega a los diferentes microservicios.

Adicionalmente, se incluyó el componente EurekaServer para el descubrimiento de servicios.

Ubicación: Bioway/Diseño/Diagrama de Componentes/Diagrama de Componentes.png
![](https://github.com/MSCloud2130/Bioway/blob/d2bfff52e5d1e13cf916459a6632a73e05daa620/Dise%C3%B1o/Dise%C3%B1o%20de%20Componentes/Diagrama%20de%20Componentes.png)

### API
En la siguiente imagen se muestra un árbol que representa la jerarquía de la API (Bioway/Diseño/Diseño de Componentes/Arbol API.png). Adicionalmente, se puede consultar el documento Bioway/Diseño/Diseño de Componentes/API.pdf para conocer la descripción de cada endpoint.
![](https://github.com/MSCloud2130/Bioway/blob/main/Dise%C3%B1o/Dise%C3%B1o%20de%20Componentes/Arbol%20API.png?raw=true)

## Diagrama de Clases
Dado que el sistema está dividido en varios microservicios, se realizó un diagrama de clases separado para cada uno de ellos. Se buscó separar responsabilidades entre las clases y estas se agruparon en paquetes, con el objetivo de lograr alta cohesión. Las clases se agruparon en paquetes de acuerdo con siguiente criterio:
- Paquete service: Controladores REST/SOAP y clases necesarias para recibir solicitudes y enviar respuestas.
- Paquete business: Clases de lógica de negocio.
- Paquete persistence: Clases de los repositorios utilizados para manejar la persistencia.
- Paquete crosscutting: Clases transversales usadas por clases de todos los demás paquetes.
- Paquete entities: clases de entidades.
- Paquete exceptions: clases de excepciones.

### Diagrama de Clases de Microservicio Identity
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Microservicio Identity.PNG
![](https://github.com/MSCloud2130/Bioway/blob/79b355a32b5a0e5902eaa62783a8a61e9707f49b/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Microservicio%20Identity.PNG)

### Diagrama de Clases de Microservicio Products
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Microservicio Products.png
![](https://github.com/MSCloud2130/Bioway/blob/645444f5747e8de2d618276ca9864f82882a65b4/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Microservicio%20Products.png)

### Diagrama de Clases de Microservicio Suppliers
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Microservicio Suppliers.PNG
![](https://github.com/MSCloud2130/Bioway/blob/79b355a32b5a0e5902eaa62783a8a61e9707f49b/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Microservicio%20Suppliers.PNG)

### Diagrama de Clases de Microservicio Cart
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Microservicio Cart.png
![](https://github.com/MSCloud2130/Bioway/blob/cfe2d04858e85cc09affb02edc701d95430afb2e/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Mircoservicio%20Cart.png)

### Diagrama de Clases de Microservicio Customers
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Microservicio Customers.png
![](https://github.com/MSCloud2130/Bioway/blob/main/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Microservicio%20Customers.PNG)

### Diagrama de Clases de Microservicio Payments
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Microservicio Payments.png
![](https://github.com/MSCloud2130/Bioway/blob/main/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Microservicio%20Payments.PNG)

### Diagrama de Clases de Servicio SOAP ProductSearch
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Servicio-SOAP ProductSearch.png
![](https://github.com/MSCloud2130/Bioway/blob/7ecd379629b494904a975de391d55c877fbe1229/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Servicio-SOAP%20ProductSearch.png)

### Diagrama de Clases de Servicio Purchases
Ubicación: Bioway/Diseño/Diagramas de Clases/Diagrama de Clases Purchases.png
![](https://github.com/MSCloud2130/Bioway/blob/main/Dise%C3%B1o/Diagramas%20de%20Clases/Diagrama%20de%20Clases%20Microservicio%20Purchases.PNG)

### Diagrama de Clases de API Gateway
Ubicación: Bioway/Diseño/Diagramas de Clases/API Gateway Class Diagram.jpg
![](https://github.com/MSCloud2130/Bioway/blob/main/Dise%C3%B1o/Diagramas%20de%20Clases/API%20Gateway%20Class%20Diagram.jpg)

## Persistencia
Se decidió utilizar MongoDB para la persistencia del sistema. Dado que el sistema está dividido en múltiples microservicios, los datos se distribuyeron de tal manera que cada microservicio maneje sus propios datos, por lo tanto, cada microservicio opera sobre una base de datos diferente. Por cada colección de las bases de datos se elaboraron un JSON Schema y un archivo JSON de una entidad de ejemplo. Las bases de datos y las colecciones utilizadas son las siguientes:

### Base de datos identity_db
Base de datos de microservicio identity.

#### Colecciones
- identity - JSON Schema en Bioway/Diseño/Persistencia/identity/user_schema.json

### Base de datos products_db
Base de datos de microservicio products.

#### Colecciones
- product - JSON Schema en Bioway/Diseño/Persistencia/product/product_schema.json


### Base de datos suppliers_db
Base de datos de microservicio suppliers.

#### Colecciones
- suppliers - JSON Schema en Bioway/Diseño/Persistencia/supplier/supplier_schema.json

### Base de datos cart_db
Base de datos de microservicio cart.

#### Colecciones
- cart- JSON Schema en Bioway/Diseño/Persistencia/cart/cart_schema.json

### Base de datos products_soap_db
Base de datos de servicio SOAP ProductSearch.

#### Colecciones
- product - JSON Schema en Bioway/Diseño/Persistencia/ProductSearch/product_schema.json

### Base de datos customers
Base de datos de servicio customers.

#### Colecciones
- product - JSON Schema en Bioway/Diseño/Persistencia/customers/customer_schema.json

### Base de datos payments
Base de datos de servicio payments.

#### Colecciones
- product - JSON Schema en Bioway/Diseño/Persistencia/payments/payment_schema.json


### Base de datos purchases
Base de datos de servicio purchases.

#### Colecciones
- product - JSON Schema en Bioway/Diseño/Persistencia/purchases/purchase_schema.json

## Diagrama de Despliegue

Al tratarse de una arquitectura de microservicios, los microservicios que componen el sistema pueden desplegarse de forma independiente. A partir de esto, existe la posibilidad de desplegar cada servicio en un nodo diferente, como se muestra en el siguiente diagrama de despliegue. No obstante, las pruebas se realizaron inicialmente desplegando todos los servicios en el mismo nodo. Más adelante se planea realizar un despliegue utilizando contenedores y orquestación.

Ubicación: Bioway/Diseño/Diagrama de Despliegue/DiagramaDeDespliegue.png
![](https://github.com/MSCloud2130/Bioway/blob/23c4805fe8f4b032066a4b2fb74e6383b7defee0/Dise%C3%B1o/Diagrama%20de%20Despliegue/DiagramaDeDespliegue.png)