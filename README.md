# SouthernEscapes - Backend

Trabajo práctico integral (2024) para el título de Técnico Programador. Desarrollo grupal de 4 integrantes: [L7ONEL](https://github.com/L7ONEL), [KevinV86](https://github.com/KevinV86), [FacundoMag](https://github.com/FacundoMag) y [luclas123](https://github.com/luclas123).

Este repositorio contiene la API REST de **SouthernEscapes**, una plataforma de alquiler y publicación de propiedades (al estilo Airbnb).

## Funciones principales

- Registro e inicio de sesión de usuarios, con autenticación por token.
- Gestión del perfil del usuario (ver y actualizar datos).
- Publicación, edición y eliminación de propiedades, con carga de imágenes.
- Búsqueda de propiedades con filtros por ciudad y tipo.
- Listado de propiedades propias de un usuario.
- Sistema de favoritos (agregar, quitar y listar propiedades favoritas).
- Reseñas y valoraciones de propiedades.
- Reservaciones: creación, listado de reservaciones del inquilino y del propietario.
- Envío de correos electrónicos (notificación de reservación creada) vía Gmail con Nodemailer.

## Stack

- Node.js con Express
- MySQL (driver `mysql`)
- `@damianegreco/hashpass` para hash y verificación de contraseñas y tokens
- `multer` para carga de imágenes
- `nodemailer` para el envío de correos
- `cors`, `dotenv`
- `nodemon` para desarrollo

## Cómo correrlo localmente

1. Instalar dependencias:
   ```
   npm install
   ```
2. Crear un archivo `.env` en la raíz con las siguientes variables:
   - `DB_HOST`
   - `DB_USER`
   - `DB_PASSWORD`
   - `DB_NAME`
   - `TOKEN_SECRET`
   - `EMAIL_USER`
   - `EMAIL_PASS`
3. Tener una base de datos MySQL accesible con los datos configurados en las variables anteriores.
4. Ejecutar el servidor:
   ```
   npm run dev
   ```
   o
   ```
   npm start
   ```

El servidor queda disponible en `http://localhost:4001`.

## Repositorio relacionado

Frontend: [tpi_front](https://github.com/FacundoMag/tpi_front)
