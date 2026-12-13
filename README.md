# Nail Studio

Web de demostración para un estudio de uñas. Muestra los servicios y el flujo de reserva. Todavía no se usa para gestionar citas reales.

## Agenda y reservas

- El botón de reservas abre en otra pestaña la [agenda pública de OpenTurnly](https://agenda.guillers.es/estetica) del negocio **Estetica**. La versión instalada no permite mostrarla en un iframe externo.
- El personal entra en OpenTurnly y abre **Estetica → Agenda → Lista**.
- Ya no se carga Cal.com desde esta web ni se envía una copia de las nuevas citas al servidor de la demo. El antiguo acceso web de administración y su listado público se retiraron sin borrar citas.

## Desarrollo local

1. Instalá las dependencias con `npm ci`.
2. Copiá `.env.example` a `.env` y configurá PostgreSQL para el entorno de pruebas. No subas credenciales al repositorio.
3. Ejecutá `npm start` y abrí `http://localhost:3000` (o el puerto definido en `PORT`).

También se incluye `docker-compose.yml` para levantar la aplicación y PostgreSQL en contenedores.

## Estructura

- `public/index.html`: página principal, catálogo e agenda de OpenTurnly.
- `public/styles.css` y `public/script.js`: estilos e interacciones de la web.
- `server_with_db.js`: servidor Express. Conserva el guardado auxiliar histórico y la comprobación de salud; OpenTurnly no usa ese guardado.

## Despliegue

El servicio `paginas_web/esteticas` de EasyPanel se actualiza automáticamente a partir de la rama `main` de este repositorio. Las variables de entorno se configuran en EasyPanel.

Antes de abrir la demo a clientes, verificá servicios, disponibilidad y recordatorios con una cita de prueba.
