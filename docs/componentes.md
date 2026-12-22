# Componentes da página

Como funciona cada parte com comportamento próprio. Regras de conteúdo e visual estão em [CODING_STANDARDS.md](../CODING_STANDARDS.md).

## Formulário de orçamento

- Envia por e-mail para **mbvfyacomob@gmail.com** via Web3Forms (`FORM_ENDPOINT` e `WEB3FORMS_KEY` em `assets/js/main.js`). A chave foi criada com esse e-mail em web3forms.com; para trocar o destino, gerar outra chave lá. Trocado do FormSubmit em 20/11/2026 (ele exigia ativação por endereço de site e não ativou o domínio).
- Campos: nome, WhatsApp, e-mail, tipo de comércio, o que precisa, mais o campo-armadilha `_honey` contra spam. Com e-mail preenchido, "Responder" no Gmail vai para o cliente.
- Só redireciona para `obrigado.html` quando o Web3Forms confirma o envio (`success: true`); senão mostra o erro com o WhatsApp.
- Conversão do Google Ads: a página de obrigado tem `data-conversao="formulario"` no `<body>`, e o `main.js` dispara a conversão "Solicitou Orçamento Formulário" uma vez por envio confirmado (códigos em `GOOGLE_ADS`). O formulário deixa uma marca no `sessionStorage`, apagada na leitura: recarregar a página, abri-la direto ou ser robô de spam não conta. No Cloudflare Workers, `/obrigado.html` redireciona para `/obrigado`.

## WhatsApp

Número único na constante `WHATSAPP` em `assets/js/main.js`. Todo link com `data-wa="mensagem"` vira link do WhatsApp com a mensagem pronta.

## Logo

**SVG inline** em `index.html` e `obrigado.html`, recriado a partir da imagem original: textos "mbv" (laranja), "FY" (branco), "AÇO" (branco fino), "mob" (laranja) e a cruz branca, cada peça com a classe `lp-*`.

- Animação de entrada (`.logo-anim.is-anim` em `style.css`, disparada pelo `main.js`): a cruz se desenha e as quatro palavras chegam de lados diferentes (esquerda, cima, baixo, direita) e se encontram; repete ao passar o mouse.
- Tamanho: 160px de largura (132px no celular). A linha horizontal passa um pouco além de "mbv" e "mob" (viewBox `-14 0 228 112`).

## Carrosséis (`[data-marquee]`)

Usados nos depoimentos e na galeria Inspiração. O `main.js` duplica os itens para o movimento contínuo e liga as **setas laranja nos cantos** (`.carousel__seta`), que movem um item por clique. Pausa com o mouse em cima.

- **Depoimentos** (`#depoimentos`): movimento da esquerda para a direita. 10 avaliações copiadas do Perfil da Empresa no Google "MBV Fy AÇO Mob Móveis Industriais" (https://maps.google.com/?cid=6896572141785409282) em 14/11/2026; fotos dos clientes em `assets/img/avaliacoes/`. Texto cortado em 3 linhas com "…" e botão "… Leia mais", que abre o depoimento completo numa janela (`#review-modal`). Carrossel próprio, sem serviço pago (o Trustindex foi descartado porque cobra após 7 dias). Não se atualiza sozinho: para incluir uma avaliação nova, adicionar um `<figure class="review">` e a foto.
- **Inspiração** (`#lojas`): movimento para a direita, 6 fotos enviadas pelo dono em `assets/img/`.

## Antes e depois (`.compare`)

Comparador deslizante: a foto "depois" fica ao fundo e a "antes" é recortada até a barra. O controle é um `<input type="range">` invisível sobre a foto (mouse, toque e teclado), ligado em `main.js`. As fotos são quadradas (1024×1024). Hoje são dois comparadores na mesma seção, cada um com um título `h3`: um estoque (depósito) e "De depósito a loja: material de construção" (`material-construcao-antes.webp` e `material-construcao-depois.webp`, enviadas pelo dono em 18/11/2026). Para adicionar outro, copiar o bloco `.compare` + `.compare__legendas`; o `main.js` já liga todos.

## O que fabricamos (`#produtos`)

Só uma lista simples dos tipos de móveis com um botão de orçamento. Sem catálogo por decisão do dono (ver `PRODUCT.md`): nada de fichas, filtros ou páginas de produto sem pedido.

## Imagens

Todas as imagens ficam em `assets/img/` (copiadas do site antigo em 16/11/2026): primeira dobra `loja-bebidas.webp`, antes e depois `estoque-antes.webp` e `estoque-depois.webp` (1024×1024), ícones `favicon-32.png`, `favicon-192.png` e `apple-touch-icon.png`.

Exceção: a imagem de compartilhamento (`og:image` em `index.html`) ainda aponta para o WordPress, porque precisa de endereço completo com domínio. Quando o domínio estiver definido, colocar a foto em `public/` e trocar o link.
