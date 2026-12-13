# Nail Studio

Web de demostración para un estudio de uñas. Muestra los servicios y el flujo de reserva. Todavía no se usa para gestionar citas reales.

## Agenda y reservas

- **OpenTurnly** es la agenda elegida para el negocio **Estetica**. El personal inicia sesión en OpenTurnly y abre **Estetica → Agenda → Lista**.
- **Cal.com** todavía es el calendario incrustado en la web. El cambio a OpenTurnly no se ha hecho: reservar desde la web no crea automáticamente una cita en OpenTurnly.
- El antiguo acceso web de administración y la consulta pública del listado se retiraron. No se borraron citas ni se cambió la integración con Cal.com.

## Desarrollo local

1. Instalá las dependencias con `npm ci`.
2. Copiá `.env.example` a `.env` y configurá PostgreSQL para el entorno de pruebas. No subas credenciales al repositorio.
3. Ejecutá `npm start` y abrí `http://localhost:3000` (o el puerto definido en `PORT`).

También se incluye `docker-compose.yml` para levantar la aplicación y PostgreSQL en contenedores.

## Estructura

- `public/index.html`: página principal, catálogo e integración actual con Cal.com.
- `public/styles.css` y `public/script.js`: estilos e interacciones de la web.
- `server_with_db.js`: servidor Express. Mientras la web use Cal.com, conserva el guardado auxiliar de reservas confirmadas y la comprobación de salud.

## Despliegue

El servicio `paginas_web/esteticas` de EasyPanel se actualiza automáticamente a partir de la rama `main` de este repositorio. Las variables de entorno se configuran en EasyPanel.

Antes de cambiar el calendario de la web a OpenTurnly, verificá servicios, disponibilidad y recordatorios con una cita de prueba.
