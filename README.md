# Gerador de QR Code

Gerador de QR Code gratuito, sem anúncios, que roda 100% no navegador. Sem servidor, sem rastreamento, sem requisições externas.

## Arquivos

- `index.html` — o app inteiro (interface + lógica de geração, CSS/JS inline)
- `qrcode.js` — biblioteca [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v1.4.4 (MIT, de Kazuhiko Arase), vendorizada
- `_headers` — headers para Cloudflare Pages (ignorado pelo GitHub Pages); o CSP bloqueia qualquer conexão externa

## Funcionalidades

- Geração ao vivo enquanto digita, com link padrão pré-preenchido
- Download em PNG (256–2048 px), SVG e copiar para a área de transferência
- Nível de correção de erros selecionável (L/M/Q/H)
- Tema claro/escuro segue a preferência do sistema

## Hospedagem

Funciona em qualquer host estático (GitHub Pages, Cloudflare Pages, etc.) — são só arquivos estáticos, sem build.

Localmente: abra o `index.html` no navegador, ou `python3 -m http.server 8000`.
