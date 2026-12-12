Ajuste o componente @src/layouts/Layout.astro para receber as props title, description e canonicalURL. Crie fallbacks genéricos da marca ArtTools caso a página não envie dados. Adicione as tags <title>, <meta name="description">, o <link rel="canonical"> dinâmico e o <link rel="icon" href="/favicon.svg"> no <head>

-------

"Atualize as 3 páginas do projeto para passar as props de SEO para o <Layout>: 

index.astro: Título focado na apresentação da caneta e proposta de valor, o mesmo para descrição 

página2.astro: Título e descrição sobre a coleção completa da ArtTools.

página3.astro: Título focado na caneta específica e na chamada para o formulário de aviso de estoque ('Avise-me'). O mesmo para descrição"

-------

"Atualize o Layout.astro para aceitar uma prop opcional image. Se image não for passada, use a imagem padrão {imagem}.

Adicione no <head> todas as metas tags do Open Graph (og:title, og:description, og:image, og:url, og:type="website") e Twitter Cards (twitter:card="summary_large_image").

Lembre-se de converter o caminho da imagem em uma URL absoluta usando Astro.site ou Astro.url."

-------

"Passe a prop image personalizada nas 3 páginas da ArtTools:

index.astro: Foto da caneta ArtTools em destaque (/images/og-hero.jpg).

modelos.astro: A caneta {image}.

produto.astro: Foto em detalhe da caneta {imagem da caneta específica do detalhe}"
