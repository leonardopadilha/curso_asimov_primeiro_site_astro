# Artools — Site Institucional

Site institucional da **Artools**, marca de canetas de luxo. Desenvolvido com Astro, apresenta a coleção de produtos com foco em elegância, minimalismo e experiência do usuário.

---

## Tecnologias

| Tecnologia | Uso |
| :--- | :--- |
| [Astro](https://astro.build) | Framework principal — geração de páginas estáticas |
| [Tailwind CSS](https://tailwindcss.com) | Estilização via CDN |
| [Iconify](https://iconify.design) | Ícones via web component (`solar:*`) |
| [GSAP ScrollTrigger](https://gsap.com) | Animação de canvas frame-by-frame no hero |
| [Google Fonts](https://fonts.google.com) | Inter · JetBrains Mono · Space Grotesk · Pinyon Script · Cormorant Garamond |

---

## Estrutura do Projeto

```
/
├── public/
├── src/
│   ├── assets/
│   │   └── products/          # Imagens dos 9 produtos
│   ├── components/
│   │   ├── Header.astro       # Cabeçalho fixo com link ativo por rota
│   │   ├── Footer.astro       # Rodapé
│   │   ├── ButtonPrimary.astro
│   │   ├── ButtonSecondary.astro
│   │   ├── FlashlightCard.astro  # Card com efeito flashlight
│   │   └── ModalAviseme.astro    # Modal de cadastro antecipado
│   └── pages/
│       ├── index.astro        # Página inicial (landing page)
│       ├── sobre.astro        # Catálogo de produtos
│       └── produto/
│           └── [slug].astro   # Página de detalhe do produto (rota dinâmica)
└── package.json
```

---

## Páginas

| Rota | Descrição |
| :--- | :--- |
| `/` | Landing page com hero animado, especificações técnicas e marquee |
| `/sobre` | Catálogo com os 9 produtos em grid, modal "Avise-me" |
| `/produto/[slug]` | Detalhe de cada produto — gerado estaticamente via `getStaticPaths` |

---

## Comandos

Todos os comandos são executados na raiz do projeto:

| Comando | Ação |
| :--- | :--- |
| `npm install` | Instala as dependências |
| `npm run dev` | Inicia o servidor em `localhost:4321` |
| `npm run build` | Gera o build de produção em `./dist/` |
| `npm run preview` | Pré-visualiza o build localmente |

---

## Produtos

A coleção conta com 9 canetas, cada uma com página de detalhe própria:

- Precision Ceramic White
- Brass Heritage Signature
- Carbon Fiber Speedliner
- Obsidian Matte Black
- Minimalist Matte Slate
- Midnight Gold Executive
- Lunar Silver Monolith
- Bronze Artisan Special
- Titanium Stealth Minimalist

---

## Funcionalidades

- **Modal "Avise-me"** — coleta Nome, E-mail e WhatsApp (opcional) com identidade visual de luxo
- **Rota dinâmica** — 9 páginas de produto geradas via `getStaticPaths` a partir de um array de dados
- **Link ativo no header** — detectado via `Astro.url.pathname`
- **Animação hero** — sequência de 192 frames em canvas com GSAP ScrollTrigger
- **Marquee infinito** — faixa com Pinyon Script em fundo preto
