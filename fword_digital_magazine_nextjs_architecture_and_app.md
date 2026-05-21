# F-WORD — Digital Magazine Platform

## Stack
- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS
- Framer Motion
- shadcn/ui
- Supabase (Auth + Database + Storage)
- Sanity CMS (recommended) or Payload CMS
- Vercel Deploy

---

# Project Structure

```txt
fword/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── article/[slug]/page.tsx
│   ├── category/[slug]/page.tsx
│   ├── issue/[slug]/page.tsx
│   ├── about/page.tsx
│   └── admin/page.tsx
│
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── MenuOverlay.tsx
│   │
│   ├── editorial/
│   │   ├── Hero.tsx
│   │   ├── FeaturedArticle.tsx
│   │   ├── ArticleCard.tsx
│   │   ├── CategoryGrid.tsx
│   │   ├── Marquee.tsx
│   │   └── MagazineIssue.tsx
│   │
│   └── ui/
│       ├── Button.tsx
│       └── Typography.tsx
│
├── lib/
│   ├── sanity.ts
│   ├── supabase.ts
│   └── utils.ts
│
├── sanity/
│   ├── schemaTypes/
│   └── sanity.config.ts
│
└── public/
```

---

# Visual Direction

The F-WORD visual identity should follow:

- high fashion editorial aesthetic;
- luxury magazine typography;
- brutalist/minimal grid;
- oversized headlines;
- black & white base palette;
- selective color accents;
- cinematic transitions;
- immersive scrolling.

Typography recommendation:

- Headlines: Bodoni Moda / Cormorant Garamond
- Body: Inter / Suisse Intl

---

# Home Page Structure

## Hero Section
- fullscreen editorial image/video;
- animated title;
- issue number;
- scroll indicator.

## Featured Story
- large split-layout article;
- cinematic hover effect;
- animated image reveal.

## Categories
- Fashion
- Culture
- Art
- Beauty
- Internet
- Society

## Latest Articles
Editorial card grid with:
- category;
- title;
- subtitle;
- author;
- reading time.

## Current Issue
Interactive digital issue section.

## Newsletter
Minimal luxury subscribe section.

---

# CMS Architecture

## Recommended CMS: Sanity

Why:
- excellent visual editor;
- scalable;
- real-time editing;
- image optimization;
- great for editorial publications.

---

# Article Schema

```ts
export default {
  name: 'article',
  title: 'Article',
  type: 'document',
  fields: [
    {
      name: 'title',
      title: 'Title',
      type: 'string'
    },
    {
      name: 'slug',
      title: 'Slug',
      type: 'slug',
      options: {
        source: 'title'
      }
    },
    {
      name: 'coverImage',
      title: 'Cover Image',
      type: 'image'
    },
    {
      name: 'excerpt',
      title: 'Excerpt',
      type: 'text'
    },
    {
      name: 'content',
      title: 'Content',
      type: 'array',
      of: [{ type: 'block' }]
    },
    {
      name: 'category',
      title: 'Category',
      type: 'reference',
      to: [{ type: 'category' }]
    },
    {
      name: 'author',
      title: 'Author',
      type: 'reference',
      to: [{ type: 'author' }]
    },
    {
      name: 'featured',
      title: 'Featured',
      type: 'boolean'
    }
  ]
}
```

---

# Main Homepage Example

```tsx
import Hero from '@/components/editorial/Hero'
import FeaturedArticle from '@/components/editorial/FeaturedArticle'
import CategoryGrid from '@/components/editorial/CategoryGrid'
import Footer from '@/components/layout/Footer'

export default function HomePage() {
  return (
    <main className="bg-black text-white min-h-screen overflow-hidden">
      <Hero />

      <FeaturedArticle />

      <CategoryGrid />

      <section className="px-6 md:px-20 py-32">
        <h2 className="text-5xl md:text-8xl font-serif uppercase tracking-tight">
          Latest Stories
        </h2>
      </section>

      <Footer />
    </main>
  )
}
```

---

# Hero Component

```tsx
'use client'

import { motion } from 'framer-motion'

export default function Hero() {
  return (
    <section className="relative h-screen flex items-center justify-center overflow-hidden">
      <video
        autoPlay
        muted
        loop
        playsInline
        className="absolute inset-0 w-full h-full object-cover"
      >
        <source src="/hero.mp4" type="video/mp4" />
      </video>

      <div className="absolute inset-0 bg-black/40" />

      <motion.div
        initial={{ opacity: 0, y: 80 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 1.2 }}
        className="relative z-10 text-center"
      >
        <p className="uppercase tracking-[0.5em] text-sm mb-4">
          Issue 001
        </p>

        <h1 className="text-7xl md:text-[12rem] leading-none font-serif italic">
          F-WORD
        </h1>
      </motion.div>
    </section>
  )
}
```

