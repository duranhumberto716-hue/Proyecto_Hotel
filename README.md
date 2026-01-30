# Documentación del Proyecto Hotel
## 1. Diseño y mejora de la base de datos
### 1.1. Tabla de usuarios
- Se añade el campo rol para distinguir entre administrador, recepcionista, etc.
- Se mantiene la autenticación por email y contraseña.
### 1.2. Tabla de empleados
- Se añaden campos de dirección y fecha de nacimiento.
- Se relaciona con la tabla de usuarios para login de empleados.
### 1.3. Tabla de clientes
- Se añade campo de documento de identidad.
### 1.4. Tabla de habitaciones
- Se añaden campos de piso, descripción y foto.
### 1.5. Tabla de reservas
- Se añade campo de usuario/empleado que crea la reserva y observaciones.
### 1.6. Tabla de servicios y consumos
- Se mantiene la estructura, pero se sugiere permitir ventas directas (sin
reserva).
### 1.7. Nuevas tablas sugeridas
- Métodos de pago
- Facturación
- Historial de cambios (auditoría)
- Opiniones/comentarios de clientes
---
## 2. Creación y mejora de la tabla usuarios
Se ha creado el archivo usuarios.sql con la estructura mejorada de la tabla
usuarios, añadiendo el campo rol para distinguir entre diferentes tipos de
usuario (admin, recepcionista, limpieza, gerente). También se incluyen
ejemplos de inserción de usuarios con diferentes roles.
Archivo creado: documentacion/usuarios.sql
## 3. Script completo de la base de datos
Se ha creado el archivo hotel_db.sql que contiene toda la estructura de la base
de datos mejorada para el hotel, incluyendo usuarios, empleados, clientes,
habitaciones, reservas, servicios, consumos, métodos de pago, facturación,
opiniones y auditoría.
Este script está listo para ser ejecutado en MySQL/MariaDB y servirá como
base para conectar la API y el sistema frontend posteriormente.
Archivo creado: documentacion/hotel_db.sql
## 4. Script para Microsoft SQL Server
Se ha creado el archivo hotel_db_sqlserver.sql con la estructura de la base de
datos adaptada para Microsoft SQL Server. Incluye todos los cambios de la
versión mejorada y está listo para ejecutarse en SQL Server Management
Studio.
Este archivo servirá para levantar la base de datos y conectar la API usando la
cadena de conexión adecuada en el archivo .env.
Archivo creado: documentacion/hotel_db_sqlserver.sql
# Documentación de despliegue y prueba de la API
## 1. Instalación de dependencias
- Se instaló el paquete uvicorn en el entorno virtual del backend para poder
levantar la API de FastAPI.
## 2. Levantamiento de la API
- Se ejecutó el comando para iniciar el servidor FastAPI usando Uvicorn
- La API está corriendo y puedes acceder a la documentación interactiva en:
 - http://localhost:8000/docs
 - http://localhost:8000/redoc
## 3. Endpoints de ejemplo
- Se creó un endpoint de ejemplo para usuarios (/usuarios) para insertar y
consultar usuarios en la base de datos del hotel.
# Documentación de configuración de la API para SQL Server
## 1. Archivo .env
Se ha creado el archivo .env en backend/.env con la variable DATABASE_URL
para la conexión a SQL Server. Debes ajustar los valores de usuario,
contraseña y servidor según tu entorno local.
## 2. Configuración en el backend
El archivo backend/app/database.py ya está preparado para leer la variable
DATABASE_URL y crear el engine de SQLAlchemy para SQL Server.
- Usa load_dotenv para cargar el archivo .env.
- Usa os.getenv("DATABASE_URL") para obtener la cadena de conexión.
- Crea el engine y la sesión correctamente.
## 3. Requisitos
- Instala los paquetes necesarios:
 - pip install pyodbc sqlalchemy python-dotenv
 - Asegúrate de tener instalado el driver ODBC 17 o 18 para SQL Server en tu
sistema.
## 4. Próximos pasos
- Ajustar los modelos y migraciones si es necesario.
- Probar la conexión ejecutando la API.
- Documentar endpoints y pruebas.