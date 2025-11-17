## Retrospectiva Sprint 1

- [video](https://drive.google.com/file/d/1CpSMTsQ8zuaVyxvY07roloTzkgj8eJG_/view?usp=sharing)

![Retro Mobiles - Iteracion 2](https://github.com/user-attachments/assets/77eeed9c-bf93-4480-9af5-03744cd27fdd)

### Velocity Chart Sprint 1
<img width="986" height="449" alt="image" src="https://github.com/user-attachments/assets/1d70116d-a420-4964-95dd-2078d49bdae5" />

### BurnUp Chart Sprint 1
<img width="1256" height="627" alt="image" src="https://github.com/user-attachments/assets/a8c2b164-4372-40ac-a9e4-f5867203635e" />


## Planeación:

|Sprint| Historias de usuario a desarrollar|
|------|-----------------------------------|
|Sprint 2|[HU05](https://github.com/users/apohies/projects/6?pane=issue&itemId=134186995&issue=apohies%7Cvynilapp-misw4203%7C14), [HU06](https://github.com/users/apohies/projects/6/views/1?pane=issue&itemId=134187061&issue=apohies%7Cvynilapp-misw4203%7C15), [HU07](https://github.com/users/apohies/projects/6/views/1?pane=issue&itemId=134187133&issue=apohies%7Cvynilapp-misw4203%7C16), [HU09](https://github.com/users/apohies/projects/6/views/1?pane=issue&itemId=134187295&issue=apohies%7Cvynilapp-misw4203%7C18)|

## Video de reunión semana 5.

[semana5](https://drive.google.com/file/d/1mhaIYJtuYjuzX5ibk4mElP3xHl7q3g4X/view?usp=sharing)

## Video de reunión semana 6.
[semana6](https://drive.google.com/file/d/1EuMXOKJ2hn01WXd0P39d4ErBzZEClM_N/view?usp=sharing)

## Detalle microptimizaciones

Se adjunta enlace a la pull request que se creó resolviendo más de 20 errores de lint que se detectaron gracias a la herramienta que ya viene con Android Studio, ejecutando el comando:

```bash
./gradlew lint
```

[pr-link](https://github.com/apohies/vynilapp-misw4203/pull/33)

**Nota:** En el link del pr se puede encontrar un summary con el detalle de los errores de lint que se arreglaron

## APK

- [Descarga el apk aca](https://github.com/apohies/vynilapp-misw4203/blob/main/apks/semana-6)

## Resultados de las pruebas

### Pruebas unitarias
Se aumenta el número de pruebas unitarias para cubrir los elementos que implementan algún tipo de lógica de negocio (Repositories, ViewModels, Service Adapters). Anteriormente se tenían 68 pruebas unitarias y después de este sprint se aumenta el número de pruebas a 87. La evidencia de ejecución de estas pruebas se puede encontrar a continuación:
<img width="1412" height="386" alt="image" src="https://github.com/user-attachments/assets/4a22ab62-f2ff-4992-b0fd-4c1232ab0fab" />

La cobertura para los diferente paquetes es la siguiente:

1. Para la capa de modelo:
<img width="557" height="452" alt="image" src="https://github.com/user-attachments/assets/d5629276-d92d-4782-b566-ef5128b5c88b" />


2. Para la capa ViewModel:
<img width="456" height="120" alt="image" src="https://github.com/user-attachments/assets/155d1834-e4ba-4c0a-a1c9-b926560f1856" />


Las pruebas desarrolladas se pueden encontrar (https://github.com/apohies/vynilapp-misw4203/tree/main/app/src/test)[aquí].

### Pruebas E2E
Las pruebas end to end mencionadas en el documento se desarrollan correctamente y se ejecutan sin fallas. La evidencia de ejecución se puede encontrar a continuación:

<img width="1845" height="382" alt="image" src="https://github.com/user-attachments/assets/2529313a-28a7-4e77-87d4-31a7833c8f98" />

Las pruebas e2e desarrolladas se pueden encontrar en el siguiente directorio:
https://github.com/apohies/vynilapp-misw4203/tree/main/app/src/androidTest/java/com/uniandes/vynilapp

### Pruebas manuales

Adicionalmente se realizaron validaciones manuales para validar el correcto funcionamiento de la aplicación. Al realizar estas validaciones no se encontraron nuevos issues.

## Perfilamiento

Se realiza el perfilamiento de la app utilizando Android Studio. Se revisan diferentes métricas tal como uso de memoria, uso de CPU y actividades de Red. La información encontrada se puede encontrar a continuación:

### Uso de CPU
<img width="1851" height="731" alt="image" src="https://github.com/user-attachments/assets/08fcccd9-db87-4df5-8651-7200dbaa7adc" />
Al realizar el perfilamiento correspondiente al uso de CPU, no se observaron altos picos de uso de CPU y el mayor valor de consumo fue del 18% cómo se puede observar en la gráfica superior. En base a esto se concluye que no hay cuellos de botella que puedan causar problemas de "CPU hogging".

### Uso de Memoria
<img width="1801" height="783" alt="image" src="https://github.com/user-attachments/assets/6be7349f-db44-4985-b45a-74ebcab55075" />
<img width="1798" height="467" alt="image" src="https://github.com/user-attachments/assets/5e46fb0c-3365-42e6-83f5-5df1308a098b" />

Al realizar el perfilamiento correspondiente al uso de memoria, se puede observar que la memoria asignada por la app al navegar por las diferentes actividades de la aplicación es de 256MB. De estos 256 MB, únicamente 13,6MB corresponden a asignaciones del Java, mientras que alrededor de 92MB corresponden a asignaciones nativas. Finalmente, alrededor de 131MB corresponden a otros recursos, cómo lo pueden ser imágenes y demás recursos visuales usados por la aplicación. No obstante aunque esta es la memoria que está virtualmente asignada, al perfilar el dispositivo, se puede ver que la memoria real utilizada es de 128MB y este valor es consistente durante el uso de la app. Esto se puede ver a continuación:
<br>
<img width="892" height="231" alt="image" src="https://github.com/user-attachments/assets/922b55ed-c7e2-4691-bb86-0498f02b962e" />

