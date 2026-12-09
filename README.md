# Gestión de Gimnasio · Ingeniería del Software II

Aplicación de escritorio en **Java (Swing)** con base de datos **MySQL** para gestionar un gimnasio. Es el proyecto de la asignatura Ingeniería del Software II, entregado el 6 de mayo de 2025.

## Funcionalidades

La aplicación permite dar de alta, consultar, modificar y dar de baja:

- **Clientes**
- **Empleados**, con sus roles (monitores, nutricionistas, mantenimiento y recepción)
- **Salas**
- **Actividades**
- **Catálogos** de actividades
- **Suscripciones** básicas y premium
- **Compras**, con sus facturas

## Arquitectura

El proyecto sigue una **arquitectura multicapa**:

| Capa | Paquete | Contenido |
|---|---|---|
| Presentación | `presentacion` | Vistas Swing de cada módulo y un `Controlador` que recibe los eventos (`Evento`) y los dirige a la capa de negocio |
| Negocio | `negocio` | Servicios de aplicación (`SA*`) con la lógica y objetos de transferencia (`DTOt*`) |
| Integración | `integracion` | Acceso a la base de datos mediante el patrón DAO (`DAO*` / `DAO*Imp`) |
| Configuración | `configFiles` | Conexión a MySQL (`BDConexion`, patrón Singleton) |

Patrones utilizados: MVC con controlador, Servicio de Aplicación, DAO, Transfer (DTO), Singleton y Factoría (`UIElementFactory`).

## Estructura del repositorio

```
.
├── database/
│   └── gimnasio.sql        Script con la creación de tablas y datos de prueba
└── gimnasio/               Proyecto Eclipse
    ├── src/                Código fuente (punto de entrada: mainLauncher/Main.java)
    ├── tests/              Tests JUnit 5 de la capa de negocio
    ├── librerias/          Conector MySQL y dependencias
    └── icons/              Iconos de la interfaz
```

## Requisitos

- Java 17
- MySQL 8
- Eclipse IDE (recomendado), con soporte para JUnit 5

## Puesta en marcha

1. **Crear la base de datos.** En MySQL:
   ```sql
   CREATE DATABASE gimnasio;
   USE gimnasio;
   SOURCE database/gimnasio.sql;
   ```
   El script borra las tablas si ya existen, las vuelve a crear y carga datos de prueba.

2. **Configurar la conexión.** Por defecto la aplicación se conecta a `localhost:3306/gimnasio` con el usuario `root`. Si tu usuario o contraseña son distintos, cámbialos en `gimnasio/src/configFiles/BDConexion.java`.

3. **Importar el proyecto en Eclipse.** Ve a *File → Import → Existing Projects into Workspace* y selecciona la carpeta `gimnasio/`. Las librerías de `librerias/` ya están en el classpath.

4. **Ejecutar** `mainLauncher.Main`. Ejecútalo con la carpeta `gimnasio/` como directorio de trabajo para que se carguen los iconos (en Eclipse lo es por defecto).

5. **Tests.** Clic derecho sobre la carpeta `tests` → *Run As → JUnit Test*. Necesitan la base de datos en marcha.

## Autores

Proyecto realizado en equipo por:

- [MaRLoN-16](https://github.com/MaRLoN-16)
- [ElChurrero](https://github.com/ElChurrero)
- [juanMarin33](https://github.com/juanMarin33)
- [JaimeBenitez5](https://github.com/JaimeBenitez5)
- [Nicram01](https://github.com/Nicram01)
- [Carlos-rodri](https://github.com/Carlos-rodri)
- [juliam0300](https://github.com/juliam0300)
