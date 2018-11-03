## Issues tratados en la presente iteración

En la presente iteración se intentó refactorizar la pantalla de carga de pedidos de calle.
Para el backend, se crearon tablas de definición para los tipos de ropa y los talles de cada uno de estos. Luego, en el modelo, se cruzó la información mediante una matriz de tipo de “ropa X talle X género”. Por el momento es Mujer y Hombre aunque se sabe que además utilizan la diferenciación de "Nena" y "Nene".
A raíz de que el modelo comenzó a tener algo de lógica compleja, se agregó un pequeño test con la idea de que travis lo ejecute cada vez que se hace un push al repo para su control. 

Se crearon servicios rest que traigan esta info ya generada, se dividieron en un servicio para la ropa que se utiliza en la parte de arriba del cuerpo y otra para la de abajo ya que los tipos de talles son distintos. Por ejemplo, no existe un pantalón talle S o una remera talle 42. La idea es no generar en la grilla que ya es bastante voluminosa, opciones que no van a ser utilizadas nunca.

Además, se modificaron las tablas existentes para que todas utilizaran como PK un número secuencial y no un dato propio del registro. 

En cuanto al frontEnd, en el transcurso del desarrollo me di cuenta que son demasiadas opciones de “ropa X talle X genero” para mostrar, por más que este paginado. Entiendo que resultaría algo engorroso para el usuario tener que estar buscando la combinación que necesita entre tantas opciones pensando también en que seguramente esta pantalla en particular debe ser una de las más fáciles, rápidas y dinámicas a utilizar ya que la carga del pedido se realice en el momento de la actividad de recorrido o base en calle.
Se propone cambiar al diseño utilizando varios carruseles además  de agregar como feedback lo que se va cargando (lo cual se encontraba en la primer versión de la pantalla pero no en la perteneciente a esta entrega).

## Modelo de Datos
![Modelo de Datos](https://github.com/marivgil/VSApp/blob/master/Diagramas/Modelo%20de%20Datos%20-%20Entrega%203.png)