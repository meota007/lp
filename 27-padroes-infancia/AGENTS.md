# lp-27-padroes-infancia — guia do projeto

Landing page de venda do guia **27 Padrões da Infância** (Sergio Lima Jr., hipnoterapeuta).
Página única em `index.html` (HTML + CSS + JS inline). `index-anterior.html` é a versão antiga preservada. `index-versao-publicada-2026-12-30.html` é a versão publicada antes da reestruturação VTSD de 30/12/2026. **Nunca editar** nenhum dos dois.
Produção: https://lp2.sergiolimajr.com.br/27-padroes-infancia
Repo: `github.com/meota007/lp-27-padroes-infancia`, branch `master`.

## Identidade visual (não mudar sem pedido)

- Conceito "O Mapa": checklist como artefato do hero; paleta terracota `#B9614E`, sálvia `#7BA098`, bordo `#823038`, bege/creme.
- Fontes: **Cormorant Garamond** (H1, H2, preço, números, citações), **Commissioner** (corpo, botões, UI), **Source Code Pro** (eyebrows, `.top-note`, `O MAPA · 27 PADRÕES`, `ROTEIRO ÚNICO · 27x`, `.cur-pill`).
- Motion: só `transform`/`opacity`/`clip-path`, respeitando `prefers-reduced-motion`. Sem parallax, marquee ou pulse infinito.
- Estrutura atual (30/12/2026): `hero`, `paliativo`, `para-quem`, `depoimentos`, `recebe`, `bonus`, `oferta`, `garantia`, `autor`, `faq`, `cta-final`. O bloco de objeções e benefícios foi absorvido nas seções `faq` e `para-quem`.
- Preservar: depoimentos, IDs `oferta`, `btnOferta`, `btnFinal`, `floatCta` e os `data-od-id` das seções atuais.
- Botão flutuante `#floatCta` só aparece depois de 2 viewports, quando a oferta não está visível e nenhum CTA da página está na tela. Sem botão flutuante de WhatsApp.

## Oferta e preço (estado atual)

- **R$ 47** à vista, ou **10x de R$ 5,65** no cartão, com juros.
- Ancoragem: valores dos 4 materiais riscados com `<s>` (R$ 97 guia, R$ 37 checklist, R$ 27 áudio, R$ 47 desafio) e total `<s>R$ 208</s>` — o rótulo "Tudo isso deveria custar:" fica **limpo** em negrito (só o valor é riscado).
- Selo de economia: "São R$ 208 em materiais por R$ 47".
- Garantia de 7 dias: "devolvemos os R$ 47"; canal de suporte `suporte@rise2go.com.br` com link `mailto:` na seção `garantia` e no rodapé.
- Checklist obrigatório ao mudar preço (grep): hero pill ("R$ 47 · acesso imediato"), oferta (ancoragem, preço, parcelado, `price-answer`), seção `garantia`, sub do CTA final, micro da oferta, meta description. Valores antigos (R$ 67, R$ 141, "Pagamento único") não devem sobrar.
- Checkout: `CHECKOUT_URL` e `href` de `btnOferta`/`btnFinal` = `https://pay.kiwify.com.br/dN2rxLV` (JS aplica `target="_blank"` e `rel="noopener"`). O preço exibido precisa bater com o configurado no produto Kiwify.

## Bônus Comunidade WhatsApp (incluído no pacote)

- Seção própria `data-od-id="bonus"`, com H2 "Você não vai atravessar esse processo por conta própria", sub "A Comunidade 27 Padrões no WhatsApp é o apoio que continua depois da compra." e card `.bonus-destaque` com `data-od-id="bonus-comunidade"`.
- Eyebrow "Bônus incluído no pacote" na seção; ícone WhatsApp em bloco bordo no card.
- Título neutro (página também fala com homens): "Comunidade 27 Padrões no WhatsApp: atravessar junto transforma".
- Lead + 3 bullets (troca de experiências, encontros online ao vivo, interação direta com Sergio). Confirmado em 30/12/2026: encontros online ao vivo e interação direta com Sergio são reais. O limite de 100 primeiros acessos foi removido porque era apenas gatilho de urgência, não era real.
- A caixa tracejada informa que a comunidade está incluída no pacote e continua depois da compra; não usar escassez falsa.
- Na oferta, linha sem preço: "Bônus: Comunidade 27 Padrões no WhatsApp" / "Incluído" — não altera total nem economia.

## Imagens, pesos e tokens visuais

