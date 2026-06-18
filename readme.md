VUE + NUXT

Ниже — минимальная, но рабочая и расширяемая структура SSR-приложения на Nuxt 3 для динамических страниц.

### Структура проекта

nuxt-dynamic-pages/
├─ app.vue
├─ nuxt.config.ts
├─ pages/
│  ├─ index.vue
│  └─ page/
│     └─ [slug].vue
├─ layouts/
│  └─ default.vue
├─ composables/
│  ├─ usePageContent.js
│  └─ useSeo.js
├─ server/
│  ├─ api/
│  │  └─ pages/
│  │     └─ [...slug].get.js
│  └─ utils/
│     └─ page-repository.js
├─ content/
│  └─ pages/
│     ├─ about.json
│     ├─ products/
│     │  └─ 1.json
│     └─ blog/
│        └─ hello-world.json
└─ components/
   └─ ContentRenderer.vue

Роль ключевых частей
- pages/
Маршрутизация Nuxt по файлам.
pages/page/[slug].vue — динамический маршрут для URL вида /page/about.
Если нужен путь любой глубины (/products/1, /blog/hello-world) — лучше использовать pages/[...slug].vue (см. ниже, как адаптировать).
- server/api/
SSR-safe серверные эндпоинты.
Тут читаем данные из файлов/CMS/БД и возвращаем страницу + SEO.
- composables/
Переиспользуемая логика: загрузка контента и применение SEO (useHead).
- layouts/
Общий каркас: header/footer/контейнер/навигация.
- app.vue
Точка входа UI (NuxtLayout + NuxtPage).
- nuxt.config.ts
SSR, runtime config, Nitro cache rules, базовые production-настройки.

### Пример данных страницы (JSON)
content/pages/about.json

{
  "slug": "about",
  "title": "О нас",
  "description": "Кратко о компании",
  "seo": {
    "title": "О нас — MySite",
    "description": "Узнайте больше о нашей компании",
    "ogImage": "https://example.com/og/about.jpg",
    "twitterCard": "summary_large_image"
  },
  "content": {
    "type": "html",
    "html": "<h1>О нас</h1><p>Текст страницы...</p>"
  }
}

content/pages/products/1.json

{
  "slug": "products/1",
  "title": "Товар #1",
  "description": "Описание товара",
  "seo": {
    "title": "Товар #1 — MySite",
    "description": "Купить товар #1",
    "ogImage": "https://example.com/og/product-1.jpg",
    "twitterCard": "summary_large_image"
  },
  "content": {
    "type": "html",
    "html": "<h1>Товар #1</h1><p>Описание и цена...</p>"
  }
}

### Серверный слой: получение страницы

server/utils/page-repository.js

import { promises as fs } from 'node:fs'
import { join } from 'node:path'

const CONTENT_ROOT = join(process.cwd(), 'content/pages')

export async function getPageBySlug(slug) {
  // slug: "about" или "products/1"
  const filePath = join(CONTENT_ROOT, `${slug}.json`)

  try {
    const raw = await fs.readFile(filePath, 'utf-8')
    const page = JSON.parse(raw)
    return page
  } catch (e) {
    if (e.code === 'ENOENT') return null
    throw createError({ statusCode: 500, statusMessage: 'Content read error' })
  }
}

server/api/pages/[...slug].get.js

import { getPageBySlug } from '../../utils/page-repository'

export default defineEventHandler(async (event) => {
  const slugParts = event.context.params?.slug || []
  const slug = Array.isArray(slugParts) ? slugParts.join('/') : slugParts

  const page = await getPageBySlug(slug)

  if (!page) {
    throw createError({ statusCode: 404, statusMessage: 'Page not found' })
  }

  // Можно добавить ETag/Cache-Control при интеграции с CDN
  setHeader(event, 'Cache-Control', 'public, s-maxage=60, stale-while-revalidate=300')

  return page
})

### Composables: загрузка + SEO

composables/usePageContent.js

export function usePageContent(slug) {
  return useAsyncData(
    `page:${slug}`,
    () => $fetch(`/api/pages/${slug}`),
    {
      server: true,
      lazy: false
    }
  )
}

composables/useSeo.js

