# Protocolo de extensiones Mangarg

Cualquiera puede crear un repositorio de extensiones compatible con Mangarg. Este documento explica el formato.

## Estructura minima

```
tu-repo/
  manifest.json       <- obligatorio
  adapters/
    mi-extension.js   <- uno o mas adapters
```

## manifest.json

El archivo principal que lista todas las extensiones disponibles.

```json
{
  "name": "Nombre de tu repositorio",
  "description": "Descripcion corta",
  "adapters": [
    {
      "id": "mi-extension",
      "name": "Mi Extension",
      "lang": "ES",
      "version": "1.0.0",
      "icon": "ME",
      "iconColor": "#E63946",
      "baseUrl": "https://sitio-manga.com",
      "description": "Description in English",
      "descriptionEs": "Descripcion en espanol",
      "features": ["Manga", "Manhwa"],
      "nsfw": false,
      "adapterUrl": "adapters/mi-extension.js",
      "config": {}
    }
  ]
}
```

### Campos del adapter en manifest.json

| Campo | Tipo | Obligatorio | Descripcion |
|---|---|---|---|
| `id` | string | si | Identificador unico (minusculas, sin espacios) |
| `name` | string | si | Nombre visible para el usuario |
| `lang` | string | si | Codigo de idioma: "ES", "EN", "Multi", etc. |
| `version` | string | si | Version semver (ej: "1.0.0") |
| `icon` | string | si | 2 letras para el icono (ej: "IM") |
| `iconColor` | string | si | Color hex del icono (ej: "#E63946") |
| `baseUrl` | string | si | URL base del sitio fuente |
| `description` | string | si | Descripcion en ingles |
| `descriptionEs` | string | si | Descripcion en espanol |
| `features` | string[] | si | Lista de tags: "Manga", "Manhwa", "Manhua", etc. |
| `nsfw` | boolean | si | Si el contenido es para adultos |
| `adapterUrl` | string | si | Ruta al archivo .js del adapter (relativa al manifest) |
| `config` | object | no | Configuracion extra que se pasa al adapter |

## Archivo adapter (.js)

Cada adapter es un archivo JavaScript que Mangarg ejecuta en un sandbox. El adapter debe ser una funcion que recibe `api` y `config`, y retorna un objeto con los metodos requeridos.

### Formato basico

```javascript
(function(api, config) {
  var BASE = config.baseUrl || 'https://sitio-manga.com';

  return {
    id: config.id || 'mi-extension',
    name: config.name || 'Mi Extension',
    lang: 'es',
    baseUrl: BASE,
    icon: config.icon || 'ME',
    iconColor: config.iconColor || '#E63946',

    // Buscar manga por texto
    search: async function(query, page) {
      // debe retornar: [{ sourceId, slug, title, coverUrl }]
    },

    // Manga populares
    getPopular: async function(page) {
      // debe retornar: [{ sourceId, slug, title, coverUrl }]
    },

    // Ultimas actualizaciones
    getLatest: async function(page) {
      // debe retornar: [{ sourceId, slug, title, coverUrl }]
    },

    // Detalle de un manga
    getMangaDetail: async function(slug) {
      // debe retornar: { slug, title, coverUrl, description, status, genres }
    },

    // Lista de capitulos
    getChapters: async function(mangaSlug) {
      // debe retornar: [{ id, sourceId, mangaSlug, chapterNumber, title, language }]
    },

    // Paginas/imagenes de un capitulo
    getPages: async function(chapterId) {
      // debe retornar: [{ url, index }]
    }
  };
})
```

### Metodos requeridos

#### `search(query, page)` -> MangaResult[]

Busca manga por texto. `page` empieza en 1.

```javascript
// Retorna:
[
  {
    sourceId: 'mi-extension',   // mismo que el id del adapter
    slug: 'one-piece',          // identificador unico del manga en el sitio
    title: 'One Piece',         // titulo visible
    coverUrl: 'https://...'     // URL de la portada (opcional)
  }
]
```

#### `getPopular(page)` -> MangaResult[]

Retorna manga populares. Mismo formato que `search`.

#### `getLatest(page)` -> MangaResult[]

Retorna ultimas actualizaciones. Mismo formato que `search`.

#### `getMangaDetail(slug)` -> MangaDetail

Retorna informacion detallada de un manga.

```javascript
// Retorna:
{
  slug: 'one-piece',
  title: 'One Piece',
  coverUrl: 'https://...',
  description: 'La historia de Luffy...',
  status: 'ongoing',           // 'ongoing', 'completed', 'hiatus', o ''
  genres: ['Accion', 'Aventura']
}
```

#### `getChapters(mangaSlug)` -> Chapter[]

Retorna la lista de capitulos de un manga.

```javascript
// Retorna:
[
  {
    id: 'abc123',              // identificador unico del capitulo
    sourceId: 'mi-extension',
    mangaSlug: 'one-piece',
    chapterNumber: '1',        // numero como string
    title: 'Capitulo 1',
    language: 'es'
  }
]
```

#### `getPages(chapterId)` -> Page[]

Retorna las imagenes de un capitulo para lectura.

```javascript
// Retorna:
[
  { url: 'https://cdn.../page1.jpg', index: 0 },
  { url: 'https://cdn.../page2.jpg', index: 1 },
  // ...
]
```

### Objeto `api` disponible

Mangarg le pasa al adapter un objeto `api` con utilidades para hacer requests:

| Metodo | Descripcion |
|---|---|
| `api.get(url, params)` | GET request, retorna JSON parseado |
| `api.getText(url, params)` | GET request, retorna texto/HTML |
| `api.post(url, body)` | POST request, retorna JSON |

Estos metodos ya manejan CORS y proxies internamente.

### Adapters genericos reutilizables

Para sitios que usan plataformas comunes (Madara, MangaThemesia), se puede crear un adapter generico y reutilizarlo con diferentes configuraciones via el campo `config` del manifest.

Ejemplo: un solo archivo `madara.js` sirve para 20+ sitios diferentes, cada uno con su propio `config`:

```json
{
  "id": "sitio-a",
  "name": "Sitio A",
  "adapterUrl": "adapters/madara.js",
  "config": {
    "baseUrl": "https://sitio-a.com",
    "id": "sitio-a",
    "name": "Sitio A",
    "icon": "SA",
    "iconColor": "#FF5722",
    "lang": "es"
  }
}
```

## Como hostear tu repositorio

### En GitHub (recomendado)

1. Crea un repositorio publico en GitHub
2. Subi `manifest.json` y la carpeta `adapters/`
3. Los usuarios agregan la URL `https://github.com/tu-usuario/tu-repo`
4. Mangarg convierte automaticamente URLs de GitHub a `raw.githubusercontent.com`

### En cualquier servidor

1. Subi los archivos a un servidor web con HTTPS
2. Asegurate de que el servidor permita CORS
3. Los usuarios agregan la URL directa al directorio que contiene `manifest.json`

## Notas importantes

- Los adapters se ejecutan en un sandbox, no tienen acceso al DOM de la app ni a localStorage
- Usa solo `api.get`, `api.getText` y `api.post` para requests — no uses `fetch` directamente en produccion
- El campo `sourceId` en los resultados debe coincidir con el `id` del adapter
- Los slugs deben ser consistentes: el mismo manga siempre retorna el mismo slug
- Los numeros de capitulo deben ser strings, incluso si son numericos ("1", "2.5", "Extra")
