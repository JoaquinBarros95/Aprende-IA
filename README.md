# LibroIA · Starter

Este proyecto es una base inicial para una web educativa tipo libro con capítulos, cuenta personal y progreso guardado.

## 1. Requisitos

- Node.js 20 o superior
- Cuenta en GitHub
- Cuenta en Vercel
- Cuenta en Supabase

## 2. Instalación local

1. Descarga el proyecto y descomprímelo.
2. Abre una terminal en la carpeta del proyecto.
3. Ejecuta:

```bash
npm install
```

4. Copia `.env.example` a `.env.local`.
5. Completa estas variables con las credenciales de tu proyecto Supabase:

```env
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

6. Inicia el proyecto:

```bash
npm run dev
```

7. Abre `http://localhost:3000`.

## 3. Cómo crear la base de datos en Supabase

1. Entra a tu panel de Supabase.
2. Crea un proyecto nuevo.
3. Ve a SQL Editor.
4. Pega el contenido de `supabase/schema.sql`.
5. Ejecuta el script.

Con eso quedarán creadas las tablas y las políticas de seguridad RLS para que cada usuario sólo vea su propio progreso.

## 4. Cómo publicar en Vercel

### Método recomendado

1. Sube este proyecto a un repositorio de GitHub.
2. Entra a Vercel.
3. Presiona **Add New Project**.
4. Importa tu repositorio.
5. En la configuración del proyecto agrega las variables de entorno:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
6. Presiona **Deploy**.

Listo. Vercel generará una URL pública y HTTPS automáticamente.

## 5. Cómo conectar autenticación real

La interfaz ya trae una pantalla `/login`, pero debes implementar:

- `signUp()` con Supabase Auth
- `signInWithPassword()`
- recuperación de contraseña
- cierre de sesión

## 6. Cómo guardar progreso real

Debes hacer dos cosas:

1. Al abrir una lección, consultar `user_progress` para saber dónde quedó el usuario.
2. Al avanzar o marcar una lección como completada, actualizar `user_progress`.

## 7. Seguridad

Esta arquitectura minimiza costos y mantenimiento porque:

- Vercel maneja hosting, HTTPS y despliegue.
- Supabase maneja autenticación y base de datos.
- Las políticas RLS evitan que un usuario lea el progreso de otro.
- No necesitas administrar servidores propios.

## 8. Próximos pasos recomendados

- Reemplazar el contenido demo por tu temario real.
- Integrar Markdown o MDX para escribir capítulos con más facilidad.
- Agregar seguimiento automático del scroll para recordar el punto exacto de lectura.
- Añadir panel de administración privado para crear capítulos sin tocar código.
