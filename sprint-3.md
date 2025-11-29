## Retrospectiva Sprint 2

[video](https://drive.google.com/file/d/1sAMapoU39eYvHbaDjjnVT0b46cGg82hB/view)
![Retro Mobiles](https://github.com/user-attachments/assets/7c16c3cc-0a66-41e9-8802-064d2d0303c5)

## Velocity Chart Sprint 2
<img width="1296" height="836" alt="image" src="https://github.com/user-attachments/assets/82bedff2-0d73-4a0c-8280-c07e9c6b0398" />

## BurnUp Chart Sprint 2
<img width="1257" height="615" alt="image" src="https://github.com/user-attachments/assets/f22b942b-4937-4baf-a97d-8be0fba466cc" />

## Video de reunión semana 7.

[semana7](https://drive.google.com/file/d/17CfDefSBkE9rHL4pY4pNaI4rpLAhRwTz/view)

## Bitácora reunión semana 8.

Esta bitácora corresponde a la sesión llevada a cabo el pasado miércoles 26 de noviembre

|Integrante|Reporte|Compromisos|
|----------|-------|-----------|
|Juan Manuel|Estuvo avanzando en la tarea de realizar las pruebas exploratorias, no presenta retrasos ni bloqueos| Se compromete a dejar el reporte listo para antes del sábado|
|Miguel Ángel|Se encuentra aún ejecutando la última HU que teníamos en el roadmap, no tiene bloqueos| Se compromete a dejarla implementada antes del sábado|
|Andrés Gómez|Andrés ya finalizó su tarea de implementar caché en algunos de los flujos|Se compromete a estar disponible para cualquier tarea extra que surja|
|Stiven Cardona|Se encuentra aún realizando los análisis de accesibilidad no tiene ningún bloqueo|Se compromete a agregar un análisis y corregir errores de accesibilidad para el sábado|

## APK

- [Descarga el apk aca](https://github.com/apohies/vynilapp-misw4203/app-debug.apk)

## Análisis de velocity
Durante los 2 sprints ya terminados, el equipo ha logrado mantener un velocity constante y se han podido entregar todas las historias de usuario a las que se ha comprometido. De acuerdo con esto, la decisión del equipo es mantener el velocity; sin embargo, de acuerdo con lo planeado por el equipo al inicio del proyecto, únicamente hay una historia pendiente para lograr el total de 9 que se deseaba realizar en un inicio. En base a esto, el equipo desarrollará esta única historia en el sprint 3.

## Resultados de pruebas

### Pruebas unitarias
Tras concluir el sprint, se ejecutan nuevamente las pruebas unitarias. En este caso se puede observar que el número de pruebas aumenta a 105 y todas se ejecutan correctamente, los resultados de la ejecución se pueden ver a continuación.

<img width="788" height="112" alt="image" src="https://github.com/user-attachments/assets/c21c6707-3e90-407d-b436-69cfc25606c8" />

Asímismo, la cobertura de las diferentes capas evolucionó de la siguiente forma:

#### Para la capa de modelo
<img width="501" height="247" alt="image" src="https://github.com/user-attachments/assets/c470fd62-6c19-4526-8a36-cc00d87b67cb" />

#### Para la capa de ViewModel
<img width="458" height="122" alt="image" src="https://github.com/user-attachments/assets/0ff1cd5a-0bed-4a6c-afa9-fadb5ef1ecd6" />

Las pruebas desarrolladas se pueden encontrar en la siguiente carpeta https://github.com/apohies/vynilapp-misw4203/tree/main/app/src/test

### Pruebas E2E
Después de realizar las pruebas de forma local, se encuentra que después de los cambios realizados durante el sprint hay 19 pruebas fallidas y 314 pruebas exitosas. Tras inspeccionar el funcionamiento de la app de forma manual no se encuentran errores. Por este motivo, se concluye que estas son pruebas flaky que no están reaccionando bien a la implementación del sistema de caching que se realizó durante el sprint. Se añade cómo deuda técnica la necesidad de corregir estas pruebas para reflejar el funcionamiento de la aplicación. La evidencia de ejecución de las pruebas se puede ver a continuación:

<img width="1917" height="596" alt="image" src="https://github.com/user-attachments/assets/72d099ac-a006-4903-bf85-db62b2a803af" />

### Profiling
Una vez finalizado el sprint se realizó el profiling correspondiente. Los resultados obtenidos fueron los siguientes:
<img width="1311" height="615" alt="image" src="https://github.com/user-attachments/assets/7356e12c-26c2-49a6-8dc1-f30c20f47ace" />
No se encuentra un uso elevado de la CPU, pues al recorrer las diferentes actividades el pico máximo de uso de CPU fue del 41% y fue por soló un instante, posteriormente, la aplicación retornó a un uso de CPU normal.

En cuánto a uso de memoria virtual, se observa que la app incrementa su uso a 280MB, es decir que con respecto al sprint anterior, el uso aumento en alrededor de 60MB. Sin embargo, este aumento es esperado considerando 2 factores principales: En primer lugar, ahora se realiza caching del listado de álbumes de forma local, lo cuál incrementará el uso de memoria. En segundo lugar, se incrementó la cantidad de datos utilizados en las pruebas en cuánto a álbumes, canciones y comentarios. En base a esto se concluye que el aumento es esperado mas no representa un aumento preocupante en cuánto a uso de memoria. La evidencia del perfilamiento se puede encontrar a continuación:
<img width="1820" height="321" alt="image" src="https://github.com/user-attachments/assets/3d85f698-b2e9-4eeb-97cf-97a10698c95e" />

Finalmente, al analizar el uso de memoria real, se observa que el consumo real es de 256MB,
<img width="1317" height="872" alt="image" src="https://github.com/user-attachments/assets/5ab19caa-0d51-4f7c-a7f6-4c192c694a69" />



### Pruebas aleatorias
|Id|Resultado|Semilla|Issues|Evidencia|
|--|---------|-------|------|---------|
|PA01|Éxitoso|1234||<img width="603" height="46" alt="image" src="https://github.com/user-attachments/assets/73061982-b126-4d45-a889-2f7fd7b9e164" />|
|PA02|Éxitoso|1111||<img width="598" height="47" alt="image" src="https://github.com/user-attachments/assets/ac1ebe38-5ddf-473a-bd05-f29569d42c19" />|
|PA03|Éxitoso|1010||<img width="617" height="48" alt="image" src="https://github.com/user-attachments/assets/8fd75dd5-bb01-4ddf-ab2b-86eaae0521ac" />|
|PA04|Éxitoso|1330||<img width="615" height="47" alt="image" src="https://github.com/user-attachments/assets/663c084a-0c19-40f4-a39e-3713ef7d8de9" />|
|PA05|Éxitoso|2222||<img width="612" height="55" alt="image" src="https://github.com/user-attachments/assets/50409477-cb2c-495f-8cc8-a950371520fd" />|
|PA06|Éxitoso|8080||<img width="628" height="65" alt="image" src="https://github.com/user-attachments/assets/25ecf2ca-c1c6-4ae3-ab1a-a05c28efb024" />|
|PA07|Éxitoso|8888||<img width="616" height="48" alt="image" src="https://github.com/user-attachments/assets/a903980f-4469-4ea3-a637-6da3f1b7f8b2" />|
|PA08|Éxitoso|5201||<img width="837" height="77" alt="image" src="https://github.com/user-attachments/assets/b4efe927-f58b-4400-a5b6-c8b513cecbc1" />|
|PA09|Éxitoso|5599||<img width="602" height="65" alt="image" src="https://github.com/user-attachments/assets/0a68e513-910a-4a83-a370-51d874c3b81f" />|
|PA10|Éxitoso|7831||<img width="600" height="43" alt="image" src="https://github.com/user-attachments/assets/68ab4500-60e5-4f86-b846-1d5d3aa9e7c9" />|
|PA11|Éxitoso|4444||<img width="213" height="30" alt="image" src="https://github.com/user-attachments/assets/234812fc-7e1b-49cd-a841-0013bd27652d" />|
|PA12|Éxitoso|4646||<img width="606" height="115" alt="image" src="https://github.com/user-attachments/assets/69d143c7-449f-438d-9792-d8b4db9eafcb" />|
|PA13|Éxitoso|7777||<img width="608" height="88" alt="image" src="https://github.com/user-attachments/assets/2b0184c2-06bc-43dc-a826-33d41667e64b" />|
|PA14|Éxitoso|1414||<img width="623" height="68" alt="image" src="https://github.com/user-attachments/assets/0272dad9-58e6-40b0-a127-681ac7d59752" />|
|PA15|Éxitoso|3281||<img width="472" height="52" alt="image" src="https://github.com/user-attachments/assets/2d281d9f-8a8a-4223-93ca-0781e19a20a6" />|
|PA16|Éxitoso|7111||<img width="607" height="56" alt="image" src="https://github.com/user-attachments/assets/df2efd7b-3e8c-4cb0-901e-773b91a668e7" />|
|PA17|Éxitoso|666||<img width="251" height="36" alt="image" src="https://github.com/user-attachments/assets/d89319be-7faf-4a97-929b-5650cbf6fdc8" />|
|PA18|Éxitoso|3558||<img width="607" height="48" alt="image" src="https://github.com/user-attachments/assets/bd519b29-e467-4ec2-9c96-589aa7ffafe3" />|
|PA19|Éxitoso|4242||<img width="617" height="46" alt="image" src="https://github.com/user-attachments/assets/3566d7d3-7cc1-4d90-a973-a8d103235030" />|
|PA20|Éxitoso|1515||<img width="625" height="52" alt="image" src="https://github.com/user-attachments/assets/6f6b7263-07ce-4f69-b65e-ce28b4fe9cf6" />|

Después de ejecutar las pruebas aleatorias no se encuentra ningún caso en el que se de lugar a un crash causado por eventos aleatorios. Únicamente se ven casos en los que puede fallar la inyección de algunos eventos debido a que la aplicación se encuentra en un estado de carga. En base a esto no se crea ningún issue y se concluye que las ejecuciones fueron exitosas.

## Pruebas de exploración sistemática
Para ejecutar las pruebas de exploración sistemática se utiliza la herramienta Robo de Google Firebase Cloud. Una vez ejecutada la prueba no se encontró ningún tipo de crash en al aplicación, los resultados se pueden ver a continuación.

<img width="797" height="160" alt="image" src="https://github.com/user-attachments/assets/590f4fa2-ced3-436d-b7ff-636a892a9aef" />

El árbol de exploración obtenido fue el siguiente
<img width="1130" height="891" alt="image" src="https://github.com/user-attachments/assets/a01011b8-a6b1-4a0b-b943-c781bd968157" />

En las métricas de rendimiento se puede ver que el uso de CPU en ningún momento superó el 16% y que el uso máximo de la memoria RAM fue de 245KB. Las gráficas obtenidas se pueden ver a continuación:
<img width="1427" height="553" alt="image" src="https://github.com/user-attachments/assets/5ed190d1-7ac3-4010-96d7-b8b19a7b7672" />

Finalmente, se encontraron 2 issues menores de accesibilidad. Estos se registran en Github correspondientemente.
<img width="1162" height="360" alt="image" src="https://github.com/user-attachments/assets/08c80603-52c2-41b5-9f58-c9e1c41fccb0" />

1. https://github.com/apohies/vynilapp-misw4203/issues/44
2. https://github.com/apohies/vynilapp-misw4203/issues/45

## Resultados del análisis de accesibilidad

**NOTA:** El análisis de accesibilidad, fue realizado con la aplicación Test de Accesibilidad de la Play Store recomendada en el codelab de la semana 7

|           Reportes                   |                        Screenshots                               |     PR Or Issue        |
|:-------------------------------------|:-----------------------------------------------------------------|:----------------|
| The following is a list of opportunities to improve the accessibility of Vynilapp. <br>Each item corresponds to an outlined area on the attached screenshot.<br><br><ul><li>Text contrast [115,1710][230,1752] Consider increasing this item's text foreground to background contrast ratio. The item's text contrast ratio is 3.95. This ratio is based on an estimated foreground color of #6C63FF and an estimated background color of #1A1A2E. Consider using colors that result in a contrast ratio greater than 4.50 for small text, or 3.00 for large text. This item may be obscured by other on-screen content. Consider manually testing this item's contrast.</li><li>Unexposed Text [169,117][847,243] Possible text detected: Find in albums. Ensure this item's accessibility label includes its visible text.</li><li>Unexposed Text[42,630][524,1208].Possible text detected: IAMERICA Ensure this item's accessibility label includes its visible text.</li><li>Unexposed Text [556,630][1038,1208].Possible text detected: a men and his music. Ensure this item's accessibility label includes its visible text.</li><li>Unexposed Text [556,630][1038,1208] Possible text detected: blodes Ensure this item's accessibility label includes its visible text.</li></ul>|<img width="1080" alt="screen1" src="https://github.com/user-attachments/assets/49941437-e908-49f5-aea5-1d8ce9c626d5" />|[PR-47](https://github.com/apohies/vynilapp-misw4203/pull/47)|
|No suggestions|<img width="1080" alt="screen2" src="https://github.com/user-attachments/assets/83cb05ef-3d60-418e-b54a-46fad42f032e" />|N/A|
|The following is a list of opportunities to improve the accessibility of Vynilapp. Each item corresponds to an outlined area on the attached screenshot.<br><br><ul><li>Item descriptions [913,873][1039,999]Multiple items have the same description.This clickable item's speakable text: "Song menu" is identical to that of 3 other item(s).</li><li>Item descriptions [74,273][389,588] Multiple items have the same description. This non-clickable item's speakable text: "Buscando América" is identical to that of 1 other item(s).</li></ul>|<img width="1080" alt="screen3" src="https://github.com/user-attachments/assets/a5c769ea-41d4-4980-bfea-1a072a30644f" />|[PR-48](https://github.com/apohies/vynilapp-misw4203/pull/48)|
|The following is a list of opportunities to improve the accessibility of Vynilapp. Each item corresponds to an outlined area on the attached screenshot.<br><br><ul><li>Text contrast[488,1710][591,1752] Consider increasing this item's text foreground to background contrast ratio. The item's text contrast ratio is 3.95. This ratio is based on an estimated foreground color of #6C63FF and an estimated background color of #1A1A2E. Consider using colors that result in a contrast ratio greater than 4.50 for small text, or 3.00 for large text. This item may be obscured by other on-screen content. Consider manually testing this item's contrast.</li></ul>|<img width="1080" alt="screen5" src="https://github.com/user-attachments/assets/d7f10e37-4ffc-4784-ae56-c7cbc6626deb" />|[Issue](https://github.com/apohies/vynilapp-misw4203/issues/49)|
|The following is a list of opportunities to improve the accessibility of Vynilapp. Each item corresponds to an outlined area on the attached screenshot.<br><br><ul><li>Text contrast[821,1710][993,1752] Consider increasing this item's text foreground to background contrast ratio. The item's text contrast ratio is 3.95. This ratio is based on an estimated foreground color of #6C63FF and an estimated background color of #1A1A2E. Consider using colors that result in a contrast ratio greater than 4.50 for small text, or 3.00 for large text. This item may be obscured by other on-screen content. Consider manually testing this item's contrast.</li></ul>|<img width="1080" alt="screen6" src="https://github.com/user-attachments/assets/17d2c84c-00d5-4eec-8cf7-089b4371b5a9" />|[Issue](https://github.com/apohies/vynilapp-misw4203/issues/49)|
|The following is a list of opportunities to improve the accessibility of Vynilapp. Each item corresponds to an outlined area on the attached screenshot.<br><br><ul><li>Text contrast [821,1710][993,1752] Consider increasing this item's text foreground to background contrast ratio. The item's text contrast ratio is 3.95. This ratio is based on an estimated foreground color of #6C63FF and an estimated background color of #1A1A2E. Consider using colors that result in a contrast ratio greater than 4.50 for small text, or 3.00 for large text. This item may be obscured by other on-screen content. Consider manually testing this item's contrast.</li><li>Unexposed Text [169,211][847,337] Possible text detected: Buscar Coleccionitas Ensure this item's accessibility label includes its visible text.</li></ul>|<img width="1080" alt="screen7" src="https://github.com/user-attachments/assets/d515d1e6-8975-44d1-8e40-870c32f4efff" />|N/A|



