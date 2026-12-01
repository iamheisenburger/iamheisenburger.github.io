---
title: "A Practical Guide to How a Next.js Blog Shows Static Generation"
excerpt: "How static generation works in a Next.js blog: getStaticProps, getStaticPaths, Markdown front matter, build commands, hosting and when to rebuild."
coverImage: "/assets/blog/preview/cover.jpg"
date: "2026-12-01T11:55:03.967Z"
author:
  name: Joe Haddad
  picture: "/assets/blog/authors/joe.jpeg"
ogImage:
  url: "/assets/blog/preview/cover.jpg"
pentraDeliveryKey: "pentra:5897cb08610e690f897a20397b4841362e57f077cd1a627cb6890dcfc2548c49"
---

A statically generated Next.js blog builds each page's HTML once, when you run `next build`, and then serves that HTML on every request instead of rendering it again [1]. The pieces that make this work are `getStaticProps`, `getStaticPaths`, a content source such as Markdown files, and a host that can serve files from a CDN. Next.js Blog Example with Markdown is a demo blog template built with Next.js and Markdown that shows static generation and preview mode; it is a placeholder example, not a real product. This guide walks through the mechanics so you can reproduce the pattern in your own project.

Version note: the behavior below comes from the Next.js Pages Router documentation, whose pages were last updated March 3, 2026 [1][2]. The `getStaticProps` and `getStaticPaths` functions described here belong to the Pages Router [4].

## What static generation means

Static generation is one of two forms of prerendering in Next.js. The difference is when the HTML is produced: with Static Generation the HTML is generated at build time and reused on each request, while with Server-side Rendering it is generated on each request [2].

- **Static generation:** running `next build` produces the page HTML, which is then reused on each request and can be cached by a CDN [1].
- **Server-side rendering:** the page is prerendered on each request, which is slower because a CDN cannot cache it, but the page is always up to date [1].

Next.js prerenders every page by default, and each generated HTML file is paired with the minimal JavaScript that page needs; when the browser loads the page, that JavaScript runs and makes it interactive, a process called hydration [2]. You choose the form per page, so a "hybrid" app can use Static Generation for most pages and Server-side Rendering for others [2].

A simple way to decide is to ask the question the docs pose: can this page be prerendered ahead of a user's request? If yes, choose Static Generation [1]. Blog posts and portfolios are listed among the page types that suit it [1]. Pages that show frequently updated data, where content changes on every request, are a poor fit; for those you can fetch data client-side or use Server-side Rendering [1].

## How static generation works in Next.js

A page with no external data needs nothing extra. Next.js generates a single HTML file per page at build time [1]. A blog needs more, because the post list and each post's content come from outside the page component. Two functions cover those cases [1]:

- **`getStaticProps`** is for pages whose content depends on external data. It is an async function exported from the page file, it runs at build time in production, and it passes fetched data to the page as props. The data can come from the file system, an API, or a database [3].
- **`getStaticPaths`** is for pages whose paths depend on external data, and it is usually used alongside `getStaticProps` [1]. Exported from a dynamic route, it tells Next.js to prerender every path it returns [4].

Rules worth knowing before you write code:

- `getStaticPaths` runs only during the production build, not at runtime [4]. In `next dev` it is called on every request [4].
- `getStaticPaths` must be used with `getStaticProps`, and it cannot be combined with `getServerSideProps` [4].
- It must be exported as a standalone function from a page file, not from a components folder [4].
- `getStaticProps` runs during `next build` for every path that `getStaticPaths` returns [4].
- Param values are case-sensitive: if `WoRLD` is returned, only `WoRLD` matches, not `world` or `World` [5].

Here is a complete dynamic route for blog posts, following the documented pattern. The `https://.../posts` URLs are placeholders for whatever source supplies your posts [5].

