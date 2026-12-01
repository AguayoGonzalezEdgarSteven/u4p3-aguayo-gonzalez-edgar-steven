# 🚀 MIPROYECTO AGES
### Sistema web de gestión y administración de información

<p align="center">

**Desarrollo de Software Multiplataforma (DSM)**

**Universidad Tecnológica de Hermosillo**

</p>

---

## 📌 Descripción del proyecto

**MiProyecto AGES** es una aplicación web desarrollada con Django y Python, orientada a la administración de información mediante una plataforma estructurada, segura y accesible desde un navegador web.

El proyecto implementa un sistema de autenticación de usuarios, registro de cuentas, inicio y cierre de sesión, así como mecanismos de aislamiento de información para garantizar que cada usuario trabaje exclusivamente con sus propios registros.

La aplicación integra una arquitectura basada en el patrón MTV de Django, utiliza una base de datos externa y contempla un entorno de despliegue en la nube mediante Render.

El objetivo principal es desarrollar una solución funcional que aplique principios de ingeniería de software, organización del código, seguridad informática, persistencia de datos y buenas prácticas de desarrollo web.

---

## 🎯 Objetivos

- Desarrollar una aplicación web utilizando Django.
- Implementar un sistema de registro y autenticación de usuarios.
- Garantizar el aislamiento de información entre cuentas.
- Gestionar información mediante operaciones conectadas a una base de datos.
- Implementar consultas para la generación de reportes.
- Configurar variables de entorno para proteger información sensible.
- Integrar servicios externos para el almacenamiento de datos.
- Desplegar la aplicación en un entorno de producción.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje principal |
| Django | Framework de desarrollo web |
| HTML5 | Estructura de interfaces |
| CSS3 | Presentación y estilos |
| JavaScript | Funcionalidad del lado del cliente |
| MySQL | Sistema de gestión de bases de datos |
| Aiven | Servicio de base de datos en la nube |
| Render | Plataforma de despliegue |
| Git | Control de versiones |
| GitHub | Administración del repositorio |

---

## 🏗️ Arquitectura del sistema

El proyecto utiliza la arquitectura MTV (Model-Template-View) proporcionada por Django.

Sus principales componentes son:

- **Models:** definen la estructura y representación de los datos.
- **Templates:** contienen las interfaces HTML que se presentan al usuario.
- **Views:** procesan las solicitudes, ejecutan la lógica de negocio y devuelven respuestas.
- **URLs:** establecen las rutas disponibles dentro de la aplicación.
- **Forms:** permiten procesar y validar información introducida por los usuarios.

Esta separación facilita el mantenimiento, la escalabilidad y la organización del sistema.

---

## 🔐 Sistema de autenticación y seguridad

Uno de los componentes principales es el sistema de administración de usuarios.

Entre sus funcionalidades se encuentran:

- Registro de nuevos usuarios.
- Inicio de sesión.
- Cierre de sesión.
- Protección de vistas mediante autenticación.
- Separación de información asociada a cada usuario.
- Validación de permisos antes de acceder a determinadas funcionalidades.

### Aislamiento de datos

La aplicación contempla un mecanismo de separación de registros por usuario autenticado.

Esto significa que las consultas relacionadas con información privada deben considerar al usuario que mantiene activa la sesión.

El objetivo es evitar que una cuenta pueda consultar, modificar o administrar información perteneciente a otra.

### Protección de variables de entorno

Las credenciales y configuraciones sensibles no deben almacenarse directamente en el código fuente.

Se utiliza un archivo `.env` para la configuración local y un archivo `.env.example` como referencia para otros entornos.

Ejemplo de configuración:

```env
SECRET_KEY=cambia-esto-por-una-clave-secreta
DEBUG=False
```

**Importante:** El archivo `.env` real no debe publicarse en GitHub. El archivo `.env.example` únicamente contiene valores ilustrativos y nunca debe incluir credenciales reales.

---

## 📊 Módulo de reportes

El proyecto contempla un módulo de consultas mediante el archivo `reportes.py`.

Este componente concentra consultas destinadas a recuperar, organizar y presentar información almacenada en la base de datos.

Las consultas permiten trabajar con información del sistema para facilitar su análisis y la generación de reportes.

