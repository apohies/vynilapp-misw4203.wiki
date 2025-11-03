## Restrospectiva inception:

- [video](https://drive.google.com/file/d/1lSNC4OBAU6_zyT8pAB0v89u4jQTBpU-W/view?usp=sharing)

<img width="1301" height="768" alt="image" src="https://github.com/user-attachments/assets/f87684f9-092e-43e2-b752-4dfd61c43213" />


## Planeación:

|Sprint| Historias de usuario a desarrollar|
|------|-----------------------------------|
|Sprint 1|[HU01](https://github.com/apohies/vynilapp-misw4203/wiki/HU01-Consultar-cat%C3%A1logo-de-%C3%A1lbumes), [HU02](https://github.com/apohies/vynilapp-misw4203/wiki/HU02-Consultar-la-informaci%C3%B3n-detallada-de-un-%C3%A1lbum), [HU03](https://github.com/apohies/vynilapp-misw4203/wiki/HU03), [HU04](https://github.com/apohies/vynilapp-misw4203/wiki/HU04)           |

## Video de reunión semana 3.
[semana3](https://drive.google.com/file/d/1ZSkgEG4ZMy1yCN6DtniWJiDrmiH80902/view?usp=sharing)

## Bitácora de reunión semana 4.

|Colaborador|Estado|Compromisos|
|-----------|-------------|-----------|
|Stiven Cardona|Reporta que las tareas las empezó el día martes, consumiendo algunos de los contenidos de la clase e implementando el adapter el modelo de detalle de artistas, está teniendo dificultades con la realización de los tests de integración | Se compromete a solucionar los errores en los tests de integración|
|Miguel Ángel Moreno| Confirma que ya realizó la pantalla de listar álbumes y que tiene pendiente la implementación tanto de los test unitarios como de los e2e | Se compromete a realizar los test para el día sábado y coordinar con el Andrés para integrar su tarea a la relacionada con el detalle de los álbumes|
|Juan Manuel Domínguez| Ya empezó a implementar la tarea de listar artistas| Se compromete a terminar su tarea, coordinar con Stiven para integrarla a la vista de detalle de artistas|
|Andrés Gómez|A día martes ya reporta haber finalizado su tarea de detalles de álbumes| Se compromete a coordinar con Miguel y dejar una versión de tests base para que los demás puedan tomarlos como ejemplos para realizar los suyos |

Nota: Stiven Cardona Monsalve fue el encargado de diligenciar esta información tomando como referencia la sesión sincrónica que se tiene con el equipo el día miércoles, todos los integrantes del equipo se comprometieron a implementar las sugerencias que el monitor dejo en el documento de estrategia de pruebas.

## APK

- [Descarga el apk aca](https://github.com/apohies/vynilapp-misw4203/blob/main/app-debug.apk)

## Resultados de las pruebas

### Pruebas unitarias
Se desarrollan 68 pruebas unitarias para cubrir los elementos que implementan algún tipo de lógica de negocio (Repositories, ViewModels, Service Adapters). Las 68 pruebas se ejecutan correctamente y la evidencia se puede encontrar a continuación:
<img width="1775" height="598" alt="image" src="https://github.com/user-attachments/assets/4944e687-9f6a-423f-94c3-7d84a7561749"/>

La cobertura para los diferente paquetes es la siguiente:

1. Para la capa de modelo:
<img width="437" height="202" alt="image" src="https://github.com/user-attachments/assets/43fb4a08-a63f-4e93-acc5-ee919bd2a4eb" />

2. Para la capa ViewModel:
<img width="546" height="87" alt="image" src="https://github.com/user-attachments/assets/0e62aaf1-a67a-4b59-afe6-daa013186e5a" />

Las pruebas desarrolladas se pueden encontrar (https://github.com/apohies/vynilapp-misw4203/tree/main/app/src/test)[aquí].

### Pruebas E2E
Las pruebas end to end mencionadas en el documento se desarrollan correctamente y se ejecutan sin fallas. La evidencia de ejecución se puede encontrar a continuación:

<img width="1882" height="1062" alt="image" src="https://github.com/user-attachments/assets/db261e25-6caa-4293-a942-9a760e835ade" />

* Nota: En la imagen se puede ver el fallo de 1 única prueba, sin embargo tras re ejecutar la misma prueba múltiples veces no fue posible reproducir el error. Por este motivo se concluye que se trata de un escenario de prueba "flaky" que puede ser causado por desincronización. Esto será revisado en el siguiente sprint. A continuación se muestra la misma prueba pasando.
<img width="1855" height="903" alt="image" src="https://github.com/user-attachments/assets/a1763a7e-afb2-4202-89a0-efc79fdb96e7" />

Las pruebas e2e desarrolladas se pueden encontrar en el siguiente directorio:
https://github.com/apohies/vynilapp-misw4203/tree/main/app/src/androidTest/java/com/uniandes/vynilapp

### Pruebas manuales

Adicionalmente se realizaron validaciones manuales para validar el correcto funcionamiento de la aplicación. Al realizar estas validaciones se encontró un issue. Este se puede encontrar en el siguiente link: https://github.com/apohies/vynilapp-misw4203/issues/32

