# Buzón CUC Escucha

Micrositio para que estudiantes de la Facultad de Ingeniería de CUC dejen sugerencias sobre bienestar, servicios, clases e inclusión.

## Estructura del proyecto

- `index.html` - página principal con formulario.
- `index.css` - estilos básicos para la apariencia.

## Control de versiones

El repositorio usa Git. Se creó la rama `feature/form` para el desarrollo inicial del formulario.

### Ejemplos de flujo de trabajo

```bash
# trabajar en una rama nueva
git checkout -b feature/nueva-funcionalidad
# hacer cambios, confirmar
git add . && git commit -m "Descripción"
# regresar a main cuando esté listo
git checkout main
# integrar cambios
git merge feature/nueva-funcionalidad
```

## Despliegue en Netlify

1. Crear un repositorio en GitHub e indicar el remoto en este repositorio local:
   ```bash
   git remote add origin https://github.com/usuario/buzon-cuc.git
   git push -u origin main
   ```
2. Iniciar sesión en Netlify y crear un nuevo sitio desde Git.
3. Seleccionar el repositorio recién creado; Netlify construirá el sitio automáticamente.

El contenido es estático, por lo que no se necesita paso de compilación (build command) y el directorio de publicación es `/`.

> El formulario actual no envía datos a un servidor real; para producción se puede conectar a un servicio de backend o usar Netlify Forms.