export function useSeo(page) {
  const seoTitle = page?.seo?.title || page?.title || 'MySite'
  const seoDescription = page?.seo?.description || page?.description || ''
  const ogImage = page?.seo?.ogImage || 'https://example.com/default-og.jpg'
  const twitterCard = page?.seo?.twitterCard || 'summary'

  useHead({
    title: seoTitle,
    meta: [
      { name: 'description', content: seoDescription },

      { property: 'og:title', content: seoTitle },
      { property: 'og:description', content: seoDescription },
      { property: 'og:image', content: ogImage },
      { property: 'og:type', content: 'website' },

      { name: 'twitter:card', content: twitterCard },
      { name: 'twitter:title', content: seoTitle },
      { name: 'twitter:description', content: seoDescription },
      { name: 'twitter:image', content: ogImage }
    ]
  })
}

### Динамический роут /page/[slug]
pages/page/[slug].vue

<script setup>
const route = useRoute()
const slug = route.params.slug

const { data: page, pending, error } = await usePageContent(slug)

if (error.value?.statusCode === 404) {
  throw createError({ statusCode: 404, statusMessage: 'Страница не найдена' })
}
if (error.value) {
  throw createError({ statusCode: 500, statusMessage: 'Ошибка загрузки страницы' })
}

useSeo(page.value)
</script>

<template>
  <section>
    <div v-if="pending">Загрузка...</div>

    <article v-else-if="page">
      <h1>{{ page.title }}</h1>
      <p v-if="page.description">{{ page.description }}</p>

      <!-- Вариант 1: HTML из CMS/JSON -->
      <div v-if="page.content?.type === 'html'" v-html="page.content.html" />

      <!-- Вариант 2: рендер через компонент -->
      <ContentRenderer v-else :content="page.content" />
    </article>
  </section>
</template>

### Важно: URL вида /products/1, /blog/hello-world

Для таких URL лучше сделать catch-all:
pages/[...slug].vue
в коде:

  const slug = Array.isArray(route.params.slug)
    ? route.params.slug.join('/')
    : route.params.slug

Тогда Nuxt автоматически обработает любую новую страницу через один файл.

### Layout, app, config

layouts/default.vue

<template>
  <div>
    <header class="container">MySite</header>
    <main class="container">
      <slot />
    </main>
    <footer class="container">© {{ new Date().getFullYear() }}</footer>
  </div>
</template>

app.vue

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

nuxt.config.ts

export default defineNuxtConfig({
  ssr: true,
  devtools: { enabled: false },

  routeRules: {
    // SSR + edge cache (через Nitro/CDN)
    '/api/pages/**': {
      cache: { maxAge: 60, swr: true }
    }
  },

  runtimeConfig: {
    // private keys for CMS/DB
    cmsToken: process.env.CMS_TOKEN,
    public: {
      siteUrl: process.env.NUXT_PUBLIC_SITE_URL || 'https://example.com'
    }
  }
})

### Как добавлять страницы без перезапуска

Рабочие варианты:
- JSON-файлы (как в примере):
добавили content/pages/blog/new-post.json → URL доступен сразу (/[...slug] + API чтение файла).
- База данных:
API читает по slug из таблицы pages.
- Headless CMS (Strapi, Contentful, Sanity):
API дергает CMS по slug, можно включить webhook-инвалидацию кэша.

Nuxt не требует пересборки для SSR-роутов, если маршрут обрабатывается динамически ([slug]/[...slug]) и контент приходит во время запроса.

### Production-практики (минимум, но полезно)

- Кэширование:
routeRules + Cache-Control/SWR.
- Ошибки:
404 для отсутствующего slug, 500 для сбоев источника данных.
- Безопасность:
если используете v-html, санитизируйте HTML (например, на сервере).
- Наблюдаемость:
логируйте ошибки API (Sentry/логгер).
- Масштабирование:
абстрагируйте репозиторий (page-repository) — легко сменить JSON на CMS/БД.

Если хочешь, могу сразу дать готовый вариант именно под pages/[...slug].vue (без /page/ префикса), чтобы URL были ровно как в твоих примерах: /about, /products/1, /blog/hello-world.
