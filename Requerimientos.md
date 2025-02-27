## Requerimientos Funcionales

| Código  | Descripción                                           | Rol                | Usuario Funcional |
|---------|-------------------------------------------------------|--------------------|-------------------|
| RF-01   | Permitir a los usuarios registrarse en la plataforma proporcionando información básica como nombre, correo electrónico y contraseña. Se validarán los datos ingresados antes de almacenarlos en la base de datos. | Usuario            | Candidato, Empresa |
| RF-02   | Implementar un sistema de autenticación que permita a los usuarios iniciar sesión con su correo y contraseña, verificando la información con la base de datos. Se mostrará un mensaje en caso de error. | Usuario            | Candidato, Empresa, Administrador |
| RF-03   | Brindar a las empresas la capacidad de publicar, editar y eliminar ofertas de empleo, ingresando detalles como título, descripción, requisitos y salario. | Empresa            | Empresa |
| RF-04   | Permitir a los candidatos postularse a las ofertas de empleo disponibles. Deben adjuntar su currículum y opcionalmente incluir una carta de presentación. | Candidato          | Candidato |
| RF-05   | Enviar notificaciones a los usuarios sobre eventos relevantes, como nuevas ofertas, cambios en postulaciones y mensajes de empresas. | Sistema            | Candidato, Empresa |
| RF-06   | Implementar un módulo de administración donde los administradores puedan gestionar usuarios, asignar roles y deshabilitar cuentas si es necesario. | Administrador      | Administrador |
| RF-07   | Facilitar a los candidatos la creación y gestión de su currículum dentro de la plataforma, incluyendo información sobre educación, experiencia laboral y habilidades. | Candidato          | Candidato |
| RF-08   | Ofrecer a los candidatos un buscador de empleo con filtros avanzados (ubicación, tipo de contrato, salario, palabras clave) para facilitar la búsqueda de oportunidades laborales. | Candidato          | Candidato |

---

## Requerimientos No Funcionales

| Código  | Descripción                                           | Rol                | Usuario Funcional |
|---------|-------------------------------------------------------|--------------------|-------------------|
| RNF-01  | Implementar medidas de seguridad como cifrado de contraseñas (bcrypt o similar), autenticación mediante tokens (JWT) y protección contra ataques de inyección SQL y XSS. | Sistema            | Todos |
| RNF-02  | Garantizar que la plataforma esté disponible al menos el 99% del tiempo, minimizando caídas del servidor mediante infraestructura en la nube y balanceo de carga. | Sistema            | Todos |
| RNF-03  | Diseñar una interfaz gráfica intuitiva y fácil de usar, con una navegación clara y diseño responsive para mejorar la experiencia del usuario. | Sistema            | Todos |
| RNF-04  | Optimizar el rendimiento del sistema para que las búsquedas de empleo se ejecuten en menos de 2 segundos, utilizando índices en la base de datos y caché. | Sistema            | Todos |
| RNF-05  | Asegurar que la plataforma pueda manejar un crecimiento exponencial de usuarios y ofertas de empleo sin pérdida de rendimiento, utilizando arquitecturas escalables. | Sistema            | Todos |
| RNF-06  | Garantizar compatibilidad con los principales navegadores (Chrome, Firefox, Edge, Safari) y dispositivos móviles, asegurando una visualización adecuada en todos ellos. | Sistema            | Todos |
| RNF-07  | Implementar un sistema de mantenimiento que permita realizar actualizaciones y correcciones de errores sin afectar el servicio principal. | Administrador      | Administrador |
