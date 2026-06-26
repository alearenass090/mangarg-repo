# mangarg-repo

Repositorio de extensiones para [Mangarg](https://github.com/alearenass090/mangarg).

Este es un proyecto **independiente**. No forma parte de la aplicacion Mangarg. Es un repositorio de extensiones mantenido por la comunidad.

## Como funciona

Mangarg es un lector de manga que soporta extensiones externas. Cualquier persona puede crear un repositorio compatible y compartirlo.

Este repositorio es solo uno de los posibles. Puede desaparecer, puede aparecer otro. La aplicacion sigue funcionando sin ningun repositorio — es solo un lector.

## Estructura

```
mangarg-repo/
  manifest.json          <- lista de extensiones disponibles
  adapters/
    inmanga.js           <- adapter para InManga
    zonatmo.js           <- adapter para TuMangaOnline
    madara.js            <- adapter generico Madara (multiples sitios)
    mangathemesia.js     <- adapter generico MangaThemesia
    ...
```

## Como agregar este repositorio a Mangarg

1. Abri Mangarg
2. Anda a **Extensiones** > **Repos**
3. Pega esta URL: `https://github.com/alearenass090/mangarg-repo`
4. Toca **Agregar**
5. Las extensiones aparecen en "Buscar extensiones"

## Como crear tu propio repositorio

Lee [PROTOCOLO.md](PROTOCOLO.md) para la especificacion completa del formato.

## Extensiones incluidas

| Nombre | Tipo | Idioma |
|---|---|---|
| InManga | Manga | ES |
| TuMangaOnline | Manga, Manhwa | ES |
| MangaOni | Manga, Manhwa | ES |
| HeavenManga | Manga | ES |
| MangaDex | Multi-idioma | Multi |
| Comick | Multi-idioma | Multi |
| + 23 sitios mas via Madara y MangaThemesia | Manga, Manhwa | ES |

## Licencia

Uso libre. Las extensiones son scripts que parsean sitios web publicos. No alojan ni distribuyen contenido.
