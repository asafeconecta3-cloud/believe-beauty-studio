# Studio Believe — versão independente no GitHub

Site do **Studio Believe Cabeleireiro** (Guarulhos / SP), espelhado a partir da versão publicada em
`https://believe-beauty-studio.lovable.app` para permitir edição e publicação **pelo GitHub, sem consumir créditos do Lovable**.

## O que está aqui

- `index.html` — HTML completo (SSR) da versão publicada, sem o selo/telemetria do Lovable, com todos os caminhos de mídia e estilos apontando para arquivos locais.
- `assets/` — CSS, bundles JS, logo, fotos WebP, favicon e imagem OG (tudo local, sem depender de `/__l5e/` do Lovable).
- `.github/workflows/pages.yml` — publicação automática via **GitHub Pages** a cada push em `main`.

## Como editar

1. Edite `index.html` (conteúdo, textos, metatags SEO, links) e `assets/styles-R0A77rTi.css` (visual).
2. Teste localmente: `npx serve .` ou `python -m http.server 8080`.
3. `git add . && git commit -m "..." && git push origin main`.

> Nota: este é o build publicado (HTML + CSS + JS), não o código-fonte TSX original do projeto Lovable.
> Para alterações estruturais profundas em React, vale migrar para um projeto Vite/React-editorial no futuro.

## Publicação

- **GitHub Pages:** habilite em Settings → Pages → Source: GitHub Actions. O workflow publica em
  `https://asafeconecta3-cloud.github.io/believe-beauty-studio/`.
- **Vercel / Netlify / Cloudflare Pages:** aponte o diretório raiz do repositório, sem comando de build.

## Domínio próprio

Ao configurar um domínio, atualize `og:image` e `twitter:image` em `index.html` para a URL absoluta do novo domínio e adicione canonical + sitemap/robots.
