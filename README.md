# GymMVC

Sistema web para administrar la operación completa de un gimnasio: socios, membresías, pagos,
clases, reservas, asistencia y reportes, con accesos según el rol de cada usuario.

> **Estado:** etapa 1, análisis y diseño. Todavía no hay código de la aplicación.

## El problema

Muchos gimnasios gestionan su día a día en papel o en hojas de cálculo, con pérdida de
información y sin saber quién cambió qué. GymMVC reúne esas tareas en un solo lugar.

## Funcionalidades previstas (v1)

- **Usuarios y roles:** inicio de sesión y permisos por rol.
- **Socios:** alta, edición, búsqueda, estados e historial.
- **Membresías y pagos:** planes, inscripción, renovación, recibos, anulaciones y vencimientos.
- **Clases y reservas:** horarios, sesiones por fecha, cupo máximo, cancelación y lista de espera.
- **Asistencia:** check-in con validación de membresía y estado del socio.
- **Evaluaciones físicas:** registro básico por socio.
- **Reportes y auditoría:** socios activos, ingresos, ocupación e historial de cambios sensibles.

Previsto para la v2: inventario de equipos, mantenimiento y facturación.

Fuera de alcance: múltiples sedes, pasarelas de pago, aplicación móvil y control de acceso físico.

## Roles

| Rol | Qué hace |
|---|---|
| Administrador | Configura planes, clases y usuarios; anula pagos; consulta reportes y auditoría |
| Recepcionista | Registra socios, inscripciones, cobros y check-in |
| Instructor | Dicta clases, registra asistencia y evaluaciones físicas |
| Socio | Consulta su membresía, reserva clases y ve su historial |

## Reglas principales

- Un socio solo puede tener una membresía vigente a la vez.
- Renovar antes del vencimiento no hace perder días.
- Para reservar hay que estar activo y tener una membresía que cubra la fecha de la clase.
- El cupo de una clase nunca se excede; si está llena, se usa la lista de espera.
- Todo pago está asociado a una inscripción o renovación; se puede anular, pero no borrar.
- Un socio no puede consultar datos de otros socios.
- Los registros de auditoría no se editan ni se borran.

## Tecnologías

- ASP.NET Core MVC con Razor, sobre .NET 10
- Entity Framework Core (Code First) y SQL Server
- ASP.NET Core Identity con autenticación por cookies
- xUnit para las pruebas automatizadas

## Arquitectura MVC

| Capa | Responsabilidad |
|---|---|
| Modelo | Entidades, reglas de negocio y acceso a datos |
| Vista | Páginas Razor que reciben ViewModels, nunca entidades directamente |
| Controlador | Valida la entrada, llama al servicio y devuelve una vista o una redirección |

Los servicios coordinan las operaciones entre los controladores y el modelo.

Estructura prevista:

```text
Gym.Web      Controllers, Models, Views, ViewModels, Services y Data
Gym.Tests    Pruebas de unidad e integración
```

## Hoja de ruta

1. Inicio de sesión, roles y auditoría
2. Socios
3. Planes, inscripciones y pagos
4. Check-in
5. Clases, reservas y lista de espera
6. Reportes, historial y evaluaciones físicas

## Instalación

Las instrucciones se añadirán con la primera versión ejecutable.
