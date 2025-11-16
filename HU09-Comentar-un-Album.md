# Historia de Usuario: Comentar un Album

## Descripción

**Como** Coleccionista
**Quiero** comentar un album
**Para** dar a conocer mi opinion 

---

## Descripción Detallada

En el listado de albums, debe existir una opcion para agregar comentarios a un album, el cual me podra dejar agregar un texto con maximo 255.

---

## Criterios de Aceptación

- [ ] **Criterio uno**: El listado del albums debe tener la opcion de agregar comentarios
- [ ] **Criterio dos**: El comentario debe ser maximo un texto de 255 caracteres
- [ ] **Criterio tres**: Debe tener un boton guardar
- [ ] **Criterio cuatro**: Se deben mostrar el listado de comentarios en orden ASC en la seccion.
- [ ] **Criterio cinco**: se debe poder agregar un ranking de 1 a 5 con estrella para dar conocer mi gusto por al album.


---

## Notas Adicionales

-Limitación Técnica - Listado de Comentarios con Nombres de Usuario
En versiones posteriores del proyecto se planificó implementar el listado de comentarios asociando el nombre de cada usuario. Sin embargo, debido a limitaciones encontradas en el backend, no fue posible completar esta funcionalidad.
Razón técnica:
La implementación requería modificar una relación (relationship) existente en el modelo de datos del proyecto, así como actualizar los endpoints asociados. Estos cambios implicaban modificaciones estructurales significativas en el backend.
Decisión tomada:
El equipo decidió trabajar con los datos suministrados en el estado base, sin realizar las modificaciones al backend.
Justificación:

El backend es proporcionado por el curso
Los cambios realizados por el equipo se perderían al usar el backend original del tutor
La historia de usuario presentaría fallos de funcionalidad si se implementaba sin soporte backend completo
Se priorizó mantener la estabilidad del sistema sobre agregar funcionalidad parcial

Resultado:
Se mantiene la funcionalidad de comentarios de forma básica, utilizando únicamente los datos disponibles en el estado actual del backend sin modificaciones estructurales.


---

## Links



<img width="358" height="633" alt="Screenshot 2025-11-16 at 5 44 28 PM" src="https://github.com/user-attachments/assets/ee8607d3-de5b-4f8c-ade2-1c51b7134d1d" />




- [UI Flow](https://www.figma.com/proto/f2HzPu4iXzNS79KWFG10p9/VINILOS-UNIANDES?node-id=306-246&p=f&t=XZhitJpgjmBAAbXT-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=302%3A279&show-proto-sidebar=1)
- [Issue](https://github.com/users/apohies/projects/6/views/1?pane=issue&itemId=134187295&issue=apohies%7Cvynilapp-misw4203%7C18)