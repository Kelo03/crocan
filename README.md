# Crocan: sistema de caja y club de socios

Sistema de gestión para **Crocan**, un restaurante de comida rápida de San Pedro de Jujuy. Lo desarrollamos como proyecto de la materia **Ingeniería de Software 2** (Facultad de Ingeniería, Universidad Nacional de Jujuy, 2025), con autorización del comercio para usar su identidad.

El repositorio tiene dos aplicaciones Django que comparten la misma base de datos PostgreSQL:

| Carpeta | Aplicación | Quién la usa |
| --- | --- | --- |
| `caja/` | **Sistema de caja** (punto de venta) | El cajero del local |
| `club/` | **Club Crocan**, el portal web de socios | Los clientes socios |

## Funcionalidades

**Sistema de caja**

- Catálogo de productos por categoría.
- Carrito de pedido con cantidades y notas por producto (por ejemplo, "sin cebolla"). El mismo producto con notas distintas cuenta como ítems separados.
- Pedidos de clientes comunes o de socios. El socio se identifica con su DNI.
- Comprobante del pedido al confirmar.
- Programa de puntos: el socio suma 1 punto por cada $100 de compra.

**Club Crocan**

- Registro de socios e inicio de sesión con DNI y contraseña.
- Consulta de puntos acumulados.
- Historial de pedidos con su detalle.
- Catálogo de productos y promociones.
- Recuperación de contraseña por email.

**Administración** (admin de Django): productos, categorías, precios, imágenes y puntos por producto.

## Tecnologías

Python · Django 4.2 · PostgreSQL · HTML y CSS con plantillas de Django · python-decouple para la configuración

## Cómo correrlo en local

**Requisitos:** Python 3.10 o superior y PostgreSQL.

1. Clonar el repositorio y crear un entorno virtual:

   ```bash
   git clone https://github.com/Kelo03/crocan.git
   cd crocan
   python -m venv venv
   # Windows: venv\Scripts\activate
   # Mac/Linux: source venv/bin/activate
   pip install -r requirements.txt
   ```

2. Crear la base de datos en PostgreSQL:

   ```sql
   CREATE DATABASE dbcrocan;
   ```

3. Copiar `.env.example` como `.env` (en la raíz del repositorio) y completar la clave secreta y la contraseña de la base de datos.

4. Crear las tablas. Primero la caja, que crea las tablas de productos y pedidos, y después el club:

   ```bash
   cd caja
   python manage.py migrate
   python manage.py createsuperuser
   cd ../club
   python manage.py migrate
   ```

   El superusuario se crea con DNI, nombre, apellido, fecha de nacimiento, sexo y email.

5. Levantar cada aplicación en su propia terminal (con el entorno virtual activado):

   ```bash
   # Terminal 1: caja, en http://localhost:8000
   cd caja
   python manage.py runserver 8000

   # Terminal 2: club, en http://localhost:8001
   cd club
   python manage.py runserver 8001
   ```

6. Cargar categorías y productos desde el admin (`http://localhost:8000/admin`).

En desarrollo, los emails de recuperación de contraseña se muestran en la consola en lugar de enviarse.

## Cómo se conectan las dos aplicaciones

Las dos usan la misma base de datos. Los socios (`club/applications/users`) son el modelo de usuario de ambas: la caja los importa desde la carpeta `club/` para identificar al socio por DNI y sumarle puntos. El club lee los pedidos que registra la caja para mostrar el historial de cada socio.

## Mi participación

Proyecto grupal de la materia. En el código desarrollé principalmente el carrito de compras, el registro de pedidos con su comprobante, las compras de socios con acumulación de puntos y buena parte de la interfaz. En el equipo Scrum fui Product Owner. El resto de las funcionalidades las desarrollaron otros integrantes del equipo.

Este repositorio une los dos repositorios originales (club y caja) conservando su historial de commits.