---

# Featured Article Component

```tsx
'use client'

import Image from 'next/image'
import Link from 'next/link'
import { motion } from 'framer-motion'

export default function FeaturedArticle() {
  return (
    <section className="grid md:grid-cols-2 min-h-screen border-t border-white/10">
      <div className="relative min-h-[600px]">
        <Image
          src="/fashion.jpg"
          alt="Fashion"
          fill
          className="object-cover"
        />
      </div>

      <motion.div
        initial={{ opacity: 0, x: 50 }}
        whileInView={{ opacity: 1, x: 0 }}
        transition={{ duration: 0.8 }}
        className="flex flex-col justify-center px-8 md:px-20 py-20"
      >
        <p className="uppercase tracking-[0.3em] text-sm mb-6">
          Fashion
        </p>

        <h2 className="text-5xl md:text-7xl font-serif leading-none mb-8">
          Fashion as cultural resistance
        </h2>

        <p className="text-lg text-white/70 max-w-xl mb-10 leading-relaxed">
          Exploring identity, aesthetics and digital culture in a new era.
        </p>

        <Link
          href="/article/fashion-resistance"
          className="border border-white px-8 py-4 uppercase tracking-[0.2em] w-fit hover:bg-white hover:text-black transition-all duration-500"
        >
          Read Story
        </Link>
      </motion.div>
    </section>
  )
}
```

---

# Authentication

Use Supabase Auth:

```bash
npm install @supabase/supabase-js
```

Features:
- admin login;
- editors;
- writers;
- protected routes;
- article drafts.

---

# Recommended Animations

Use Framer Motion for:

- page transitions;
- image reveals;
- cinematic scroll;
- text stagger;
- menu transitions;
- smooth hover states.

---

# Responsive Strategy

Desktop:
- immersive editorial layout;
- split-screen compositions;
- oversized typography.

Mobile:
- stacked content;
- optimized readability;
- swipeable galleries;
- adaptive typography.

---

# SEO Strategy

- dynamic metadata;
- Open Graph images;
- article schema markup;
- semantic headings;
- optimized image loading.

---

# Performance

- next/image;
- lazy loading;
- dynamic imports;
- edge rendering;
- optimized fonts.

---

# Deployment

## Vercel

```bash
npm run build
```

Connect:
- GitHub;
- Vercel;
- Sanity;
- Supabase.

---

# Recommended Extra Features

- dark/light editorial themes;
- audio articles;
- cinematic homepage loader;
- premium members area;
- saved articles;
- issue archive;
- interactive editorials;
- animated typography system.

---

# Full Homepage Implementation Example (Next.js + Tailwind)

