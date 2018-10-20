
## Issues solucionados para la presente iteración

En esta iteración no se agregaron nuevas funcionalidades, sino que se realizaron correcciones sobre lo ya construido.

Se agregaron validación en campos en los que permitía ingresarse valores en nulo. 

Se trato de llevar la aplicación a una paleta de colores visualmente homogénea y acorde a los tonos del logo de la fundación.

Se plantea un modelo más  robusto y sostenible en el tiempo, tratando de eliminar la necesidad en un futuro de tener que modificar código en el caso de querer realizar algún alta de actores como hospitales, recorridos, etc.

## Diagrama de Arquitectura

Cuando se levanta la pagina en el nvegador, se oberva el **load-supplies-hospitals-components.html**.
Luego de que el usuario hace clic en el botón **Agregar**, cargando  antes la info en los campos obligatorios, se ejecuta **addProduct** que se encuentra en el ts **LoadSuppliesHospitalsComponents**. Este llama a **addProduct** en el **HospitalService.ts** el cual arma la url para llamar a la api rest del backend. Le envía mediante un json la información que se desea guardar. 
Desde el back, toma el pedido **HospitalRest.java** el cual llama al servicio que lo que haces es darle la propiedad de transaccional a la llamada y solo resta llamar al repository que persiste los datos en la base.

![Diagrama de arquitectura](https://github.com/marivgil/VSApp/blob/master/Diagramas/Diagrama%20de%20Arquitectura%20-%20Entrega%202.png)

## Modelo de Datos
![Modelo de Datos](https://github.com/marivgil/VSApp/blob/master/Diagramas/Modelo%20de%20Datos%20-%20Entrega%202.png)