```js
// pages/posts/[id].js
export default function Post({ post }) {
  return <h1>{post.title}</h1>
}

// This function gets called at build time
export async function getStaticPaths() {
  // Call an external API endpoint to get posts
  const res = await fetch('https://.../posts')
  const posts = await res.json()

  // Get the paths we want to prerender based on posts
  const paths = posts.map((post) => ({
    params: { id: post.id },
  }))

  // { fallback: false } means other routes should 404
  return { paths, fallback: false }
}

// This also gets called at build time
export async function getStaticProps({ params }) {
  // If the route is like /posts/1, then params.id is 1
  const res = await fetch(`https://.../posts/${params.id}`)
  const post = await res.json()

  // Pass post data to the page via props
  return { props: { post } }
}
```

With `fallback: false`, any path not returned by `getStaticPaths` results in a 404 page, and `next build` builds only the returned paths [5].

## Loading Markdown content for pages

For a Markdown blog, the "external data" is a folder of `.md` files. Because `getStaticProps` can read from the file system at build time [3], the same two functions apply: `getStaticPaths` lists the files in your posts folder and returns one `id` (or slug) per file, and `getStaticProps` reads the matching file for that `id`. The docs list the file system as a valid data source for `getStaticPaths` [4].

Each file has two parts, and each is handled differently:

1. **Front matter.** The metadata block at the top of the file (title, date, and similar fields) is parsed by a front-matter library. The `gray-matter` package parses YAML front matter by default and also supports JSON and TOML, and it returns the parsed front matter as a JSON object in `data` [6]. It does not fail when a file has no front matter [6].
2. **Body.** The remaining Markdown text is converted to an HTML string with a Markdown-to-HTML library, still inside `getStaticProps`.

Return both from `getStaticProps` as props, and the page component renders the title from front matter and the HTML for the body. Because all of this runs at build time, none of the parsing code ships to the browser: `getStaticPaths` code, for instance, is removed from the client-side bundle [4].

## Running the blog example locally

The commands that matter for seeing static generation at work are the Next.js ones:

- `next dev` starts development mode. Here `getStaticPaths` is called on every request, so content edits show up without a rebuild [4].
- `next build` is the step that produces the static HTML. In production, page HTML is generated when you run it [1].

A typical sequence, in a project that defines `dev` and `build` scripts, is:

```bash
npm install
npm run dev
# when you are ready to produce the static pages
npm run build
```

Dependencies are installed once, and `npm run dev` gives you the development server. `npm run build` runs `next build` if the scripts map to it, which is the convention in Next.js projects.

To confirm the static behavior, edit a Markdown file while `next dev` runs, then check that the change appears immediately. After `next build`, the page content is fixed until the next build (or revalidation, covered below), because the HTML is reused on each request [1].

## Deploying the static output

Since statically generated pages are built once and served by a CDN, they are much faster than having a server render the page on every request, which is why the docs recommend Static Generation whenever possible [1]. Statically generated pages can be cached by a CDN with no extra configuration [2]. `getStaticProps` generates both HTML and JSON files, and both can be cached by a CDN [4].

Practical consequences for hosting:

- Any host or CDN that can serve the built files from a build step fits the static pages, because the HTML already exists when a request arrives [1].
- A server rendering step per request is needed only for pages you deliberately choose to server-render, and those cannot be CDN-cached [1].
- Keep client-side data fetching for the parts of a page that cannot be prerendered, such as frequently updated widgets [1].

## Related reading

- [Blog with Markdown: How to Build a Markdown Blog in Next.js](/posts/blog-with-markdown-nextjs)
- [Jamstack Blog: What It Is, Trade-offs, and How to Start](/posts/jamstack-blog-guide)
- [React Static Site Generators Compared: Six Options and How to Choose](/posts/react-static-site-generator)

## Sources

1. [Static Site Generation (SSG)](https://nextjs.org/docs/pages/building-your-application/rendering/static-site-generation)
2. [nextjs.org](https://nextjs.org/docs/pages/building-your-application/rendering)
3. [Pages Router: Static Generation with and without Data](https://nextjs.org/learn/pages-router/data-fetching-with-data)
4. [nextjs.org](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-static-paths)
5. [nextjs.org](https://nextjs.org/docs/pages/api-reference/functions/get-static-paths)
6. [gray-matter - npm](https://www.npmjs.com/package/gray-matter)
