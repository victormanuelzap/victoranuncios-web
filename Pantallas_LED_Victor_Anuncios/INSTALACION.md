# Pantallas LED publicitarias en Arequipa

Copia las carpetas `src` y `public` del ZIP a la raíz de tu proyecto Astro y acepta combinarlas con las existentes. El ZIP añade una página y sus imágenes.

| Archivo o carpeta | Función |
| --- | --- |
| `src/pages/servicios/pantallas-led.astro` | Página para `/servicios/pantallas-led/`. Usa el mismo `../../layouts/Layout.astro` y las mismas propiedades SEO que la página de letreros que enviaste. |
| `public/assets/services/pantallas-led/` | Portada y 13 imágenes de producto extraídas del brochure y convertidas a WebP. |

Inicia el proyecto con `npm run dev` y abre la ruta `/servicios/pantallas-led/` en la dirección que indique Astro. Ejecuta `npm run build` antes de publicar.

## Enlace desde la portada

En la lista de servicios de tu inicio, añade una tarjeta con el título **Pantallas LED** que enlace a la página. En un archivo Astro puedes usar este enlace dentro de la tarjeta:

```astro
<a href={`${import.meta.env.BASE_URL}servicios/pantallas-led/`}>
  Pantallas LED y tótems digitales
</a>
```

Si también quieres mostrarlo en el menú superior, añade esa misma ruta al arreglo de enlaces que utiliza tu encabezado.

## Cómo editar la página

- Cambia fichas y productos en el arreglo `secciones`. Cada valor de `imagen` coincide con un WebP de la carpeta de imágenes.
- Cambia el número en `waLink` si cambia tu WhatsApp. Cada botón de producto prepara un mensaje con el modelo seleccionado.
- El catálogo está armado para cotizar por proyecto. Confirma con tu proveedor las unidades y medidas de los módulos y gabinetes antes de agregarlas. En el brochure aparecen valores escritos con unidades inconsistentes. Confirma también el alcance de envío, instalación y garantía antes de incluirlos en una propuesta.