- `furadeira.webp` (1152x864, ~56 KB) substitui `furadeira.png` no `index.html`, com `width="1152" height="864"`, `loading="lazy"` e `decoding="async"`. O `furadeira.png` continua na pasta porque `index-anterior.html` ainda aponta para ele e nunca deve ser editado.
- `hero-mesa-manha.webp` (1200x800, ~65 KB, gerada por OpenAI `gpt-image-2`) fica em `.hero-photo-frame`, como faixa inferior dentro do `.visual .frame` do checklist (no desktop) e bloco em fluxo no mobile, sem substituir o checklist interativo.
- `contexto-conversa-noturna.webp` (800x1000, foto gerada por IA via OpenAI `gpt-image-2`) ficou sem uso na página após a remoção da seção `dialogo-negativo`; o arquivo foi mantido na pasta.
- `mockup-produto.webp` (1440x972, composto a partir das páginas reais `ebook-27-padroes-A4-FINAL.html`, `checklist-27-padroes-FINAL.html` e `desafio-21-dias-FINAL.html`, mais card do áudio) fica em `.product-mock`, antes de `.rec-grid` na seção `recebe`.
- Raio padrão: 16 px para cartões, 10 px para blocos internos, 999 px para pílulas, 12 px para botões. Sombra única de cartão: `--shadow-lift: 0 6px 20px rgba(43,33,27,.05)`. Sem a faixa girada "ACESSO IMEDIATO" na oferta (removida por duplicar o eyebrow).

## Objeções (bloco dentro da seção `faq`)

- Quatro cards; o 4º é o de pertencimento/medo — **regra do usuário: o título e o corpo não podem falar de preço, valor, pagamento, investimento ou "PDF"**; só emocional.
- A objeção de preço é respondida dentro da oferta, no bloco `.price-answer` logo acima do CTA ("R$ 47 por um guia é caro."), e não nos cards de objeção.
- Estado atual (título + corpo):
  - Título: **"“Será que isso é para mim?”"**
  - Corpo: "Se você repete o mesmo roteiro no amor, no trabalho ou na família, é para você. Você não precisa lembrar da infância em detalhes nem ler tudo: o checklist mostra os seus 3 padrões dominantes e cada um tem um primeiro passo pequeno, de poucos minutos, para aplicar no mesmo dia. Um padrão por vez, no seu ritmo."
- Histórico do título: "R$ 47 por um PDF?" → "Vale mesmo o investimento?" → "E se eu pagar e continuar igual?" → "Será que isso é para mim?" (atual). Não reverter.

## Copy, tracking e integrações

- PT-BR, tom acolhedor e direto; evitar gênero marcado ("meninas"/"meninos") — página fala com homens e mulheres. Desafio = "Desafio 21 Dias Fora do Automático" (não "plano" nem "Desafio 21 dias").
- Suporte: `suporte@rise2go.com.br` (link `mailto:` na garantia e no rodapé).
- GTM `GTM-TD6R7HW`: script o mais cedo possível no `<head>` e `<noscript><iframe>` logo no início do `<body>`. O warning de Meta Pixel duplicado no console (`803049070732781`) é externo/esperado.
- Personalização de link de checkout via JS (`CHECKOUT_URL`) deve manter fallback no `href` do HTML.

## Git e publicação

- Antes de commitar/pushar: `git fetch origin` — outras sessões/committers também mandam para `master` (ex.: commits de FAQ). Se o remoto andou, `$env:GIT_EDITOR='true'; git rebase origin/master`.
- **Push sem diálogo interativo** (o `git push` normal pode falhar com `could not read Username for 'https://github.com'` porque tenta abrir prompt):
  ```powershell
  $env:GIT_TERMINAL_PROMPT='0'; git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push origin master
  ```
- Confirmar sempre: `git rev-parse HEAD` == `git rev-parse origin/master`.
- Preview local: `python -m http.server 8127` dentro da pasta e abrir no navegador; aguardar ~2,5 s para as animações de reveal assentarem antes do screenshot. Parar o servidor ao final.

## Armadilhas (aprendidas na sessão)

- PowerShell 5.1 não aceita `GIT_EDITOR=true git ...` (trata como comando). Use `$env:GIT_EDITOR='true';` antes.
- No shell do harness, evitar `&&`, here-doc e JSON inline como argumento de executável nativo (aspas são comidas). Preferir `edit`/`write` e scripts em arquivo.
- Alterou `index.html` de forma relevante? Validar no navegador (console sem erros + screenshot desktop/mobile) antes de commitar.
- O servidor de preview em background é cancelado quando o harness reinicia — não é falha do projeto.
