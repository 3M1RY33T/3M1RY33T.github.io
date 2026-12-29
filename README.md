# [<img src="assets/svg/favicon.svg" alt="" width="50" height="50" align="center"/>Website](https://3m1ry33t.github.io/)

My personal portfolio and technical blog. This website is where I present my software projects, write about what I am building, and keep a public record of technical updates, releases, experiments, and engineering notes.

## What This Site Is

The site is a portfolio, blog, and lightweight product journal. It is focused on the kinds of work I do most often: mobile development, backend tooling, static-site infrastructure, developer tools, and practical software engineering.

The homepage introduces my work, featured projects, technical skills, recent posts, and contact information. The blog is where I publish project updates, release notes, implementation details, and notes from ongoing work.

## What I Share Here

- Project releases and changelogs.
- Technical notes from things I am building or improving.
- Mobile, web, backend, and tooling experiments.
- Updates about my open-source projects.
- Practical writeups about deployment, infrastructure, and product polish.
- Portfolio updates as the site itself evolves.

## Website Features

- Responsive portfolio homepage with project cards and skill icons.
- Categorized skills section covering languages, mobile development, web development, backend/systems, databases, and cloud/dev services.
- Featured recent posts on the homepage.
- Social-feed style blog page with expandable posts.
- Wider desktop blog layout that uses available screen space while keeping mobile compact.
- Two-column desktop post previews when a post includes media.
- Single-image and image-slider previews inside the blog feed.
- Swipe/drag support for image sliders on mobile and tablet viewports.
- Individual post pages for longer articles and release notes.
- Post likes and moderated comments powered by [`urthreads`](https://github.com/3M1RY33T/urthreads).
- Static admin dashboard for managing engagement data.
- Compact, themed code blocks for technical posts.
- Theme-aware favicon and visual polish across the blog feed.

## Featured Areas

**Projects**

The project section highlights software I have built or actively maintain, including tooling, services, mobile apps, and open-source work.

**Blog**

The blog is used for release posts, technical updates, infrastructure notes, and project retrospectives. Recent posts include updates about LookIn (formerly Tensor Serve) and the integration of urthreads into this portfolio.

**Skills**

The skills section reflects the technologies I work with across mobile development, backend systems, web development, databases, and cloud/dev tooling.

**Engagement**

The blog supports likes and moderated comments without requiring visitor accounts. That system is powered by urthreads, my self-hosted static-site engagement service for Cloudflare Workers and D1.

## External Blog Posts

The site can pull Jekyll posts from another public GitHub repository at build time. Set these GitHub Actions variables or secrets in this repository:

- `BLOG_POSTS_REPOSITORY`: public repository in `owner/repo` format. This site defaults to `3M1RY33T/MyBlog`.
- `BLOG_POSTS_REF`: branch or tag to read from. Defaults to `main`.
- `BLOG_POSTS_PATH`: directory containing the post files. Defaults to the repository root.

The external repository should contain normal Jekyll post files, such as `2026-05-28-my-post.md` or `_posts/2026-05-28-my-post.md`, with front matter. During the Pages build, `scripts/sync_external_posts.rb` copies those files into this site's `_posts` directory before Jekyll runs.

Referenced post assets are copied too. Put images and icons in the external repository with the same paths used by the posts, such as `assets/img/example.png` or `assets/svg/github.svg`, and reference them as `/assets/img/example.png` in the post body.

The Pages workflow also runs on a six-hour schedule and supports a `blog-posts-updated` `repository_dispatch` event, so the post repository can trigger a rebuild immediately after publishing.

## Built With

- Jekyll
- GitHub Pages
- HTML, CSS, and vanilla JavaScript
- Cloudflare Workers and D1
- [`urthreads`](https://github.com/3M1RY33T/urthreads)

## Live Site

- Website: https://3m1ry33t.github.io
- Blog: https://3m1ry33t.github.io/blog/

## About The Repository

This repository contains the source for my personal website. The content, branding, blog posts, images, service URLs, and dashboard configuration are specific to my portfolio.

You may use the website code, layout, and structure as a template for your own portfolio or blog, but not my personal information, written content, images, branding, posts, project descriptions, service URLs, or deployment configuration. Replace those parts before publishing your own version. See `LICENSE` for details.
