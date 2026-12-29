# Sistemas de Domingos Barroso Neto — página de vendas (site para o Google)

Página estática de vendas com os 7 sistemas de Domingos Barroso Neto em três áreas —
previdência (PrevTech: simulador de aposentadoria, atendimentos, portal do informe de rendimentos — antigo Emissão de DIRF —, diligências do TCE,
protocolos e ofícios), saúde (Estoque de Farmácia) e agricultura (AgriGov Digital) — feita para
aparecer nas buscas do Google e levar o visitante para o WhatsApp (demonstração de 10 minutos)
ou para o Mercado Livre. É o link único para a bio do Instagram @prevtech.sistemas.

## Arquivos

- `index.html` — página completa, autossuficiente (CSS inline, sem dependências externas)
- `logo.png` — logo original da PrevTech
- `robots.txt` — libera a indexação e aponta o sitemap
- `sitemap.xml` — mapa do site para o Google

## Como publicar no GitHub Pages (passo a passo)

1. No GitHub, criar um repositório **público** chamado `prevtech-sistemas`
   (sem README, sem .gitignore — repositório vazio).
2. Liberar o acesso da Muse ao repositório novo:
   GitHub → Settings → Applications → Meta Muse AI → Configure →
   Repository access → marcar `prevtech-sistemas` (sem desmarcar os outros).
3. A Muse envia os arquivos desta pasta (`index.html`, `logo.png`, `robots.txt`, `sitemap.xml`)
   para a branch `main` do repositório.
4. No repositório, abrir **Settings → Pages** e configurar:
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)**
   - Clicar em **Save**.
5. Aguardar 1–3 minutos e abrir: https://domingos-neto.github.io/prevtech-sistemas/
   (se der 404 nos primeiros minutos, é a publicação em andamento — esperar e recarregar).
6. Conferir no celular: hero, os 7 sistemas com preço, botões de WhatsApp e Mercado Livre.

## Depois de publicar (para o Google encontrar mais rápido)

- Cadastrar o endereço no **Google Search Console** e enviar o `sitemap.xml`
  (https://domingos-neto.github.io/prevtech-sistemas/sitemap.xml).
- Colocar o link da página na bio do Instagram @prevtech.sistemas e nas respostas rápidas do WhatsApp.
- Compartilhar o link nas prospecções: quem recebe pode ver todos os sistemas e preços de uma vez.

## Observações

- Endereço canônico já configurado na página: https://domingos-neto.github.io/prevtech-sistemas/
  Se o nome do repositório mudar, atualizar `canonical`, Open Graph, JSON-LD, `robots.txt` e `sitemap.xml`.
- Preços exibidos: Pix direto (Simulador Pro R$ 349, Atendimentos R$ 199, Portal do Informe de Rendimentos R$ 249,
  Diligências do TCE R$ 349, Protocolos e Ofícios R$ 199, Estoque de Farmácia R$ 249,
  AgriGov Digital R$ 349 — todos por ano) e valores do Mercado Livre.
- AgriGov Digital sem botão de Mercado Livre por enquanto (anúncio pausado aguardando
  reativação); adicionar o link quando reativar.
- WhatsApp: https://wa.me/5588988487215 (mensagens pré-preenchidas por sistema).
