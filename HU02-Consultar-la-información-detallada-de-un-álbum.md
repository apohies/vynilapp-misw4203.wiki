# Historia de Usuario: Consultar la información detallada de un álbum

## Sprint points

- 8

## Descripción

**Como** usuario visitante  
**Quiero** ver el detalle de un álbum  
**Para** ampliar la información sobre él

---

## Descripción Detallada

El usuario visitante que explora el catálogo puede seleccionar un álbum y acceder a una pantalla de detalles con información más completa sobre el mismo. Esta vista debe ofrecer una presentación visual atractiva y clara.
---

## Criterios de Aceptación

- [ ] **Criterio uno**: Al tocar un álbum en la vista del catálogo, el usuario es dirigido a la pantalla de detalles.
- [ ] **Criterio dos**: La vista de detalles incluye: cover del album, nombre, artista o grupo, lista de caciones con su nombre y duracion.
- [ ] **Criterio tres**: El usuario puede regresar al catálogo mediante un botón o gesto de navegación (“← Atrás”).
- [ ] **Criterio cuatro**: Se debe ver el titulo "Detalles del álbum" en la parte superior de la vista de detalles. 

---

## Notas Adicionales

- Los datos del álbum se obtienen mediante una llamada a la API (con ID del álbum).
- Manejo de errores si los datos del álbum no se pueden cargar (mensaje de “No se pudo cargar la información”).

---

## Recursos

N/A

---

## Links

- [Diseño](https://www.figma.com/design/f2HzPu4iXzNS79KWFG10p9/VINILOS-UNIANDES?node-id=302-781&m=dev)
- [Issue](https://github.com/users/apohies/projects/6/views/1?pane=issue&itemId=134186752&issue=apohies%7Cvynilapp-misw4203%7C11)