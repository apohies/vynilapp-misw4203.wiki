# Historia de Usuario: Registro de Usuario

## Descripción

**Como** visitante del sitio web  
**Quiero** poder registrarme creando una cuenta  
**Para** acceder a las funcionalidades exclusivas de usuarios registrados

---

## Descripción Detallada

El sistema debe permitir que nuevos usuarios se registren proporcionando información básica. Este es el primer paso para que los usuarios puedan acceder a funcionalidades como guardar favoritos, realizar compras y personalizar su perfil.

---

## Criterios de Aceptación

-  **Formulario de registro**: El formulario debe incluir campos para nombre, email y contraseña
-  **Validación de email**: El sistema debe verificar que el email tenga un formato válido
-  **Contraseña segura**: La contraseña debe tener mínimo 8 caracteres, incluir mayúsculas, minúsculas y números
-  **Email único**: El sistema debe validar que el email no esté registrado previamente
- **Confirmación**: Después del registro exitoso, el usuario recibe un email de confirmación
- **Mensaje de error**: Si el registro falla, se muestra un mensaje claro explicando el motivo

---

## Notas Adicionales

- Considerar integración con OAuth para registro con Google/Facebook en futuras iteraciones
- La contraseña debe almacenarse encriptada en la base de datos
- Dependencia: Esta historia debe completarse antes de "Login de Usuario"

---

## Recursos

- [Diseño en Figma](enlace-al-diseño)
- [Documentación API de autenticación](enlace-a-docs)