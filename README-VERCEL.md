# Despliegue en Vercel

## Opción 1: Vercel CLI (más rápido)

1. Instala Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Despliega desde esta carpeta:
   ```bash
   vercel
   ```

3. Sigue las instrucciones (login, confirmar proyecto).

## Opción 2: GitHub + Vercel Dashboard

1. Sube esta carpeta a un repositorio de GitHub.
2. Ve a [vercel.com/new](https://vercel.com/new).
3. Importa el repositorio.
4. Vercel detecta `vercel.json` y despliega automáticamente.

## Notas

- Sitio 100% estático: no requiere build step.
- Las rutas `imagenes/` y `musica/` se sirven tal cual.
- La música se reproduce tras el primer clic (política de autoplay del navegador).
- Dominio: `tu-proyecto.vercel.app` (personalizable en Settings).