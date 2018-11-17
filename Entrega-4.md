## Issues tratados en la presente iteración

El desafío en esta iteración es encontrar un diseño para la pantalla de  pedidos de calle lo suficientemente completo como para que el usuario pueda ir viendo que carga y además presentarle la información pre cargada para que ocupe el menor tiempo posible en realizar el alta ya que su actividad se realiza en la calle y va a estar llevando a cabo otras tareas en simultáneo. 
La planilla que utilizan actualmente es la siguiente:

![planilla](https://github.com/marivgil/VSApp/blob/master/Docs%20del%20cliente/pedido_calle.JPG)

La funcionalidad sufrió muchas modificaciones a lo largo del último mes, siendo estas versiones algunas de ellas:

![otraVersion](https://github.com/marivgil/VSApp/blob/master/Versiones%20varias/pedido_calle_v1.png)


![otraVersion](https://github.com/marivgil/VSApp/blob/master/Versiones%20varias/pedido_calle_v2.png)


![otraVersion](https://github.com/marivgil/VSApp/blob/master/Versiones%20varias/pedido_calle_v3.png)


![otraVersion](https://github.com/marivgil/VSApp/blob/master/Versiones%20varias/pedido_calle_v4.jpeg)

Finalmente se tomaron las siguientes decisiones:

- Que el usuario deba seleccionar primero el género, pensando en que si se encuentra con una mujer, por ejemplo, y se pone a cargar pedidos de prendas para ella, solo con seleccionar "Mujer" en la primera carga, queda seteado este género hasta que se desee cambiarlo. Esto evita que se deba ingresar la opción cada vez-

- Que el usuario ingrese el talle por teclado. Buscando nuevamente la menor cantidad de clics, se decidió no utilizar en este caso información precargada, no solo por la dificultad de incluir todas las opciones posibles en una única operación sino que se busca evitar el scroll constante, perdiendo tiempo y tal vez, la paciencia del usuario.

- Se agrega la opción de "Otros" para poder cargar algún otro insumo que no se encuentre pre cargado en las opciones de prendas.

- Al finalizar se presenta un informe completo de todo lo cargado para que finalmente sea cerrado el pedido y persistidos los datos.

- Se utilizan tipos de fuentes grandes ya que la actividad es de noche y caminando por la calle

- Se intentó hacer que la interfaz sea lo más amena posible ya que el grupo de usuarios que van a utilizar esta funcionalidad podría o no estar familiarizado con el manejo de este tipo de herramientas informáticas.

## Diagrama de casos de uso
![Diagrama de casos de uso](https://github.com/marivgil/VSApp/blob/master/Diagramas/Casos%20de%20uso%20VS%20-%20Entrega%204.png)

## Modelo de Datos
![Modelo de Datos](https://github.com/marivgil/VSApp/blob/master/Diagramas/Modelo%20de%20Datos%20-%20Entrega%204.png)