<div align="center">

<img src="logo.png" alt="Ilustración de Menelik: una chica con gafas y los brazos en alto" width="128" />

# Menelik Puerta Herrera

**Del celeste a la noche: un recorrido por la luz, contado con el scroll.**

Portafolio bilingüe (ES/EN) de fotografía y realización audiovisual, donde el color del fondo cambia a medida que avanzas por las fotos.

<br />

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=for-the-badge&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![sharp](https://img.shields.io/badge/sharp-99CC00?style=flat-square&logo=sharp&logoColor=black)

</div>

---

## Qué es

El sitio recorre **un día de luz** sacado de las propias fotos de Menelik: empieza en el celeste del amanecer, pasa por la niebla del páramo y termina en la noche del escenario. Cada colección tiene su propia puesta en escena y todo funciona sin JavaScript, con teclado y con *reducir movimiento*.

## Módulos

| | Módulo | Qué hace |
|:-:|---|---|
| ☁️ | **Portada** | El loader dibuja a la chibi y el nombre; luego "Menelik" vuela a la navegación y la foto del páramo se revela en capas. |
| 🙋‍♀️ | **Sobre mí** | El retrato queda fijo mientras la biografía se ilumina palabra a palabra. |
| 📷 | **Trabajo** | Cinco colecciones: álbum, carretera horizontal, collage 2.5D, stack con niebla y hoja de contactos. |
| 🏆 | **Premio** | 3.er puesto, Festival Municipal de Fotografía de Itagüí 2020. |
| 🎬 | **Video** | Reels editados para redes; el embed de Instagram solo carga al pedirlo. |
| ✉️ | **Servicios y contacto** | Qué hace, cómo trabaja y cómo escribirle (WhatsApp, correo, Instagram). |

Además: visor de fotos, versión en inglés en `/en/`, imagen para compartir en redes y cabeceras de seguridad.

## Stack

| Capa | Herramientas |
|---|---|
| Sitio | Astro 7 · TypeScript · salida estática |
| Animación | GSAP · ScrollTrigger |
| Imágenes | sharp (AVIF + WebP, sin EXIF) |
| Tipografías | Fraunces · Manrope |
| Despliegue | Vercel |

Astro genera HTML estático sin JavaScript de framework, y GSAP corre dentro de `gsap.matchMedia()` para que escritorio, móvil y *reducir movimiento* tengan cada uno su versión.

## Correr en desarrollo

Requisitos: Node.js 22.23 o superior (lo exige Astro 7).

```bash
npm install
```

```bash
npm run dev
```

Abre `http://localhost:4321` (inglés en `/en/`). Antes de arrancar se ejecuta `prepare-assets`, que genera el raster del loader, los favicons y la imagen para compartir.

## Compilar

```bash
npm run build
```

Genera el sitio en `dist/`. La primera vez optimiza todas las fotos y tarda unos 2–3 minutos. Para revisarlo como en producción:

```bash
npm run preview
```

## Desplegar

Es un sitio estático y no necesita adaptador. En Vercel: **Add New → Project → Import** este repositorio; `vercel.json` ya define `npm run build` y `dist/`. Cada push a `main` publica y las demás ramas generan vista previa.

Con dominio propio, defínelo en Vercel y agrega la variable `SITE_URL=https://tu-dominio.com`. Sin ella, las URL canónicas y la imagen para compartir usan el dominio `*.vercel.app`.

El repositorio pesa unos 210 MB por las fotos originales, así que conviene desplegar desde GitHub y no con la CLI.

## Estructura

```
info-mene/            Originales: textos y fotos (no se modifican)
loader-animated.html  Loader original; su SVG se lee al compilar
scripts/              prepare-assets: genera favicons, og.jpg y el raster del loader
public/               Favicons, imagen para compartir y loader
src/
├── components/       Secciones, colecciones, navegación, loader y visor
├── data/             Contenido bilingüe: profile.ts, photos.ts, reels.ts
├── i18n/             Idiomas y textos de la interfaz
├── layouts/          Base.astro
├── pages/            index.astro (ES) y en/index.astro (EN)
├── scripts/          Loader, visor y sistema de animación en motion/
└── styles/           tokens.css, tipografía, base y Liquid Glass
```

**Agregar una foto:** cópiala en `info-mene/imagenes/` y regístrala en `src/data/photos.ts` con título y descripción en los dos idiomas. Astro genera las versiones AVIF/WebP.

## Documentación

- [`PLAN-PORTAFOLIO.md`](PLAN-PORTAFOLIO.md): auditoría, dirección de arte y plan de implementación.
- [Instagram de Menelik](https://www.instagram.com/menelik_ph/): el trabajo y los reels originales.

---

<div align="center">
<sub>Fotografías © Menelik Puerta Herrera. El wordmark usa contornos derivados de <a href="https://github.com/Etcetera-Type-Co/Grandstander">Grandstander</a> (SIL Open Font License 1.1).</sub>
</div>