```tsx
'use client'

import Image from 'next/image'
import Link from 'next/link'
import { motion } from 'framer-motion'

const featured = [
  {
    title: 'Diabo Veste Prada 2',
    subtitle: 'A moda, o poder e o cerco das Big Techs',
    image: '/focus-1.jpg'
  },
  {
    title: 'Cabelo como política',
    subtitle: 'tranças, dreads e a resistência negra',
    image: '/focus-2.jpg'
  }
]

const articles = [
  {
    title: 'Muito além do look do dia: O que a sua roupa diz sobre a sua idade',
    excerpt: 'Do look diferentão à escolha inteligente.',
    image: '/article-1.jpg'
  },
  {
    title: 'A internet transformou autenticidade em tendência',
    excerpt: 'Numa época em que tudo é conteúdo.',
    image: '/article-2.jpg'
  },
  {
    title: 'O que você veste diz quem você é',
    excerpt: 'Moda, identidade e códigos invisíveis.',
    image: '/article-3.jpg'
  }
]

export default function HomePage() {
  return (
    <main className="bg-black text-white min-h-screen overflow-hidden">
      <header className="fixed top-0 left-0 right-0 z-50 px-6 py-4 flex items-center justify-between bg-black/40 backdrop-blur-md">
        <h1 className="text-3xl font-serif italic">F-WORD</h1>

        <nav className="hidden md:flex gap-3">
          {['Home', 'Editoriais', 'Artigos', 'Guest Writers', 'Sobre nós'].map((item) => (
            <button
              key={item}
              className="bg-red-700 hover:bg-red-600 transition-all px-4 py-2 rounded-full text-sm font-medium"
            >
              {item}
            </button>
          ))}
        </nav>
      </header>

      <section className="relative h-screen rounded-b-[2rem] overflow-hidden border border-red-700 mx-2 mt-2">
        <Image
          src="/hero.jpg"
          alt="Hero"
          fill
          priority
          className="object-cover"
        />

        <div className="absolute inset-0 bg-black/40" />

        <motion.div
          initial={{ opacity: 0, y: 40 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1 }}
          className="relative z-10 flex flex-col justify-center h-full px-6 md:px-20"
        >
          <h2 className="text-[4rem] md:text-[10rem] leading-none font-serif text-white">
            F-WORD
          </h2>

          <div className="max-w-md mt-6">
            <h3 className="uppercase text-xl tracking-wide mb-4">
              Moda como linguagem cultural
            </h3>

            <p className="text-white/80 leading-relaxed">
              Tendências, comportamento e identidade analisados sob uma perspectiva estética, social e digital.
            </p>
          </div>

          <button className="mt-10 bg-red-700 hover:bg-red-600 transition-all px-8 py-4 rounded-full uppercase tracking-widest text-sm w-fit">
            Explorar artigos
          </button>
        </motion.div>

        <div className="absolute bottom-0 left-0 right-0 bg-red-900 py-3 overflow-hidden whitespace-nowrap text-sm uppercase tracking-wider border-t border-red-700">
          <div className="animate-marquee inline-block px-6">
            Fashion — Culture — Internet — Identity — Art — Behavior — Subcultures — Gen Z
          </div>
        </div>
      </section>

      <section className="px-6 md:px-12 py-20">
        <h2 className="text-5xl md:text-7xl italic font-black mb-12">
          Em foco:
        </h2>

        <div className="grid md:grid-cols-2 gap-8 max-w-4xl">
          {featured.map((item) => (
            <motion.article
              whileHover={{ y: -10 }}
              key={item.title}
              className="bg-zinc-100 rounded-[2rem] overflow-hidden text-black"
            >
              <div className="relative h-[420px]">
                <Image
                  src={item.image}
                  alt={item.title}
                  fill
                  className="object-cover"
                />
              </div>

              <div className="p-6">
                <h3 className="text-3xl font-black text-red-800 leading-tight mb-2">
                  {item.title}
                </h3>

                <p className="italic text-xl text-black/80">
                  {item.subtitle}
                </p>
              </div>
            </motion.article>
          ))}
        </div>
      </section>

      <section className="px-6 md:px-12 py-10">
        <h2 className="text-5xl md:text-7xl italic font-black mb-12">
          Artigos:
        </h2>

        <div className="flex flex-col gap-10 max-w-5xl">
          {articles.map((article) => (
            <motion.article
              whileHover={{ scale: 1.02 }}
              key={article.title}
              className="bg-zinc-100 rounded-[2rem] overflow-hidden flex flex-col md:flex-row text-black"
            >
              <div className="relative md:w-[260px] h-[220px] md:h-auto">
                <Image
                  src={article.image}
                  alt={article.title}
                  fill
                  className="object-cover"
                />
              </div>

              <div className="p-8 flex flex-col justify-center">
                <h3 className="text-3xl font-black text-red-800 leading-tight mb-4">
                  {article.title}
                </h3>

                <p className="text-xl text-black/80 leading-relaxed">
                  {article.excerpt}
                </p>
              </div>
            </motion.article>
          ))}
        </div>
      </section>

      <footer className="grid md:grid-cols-3 gap-6 px-6 md:px-12 py-24">
        <div className="bg-red-900 rounded-[2rem] p-8">
          <h2 className="text-5xl font-serif italic mb-6">
            F-WORD
          </h2>

          <p className="text-2xl italic leading-relaxed text-white/90">
            Moda, cultura e comportamento para uma geração moldada pela internet.
          </p>
        </div>

        <div className="bg-red-950 rounded-[2rem] p-8">
          <h3 className="uppercase font-bold mb-6 text-xl">
            Nossa equipe
          </h3>

          <div className="space-y-2 text-white/80 leading-relaxed">
            <p>Natan Barreto — Diretor de conteúdo</p>
            <p>Giulia Vieira — Designer editorial</p>
            <p>Nicole Cortes — Designer editorial</p>
            <p>Victor Oliveira — Estratégista de marketing</p>
          </div>
        </div>

        <div className="bg-red-900 rounded-[2rem] p-8 flex flex-col justify-between">
          <div className="space-y-3 text-xl font-semibold">
            <Link href="#">Home</Link>
            <Link href="#">Editoriais</Link>
            <Link href="#">Artigos</Link>
            <Link href="#">Guest writers</Link>
            <Link href="#">Sobre nós</Link>
          </div>

          <div className="mt-10 text-white/80">
            <p>fword@universo.com</p>
            <p>(61) 99999-9999</p>
          </div>
        </div>
      </footer>
    </main>
  )
}
```

# Final Recommendation

The strongest version of F-WORD is not a conventional blog.

It should behave like:
- a digital fashion publication;
- an immersive editorial experience;
- a cultural platform.

The ideal benchmark references are:

- A Magazine Curated By
- Highsnobiety
- Interview Magazine
- Dazed
- SSAW
- Office Magazine
- NOWNESS
- Kinfolk

