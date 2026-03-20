# Desplegar Vectoris Global en Vercel

## 1. Sube el código a GitHub o GitLab

Vercel se conecta al repositorio. La **carpeta raíz** del proyecto debe ser donde está `package.json`.

## 2. Crear proyecto en Vercel

1. Entra en [vercel.com](https://vercel.com) e inicia sesión.
2. **Add New → Project** e importa el repo.
3. Framework: **Next.js** (lo detecta solo).
4. **Root Directory**: déjalo en la raíz (donde está `package.json`).
5. **Build Command**: `npm run build` (por defecto).
6. **Install Command**: `npm install` (por defecto).

## 3. Variables de entorno (obligatorio si usas BD / auth / correo)

En el proyecto Vercel: **Settings → Environment Variables**.

Copia los nombres desde `.env.local.example` y pega los valores reales (producción):

| Variable         | Descripción |
|------------------|-------------|
| `DATABASE_URL`   | Cadena de PostgreSQL (SSL en la nube). |
| `NEXTAUTH_URL`   | `https://tu-proyecto.vercel.app` (tu URL real). |
| `NEXTAUTH_SECRET`| Secreto largo (ej. `openssl rand -base64 32`). |
| `RESEND_API_KEY` | Si envías correos con Resend. |
| `EMAIL_FROM`     | Remitente verificado en Resend. |

Marca cada variable para **Production** (y Preview si quieres pruebas).

Después de guardar, vuelve a desplegar (**Deployments → Redeploy**).

## 4. Base de datos

- El build en Vercel ejecuta `prisma generate` (script `postinstall`).
- Crea las tablas desde tu PC o CI con `npx prisma db push` apuntando a la misma `DATABASE_URL` de producción, o usa migraciones según tu flujo.

## 5. Comprobar en local

```bash
npm install
npm run build
npm run start
```

Si el build local funciona, Vercel suele poder desplegar con la misma configuración.

## Nota sobre `dist/` o HTML estáticos

Los `.html` de `dist/` son una exportación antigua / manual. **Vercel no los necesita**: genera el sitio con `next build` desde `src/`.