La documentación específica de cada una de las seis consultas debe corresponder a su implementación real en el archivo `reportes.py`.

---

## 🗄️ Base de datos

El sistema utiliza MySQL para la persistencia de información.

La conexión con la base de datos se configura mediante variables de entorno, evitando mantener credenciales directamente en los archivos principales de la aplicación.

Se contempla el uso de Aiven como proveedor de infraestructura de base de datos.

Entre las responsabilidades de esta capa se encuentran:

- Almacenamiento persistente de información.
- Recuperación de registros.
- Administración de relaciones entre modelos.
- Ejecución de consultas.
- Integridad y consistencia de los datos.

---

## ☁️ Despliegue en la nube

La aplicación está preparada para ejecutarse en un entorno de producción utilizando Render.

El despliegue permite acceder al sistema mediante una dirección web pública sin necesidad de ejecutar el servidor de desarrollo localmente.

**Servicios utilizados:**

- GitHub: almacenamiento y control del código fuente.
- Render: alojamiento de la aplicación Django.
- Aiven: infraestructura de base de datos MySQL.

Las configuraciones de producción deben administrarse mediante variables de entorno dentro del servicio correspondiente.

---

## 💻 Instalación y ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/AguayoGonzalezEdgarSteven/u4p3-aguayo-gonzalez-edgar-steven.git
```

### 2. Acceder al proyecto

```bash
cd u4p3-aguayo-gonzalez-edgar-steven
```

### 3. Crear un entorno virtual

```bash
python -m venv venv
```

Activarlo en Windows:

```bash
venv\Scripts\activate
```

### 4. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 5. Configurar variables de entorno

Crear un archivo `.env` con las configuraciones correspondientes al entorno local.

No utilizar valores de producción ni publicar credenciales reales.

### 6. Ejecutar migraciones

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Iniciar el servidor

```bash
python manage.py runserver
```

La aplicación estará disponible localmente en:

`http://127.0.0.1:8000/`

---

## 📁 Organización del proyecto

La estructura general se organiza mediante carpetas y archivos de Django.

```text
u4p3-aguayo-gonzalez-edgar-steven/
│
├── core/
│   ├── templates/
│   │   └── core/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── ...
│
├── miproyecto_ages/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   ├── asgi.py
│   └── .env.example
│
├── kit-u4p3/
│
├── manage.py
├── requirements.txt
└── README.md
```

*Nota: esta estructura representa la organización general; pueden existir archivos adicionales dentro de las aplicaciones.*

---

## 🔄 Control de versiones

El desarrollo utiliza Git como herramienta de control de versiones y GitHub como repositorio remoto.

Los cambios se registran mediante commits descriptivos para mantener un historial de modificaciones y facilitar el seguimiento del desarrollo.

Ejemplo:

```bash
git add .
git commit -m "Descripción del cambio realizado"
git push origin main
```

---

## 🧪 Consideraciones de mantenimiento

Para mantener la estabilidad del sistema se recomienda:

- Mantener actualizadas las dependencias.
- Evitar publicar información confidencial.
- Verificar las migraciones antes de desplegar cambios.
- Validar los permisos de acceso a la información.
- Mantener un historial organizado de commits.
- Realizar pruebas después de modificar funcionalidades.
- Comprobar la conexión con los servicios externos.

---

## 👨‍💻 Información del desarrollador

**Desarrollador:** Edgar Steven Aguayo Gonzalez

**Institución:** Universidad Tecnológica de Hermosillo (UTH)

**Carrera:** Desarrollo de Software Multiplataforma (DSM)

**Grupo:** DSM4-1

**Proyecto:** U4P3 - MiProyecto AGES

---

## 📜 Propósito académico

Este proyecto forma parte de las actividades prácticas de Desarrollo de Software Multiplataforma.

Su desarrollo permite aplicar conocimientos relacionados con programación web, administración de bases de datos, autenticación, seguridad, control de versiones y despliegue de aplicaciones en servicios de infraestructura en la nube.

---

<p align="center">

**MI PROYECTO AGES**

*Desarrollando soluciones web mediante tecnología, organización y buenas prácticas.*

</p>
