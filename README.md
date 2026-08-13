# Karolina Bickel — Advocacia & Estruturação Internacional

Site institucional completo, entregue como HTML/CSS/JS estático (sem etapa de build), para funcionar imediatamente em qualquer hospedagem estática ou servidor tradicional.

## Por que estático em vez de Next.js/React
O briefing pedia Next.js/React/TypeScript. O ambiente usado para gerar esta entrega não tem acesso à internet para instalar pacotes (npm), então um projeto Next.js não poderia ser compilado nem testado aqui. Optou-se por HTML/CSS/JS puro, organizado em componentes visuais equivalentes (header, hero, accordion, forms, footer), 100% funcional, sem dependências externas além do Google Fonts. A estrutura de seções, nomes e conteúdo foi mantida fiel ao briefing para que a portagem para Next.js (App Router) seja direta, se desejado no futuro.

## Estrutura de arquivos
```
/index.html            Página inicial
/sobre.html             Perfil profissional
/atuacao.html           As quatro áreas de atuação, em profundidade
/insights.html          Índice de conteúdo, com filtros e busca
/insight-artigo.html    Exemplo de página de artigo individual
/contato.html           Formulário e canais de contato
/privacidade.html       Política de Privacidade (minuta LGPD)
/termos.html            Termos de Uso (minuta)
/css/style.css          Sistema de design completo (cores, tipografia, componentes)
/js/main.js             Interações: menu, scroll reveal, accordions, formulário, filtros
/images/favicon.svg     Favicon provisório (monograma "K")
/robots.txt, /sitemap.xml, /manifest.json
```

## O que foi assumido (marcado no código)
- **Fotografias**: nenhuma imagem foi fornecida junto ao briefing. Todos os espaços de foto (hero, seção Sobre, seção internacional) estão com placeholders visuais escuros claramente identificados no HTML (texto "FOTO — [descrição] — substituir por fotografia profissional fornecida"). Basta substituir os blocos `.portrait`, `.hero-media`, `.intl-media` por `<img>` reais.
- **Dados de contato**: e-mail usado é `contato@karolinabickel.adv.br` (placeholder). Número de WhatsApp está vazio (`data-number=""` no botão flutuante e `waNumber` vazio no formulário) — o site funciona normalmente, mas o clique no WhatsApp não terá destino até o número ser preenchido em `js/main.js` e nos links `wa.me`.
- **Formulário de contato**: está em modo demonstrativo — valida os campos, monta uma mensagem organizada e (quando o número de WhatsApp for preenchido) oferece um link para continuar a conversa por lá. Não há envio para nenhum servidor porque nenhum backend foi indicado. Para produção, ligue o `<form>` a um endpoint (ex.: Formspree, um backend próprio, ou uma função serverless) e mantenha a validação já implementada.
- **Não foram inventados**: número de OAB, endereço, telefone, anos de experiência, formação, certificações, número de clientes, valores movimentados, resultados, prêmios ou depoimentos. Esses campos aparecem como texto explícito "a confirmar" (Sobre, Contato, Política de Privacidade).
- **Artigos de Insights**: os seis artigos e a página de exemplo são conteúdo editorial de demonstração, sinalizados no próprio `insights.html` como tal. Substitua pelos textos definitivos revisados antes da publicação.
- **Política de Privacidade / Termos**: minutas compatíveis com a LGPD, com trechos `[a confirmar]` que exigem validação jurídica final (nome completo do encarregado de dados, foro, ferramentas de terceiros usadas).

## O que precisa ser confirmado antes de publicar
1. Fotografias profissionais reais (formato recomendado: WebP/AVIF, com crops para mobile e desktop).
2. E-mail, WhatsApp e horário de atendimento oficiais.
3. Endereço de e-mail do encarregado de dados (DPO) para a Política de Privacidade.
4. Textos finais dos artigos de Insights.
5. Domínio final (usado provisoriamente como `karolinabickel.adv.br` no canonical, Open Graph e sitemap).
6. Imagem de Open Graph (`/images/og-cover.jpg`, 1200×630) — ainda não incluída.

## Publicação
Qualquer hospedagem de arquivos estáticos funciona (Vercel, Netlify, Cloudflare Pages, ou um servidor tradicional). Não há passo de build: basta publicar a pasta inteira. Ajuste as URLs absolutas em `robots.txt`, `sitemap.xml` e nas tags `canonical`/Open Graph de cada página para o domínio definitivo.

## Acessibilidade e performance implementadas
- HTML semântico, um único `<h1>` por página, skip link, foco visível, `aria-expanded`/`aria-controls` em accordions, `aria-current` no menu.
- `prefers-reduced-motion` respeitado em todas as animações (ticker, scroll cue, reveals).
- Sem imagens pesadas (placeholders são CSS/gradiente); ao inserir fotos reais, use `srcset`, `loading="lazy"` (exceto hero) e dimensões explícitas para evitar CLS.
- Menu mobile em tela cheia, bloqueio de rolagem de fundo, fechamento por ESC/clique/botão.

**Desenvolvido por MG.**
