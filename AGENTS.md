# Destilería Cascajal — sitio web

Sitio de la Destilería Cascajal y de su licor Resplandor, en Subachoque, Cundinamarca. Estático, hecho con Astro,
para publicarse gratis en GitHub Pages en `destileriacascajal.com`.

Estas instrucciones aplican a cualquier IA que trabaje en este repositorio.

Las reglas del producto viven en el vault de Obsidian: `07 DESTILERÍA CASCAJAL/PÁGINA WEB/02 Criterios y
decisiones.md`, y las ideas generales en `01 Ideas para la página web.md` de la misma carpeta. Ante una
discrepancia, manda el vault.

La destilería es un proyecto aparte de SUMA: contabilidad, marca y comunicación separadas.

---

## Cómo se describe el producto (decidido el 2026-10-26)

- **Resplandor es un licor artesanal de caña.** La palabra *ron* puede aparecer en los textos, sin ser la
  denominación principal.
- **Graduación: entre 30 y 35 % vol.** La de cada lote va en su etiqueta.
- **Reposado con astillas de roble.** Nada de *añejo*, *añejamiento* ni barril.
- **Materia prima: caña de azúcar de la provincia de Gualivá.** Sin hablar de panela, miel virgen ni melaza.
- **Nada de cerveza**: ni comparaciones ni maridajes con cerveza.
- **Nada medicinal** ni alegaciones de salud.
- **Limoncello: 25 % vol**, en 375 ml.
- **El equipo** se describe como es: caldera de acero inoxidable a gas, columna de cerca de metro y medio con
  vidrio, dos platos de burbuja y deflegmador, y cobre en el interior de la columna. Nunca «alambique de cobre».
  La capacidad de la caldera no se publica (decisión de Sergio, 2026-11-27).

Los hechos que se repiten viven en `src/site.ts`. Si cambian, se cambian ahí.

## Venta y legal

- **No hay venta en línea** mientras la destilería no tenga registro sanitario. Los pedidos entran por WhatsApp.
- **Sin precios** en la página por ahora.
- **Calculadoras** (`public/calculadoras/index.html`, en `destileriacascajal.com/calculadoras/`): herramienta de
  trabajo pedida por Sergio el 2026-12-04, con precio con impuestos (desde el precio al público, desde lo que se
  quiere recibir o desde lo que se quiere ganar) y reducción de grado. Es HTML suelto, fuera de Astro, con `noindex`;
  los precios que trae son de ejemplo. Va en el menú desde el mismo día, por pedido de Sergio. Es el mismo archivo que el
  artefacto «Calculadoras de la destilería» en claude.ai: si se cambia uno, se cambia el otro.
- **La verificación de edad** al entrar y **las leyendas obligatorias** del pie no se quitan.

## Reglas de redacción

- **Tuteo** al dirigirse al lector: tienes, quieres, escríbenos. Nunca voseo.
- **Nada de superlativos** ni promesas infladas. El tono es sobrio y sencillo: calma, sin prisa.
- **No prometer lo que no está confirmado** con Sergio (visitas, catas, envíos, precios).
- **El manifiesto no va en la web**: Sergio lo retiró el 2026-11-27. El texto sigue en el vault, en
  `07 DESTILERÍA CASCAJAL/manifiesto resplandor.md`. No se vuelve a publicar sin su visto bueno.

## Identidad visual

Sale de la etiqueta verde de Resplandor y la amarilla del limoncello: el arco crema, la cabeza con plantas, las
hojas de línea, las líneas punteadas y «Producido en Subachoque». Letras: Bebas Neue (títulos), Josefin Sans
(texto) y Courier Prime (firma de origen). Colores en `src/styles/global.css`.
