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

## SEO técnico incluído

- Title/description exclusivos, canonical, `robots`/`googlebot`, Open Graph e Twitter Cards.
- `HairSalon` JSON-LD com dados reais do studio (nome, endereço, telefone, Instagram).
- `robots.txt` e `sitemap.xml` apontando para a URL do GitHub Pages.
- Preconnect para Google Fonts, `overflow-x: clip`, `img/video { max-width: 100% }` e `prefers-reduced-motion`.

## Publicação

- **GitHub Pages:** em Settings → Pages → Build and deployment → **Source: GitHub Actions**
  (o token de automação não tem permissão para ativar essa opção via API; é um clique no painel).
  O workflow `.github/workflows/pages.yml` publica em
  `https://asafeconecta3-cloud.github.io/believe-beauty-studio/`.
- **Vercel / Netlify / Cloudflare Pages:** aponte o diretório raiz do repositório, sem comando de build.

## Domínio próprio

Ao configurar um domínio, atualize `canonical` em `index.html`, `og:image`/`twitter:image` (URLs absolutas),
o JSON-LD `url` e as URLs em `robots.txt` e `sitemap.xml`.
