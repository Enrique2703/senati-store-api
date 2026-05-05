# SENATI STORE API

## Descripción del Proyecto

API REST backend para un sistema de tienda en línea que permite gestionar productos, categorías y usuarios. La aplicación incluye autenticación con JWT, validación de datos y conexión a MongoDB para persistencia de datos.

## Tecnologías Utilizadas
| Tecnología
| Node.js
| Express.js
| MongoDB
| Mongoose
| JWT (jsonwebtoken)
| bcryptjs
| dotenv
| CORS
| Nodemon

## Demostraciones Requeridas

### #1: Código fuente en GitHub
- Repositorio con carpeta `src/` completa
- `.gitignore` excluye `node_modules/` y `.env`
- `npm install` funciona


### #2: API funcionando localmente
- `npm run dev` inicia sin errores
- Servidor corriendo en `http://localhost:3000`
- Endpoint GET `/` responde

### #3: README.md documentado
- Título y descripción
- Tecnologías
- Instalación paso a paso
- Variables de entorno
- Lista de endpoints

### #4: API conectada a MongoDB + Endpoints funcionando
- Conectado a MongoDB exitosamente
- POST `/api/users/register` funciona
- POST `/api/users/login` devuelve token JWT
- GET `/api/products` lista productos

---

## Para Producción

```bash
npm start
```

---

## Licencia

ISC

---

**Desarrollado para SENATI - 2026**

