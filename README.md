# Código Viral — página de vendas

Site estático em HTML, CSS e JavaScript. Versão com DM Sans, animações na rolagem, vídeos 3D e garantia legal de sete dias. Não exige npm, framework, banco de dados ou variáveis de ambiente.

## Publicação

1. Crie um repositório no GitHub (ex.: `codigo-viral`).
2. Envie o conteúdo desta pasta, incluindo `index.html`, `vercel.json` e a pasta `assets/`, preservando os caminhos. Não envie apenas o ZIP.
3. Em https://vercel.com/new, importe o repositório. Use um plano adequado para uso comercial (Pro ou Enterprise).
4. Framework Preset: Other. Root Directory: raiz do repositório. Build Command: vazio (sem build). Output Directory: `.`. O arquivo `vercel.json` já declara essas configurações.
5. Clique em Deploy. Abra a URL fornecida e teste o checkout, os vídeos e o cupom no celular.

## Manutenção

- Checkout: https://pay.cakto.com.br/6qcc4io
- Oferta: R$ 45,60; com cupom CYBERDECEMBER: R$ 36,48, até 31/12/2026 às 23h59 (Brasília). Confirme as condições no checkout e atualize o texto promocional após a validade.
- Os vídeos são trechos locais em `assets/`. A fonte DM Sans usa Google Fonts, com fallback de sistema.
- Para editar o visual, altere o CSS dentro de `index.html`; as animações e o botão de copiar cupom usam JavaScript no próprio HTML.
- Para testar localmente: `python -m http.server 8000` e abra http://localhost:8000.
