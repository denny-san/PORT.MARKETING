# Portafolio de Denny Sánchez

Portafolio interactivo de marketing con galerías de proyectos, certificados y un editor de currículum. Incluye una versión de CV de ciberseguridad.

## Ejecutar en local

Requiere Node.js 22.12 o superior y npm.

```bash
npm ci
npm run dev
```

Abre la dirección que indique Vite. No se necesita una clave de API.

## Comprobar y publicar

```bash
npm run lint
npm run build
npm run preview
```

La carpeta `dist` contiene el sitio listo para publicar. En Vercel usa `npm run build` como comando de compilación y `dist` como directorio de salida. Los recursos se sirven desde la raíz del dominio.

## Contenido

- `src/data/portfolioData.ts` contiene las marcas, campañas y piezas.
- `src/data/cvData.ts` contiene los perfiles y certificados.
- `public/assets` contiene las imágenes y el reel.
- Los cambios del editor de CV se guardan en el almacenamiento local del navegador.

La portada destaca una campaña de Agua Buena. Las galerías permiten ampliar piezas, usar las flechas y volver a la cuadrícula. El CV se exporta según el perfil y el número de páginas seleccionados en la vista CV.
