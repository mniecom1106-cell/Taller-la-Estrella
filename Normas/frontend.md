# Normas de frontend

## 1. Uso obligatorio de Sass

- Escribe todos los estilos con Sass en archivos `.scss`.
- Usa variables Sass (`$variable`) para los valores de estilo.
- Centraliza las variables en `_variables.scss`.
- Reutiliza las variables existentes para evitar duplicar valores.
- Evita escribir CSS directamente en archivos `.css`, etiquetas `<style>` o atributos `style`.
- Usa archivos `.css` únicamente como resultado de la compilación de Sass.