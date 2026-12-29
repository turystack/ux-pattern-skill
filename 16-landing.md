# Landing page

> **Contexto necessário**: para quem é a página (um público ou vários), qual é a **uma** ação que ela pede (baixar, criar conta, assinar, falar com vendas), o que a pessoa precisa saber para tomar essa decisão, e o que acontece depois do clique.

Landing é uma página de **convencer e converter**: em poucos segundos a pessoa entende o que é, para quem é e o que fazer. É **superfície pública** — responsiva e desenhada a partir do celular (`RSP-1`), com toques de 44 pt no celular (`RSP-4`). Diferente do app de gestão, ela pode ter fotografia, tipografia de display e ritmo de seções; o que não muda são as leis de texto, contraste e estado.

## Anatomia

1. **Cabeçalho:** logo à esquerda, até 4–5 links de seção, "Entrar" (terciário) e **o** CTA principal à direita. Ao rolar, fixa com fundo sólido; sobre foto, o fundo garante contraste (`AXS-9`).
2. **Hero:** título de uma ideia, linha de apoio de até três frases curtas, **um** CTA primário (e no máximo um secundário em contorno), e uma prova rápida (o que o produto faz em três palavras, nota da loja, logos). Em celular, o título não passa de três linhas.
3. **Para quem é:** quando há públicos diferentes, uma seção que separa cada um (com "Saiba mais" levando à página do público).
4. **Recursos:** blocos alternando texto e **print real do produto**; cada bloco com título-benefício, uma frase e, se houver, link para aprofundar.
5. **Prova social:** depoimentos, números ou logos — reais, com nome e contexto.
6. **Preço** (quando a página vende): os ciclos lado a lado no desktop e empilhados no celular, economia em dinheiro, recorrência escrita, e **um botão em cada opção** que leva ao checkout com o ciclo escolhido.
7. **FAQ:** acordeão, um item aberto por vez, perguntas que removem a última objeção; contato clicável ao lado.
8. **CTA de fechamento:** repete **a mesma** ação do hero, com **o mesmo** rótulo.
9. **Rodapé:** colunas de links agrupados, legais (termos, privacidade, exclusão de conta), idioma, redes; texto fino com contraste suficiente.

## Regras

- **Uma ação, um rótulo.** O CTA primário tem o mesmo verbo em todo o site ("Baixar grátis" no hero, no cabeçalho e no fechamento). Rótulos diferentes para a mesma ação fazem a pessoa duvidar se é a mesma coisa.
- **Um CTA por dobra.** Nunca dois blocos de chamada empilhados (fechamento + "Pronto para começar?" do rodapé); escolha um.
- **Texto sobre foto tem contraste medido** (`AXS-9`): escureça a foto ou ponha o texto sobre área lisa. Cabeçalho translúcido sobre céu claro reprova.
- **Títulos em caixa alta são estilo** (`TXT-4`), e a entrelinha comporta acentos ("TRÊS", "NÃO", "COMPETIÇÕES") sem encostar na linha de cima.
- **Print do produto é real**, nunca placeholder ("1170×2532"); se o print não existe ainda, a seção espera.
- **Preço com botão:** cada cartão de plano tem a sua ação; a pessoa não rola três seções para achar "Assinar".
- **Layout responsivo de verdade:** no celular as colunas empilham na ordem de leitura, imagens cortam pelo foco, nada fica com metade da tela vazia no desktop.
- **Menu do celular cobre a tela inteira** (ou escurece o resto), fecha com ✕ e Esc, e leva o CTA principal no fim.
- **Links e formulários são estados:** copiar código mostra "Copiado" em texto (não só um ícone de 16 px); formulário de contato/newsletter tem vazio, validação, enviando, sucesso e erro.
- **404 é do site:** mesma marca, mesmo idioma, cabeçalho, e caminho de volta ("Ir para o início"). Nunca a página padrão do framework.
- **Páginas legais** têm data de "última atualização", índice com âncoras e não terminam com CTA de venda.
- **Formatação pela plataforma** (`TXT-8`): preço com moeda e período, datas por extenso no idioma.

## Estados

Menu aberto · cabeçalho fixo após rolar · FAQ com item aberto · formulário (vazio, validação, enviando, sucesso, erro) · código/link copiado · convite válido, inexistente, inválido e serviço fora (sempre com caminho) · 404.

## Recuse

- Cabeçalho sem contraste sobre a foto do hero.
- Rótulos diferentes para a mesma ação ("Baixar grátis", "Entrar no …", "Criar minha conta").
- Dois CTAs de fechamento empilhados.
- Cartões de preço sem botão.
- Menu do celular cobrindo meia tela, com o conteúdo cortado logo abaixo.
- 404 padrão do framework, em outro idioma e sem caminho de volta.
- Metade da largura vazia em blocos de recurso no desktop.
- Acentos de título em caixa alta encostando na linha de cima.
- Página legal sem data de atualização.

## Exemplos

Hero com um CTA, texto de apoio curto e prova rápida — desktop e celular.

![Desktop · hero-photo-single-cta](examples/landing/desktop/hero-photo-single-cta.webp) ![Celular · hero-photo-single-cta](examples/landing/mobile/hero-photo-single-cta.webp)

Cabeçalho fixo com fundo sólido depois de rolar.

![Desktop · header-sticky-scrolled](examples/landing/desktop/header-sticky-scrolled.webp)

Para quem é, com ação direta (lojas).

![Desktop · audience-intro-store-buttons](examples/landing/desktop/audience-intro-store-buttons.webp)

Recurso com print real do produto e "Saiba mais"; trilho lateral fixo que acompanha a rolagem.

![Desktop · feature-product-shot](examples/landing/desktop/feature-product-shot.webp)

![Desktop · feature-sticky-rail](examples/landing/desktop/feature-sticky-rail.webp)

Onde e como se assina (condições claras antes do clique).

![Desktop · pricing-where-to-buy](examples/landing/desktop/pricing-where-to-buy.webp)

FAQ com um item aberto e contato clicável.

![Desktop · faq-one-open](examples/landing/desktop/faq-one-open.webp) ![Celular · faq-one-open](examples/landing/mobile/faq-one-open.webp)

Fechamento com a ação principal.

![Desktop · closing-cta](examples/landing/desktop/closing-cta.webp)

Código de convite com cópia: o retorno aparece escrito, "Copiado".

![Desktop · invite-referral-code](examples/landing/desktop/invite-referral-code.webp)

**Anti-exemplos (não copie):**

Cabeçalho translúcido sem contraste sobre a foto.

![Desktop · header-over-photo](examples/landing/desktop/header-over-photo.webp)

Ciclos de preço sem botão em cada opção (a estrutura de economia e recorrência está certa).

![Desktop · pricing-cycles-no-button](examples/landing/desktop/pricing-cycles-no-button.webp) ![Celular · pricing-cycles-stacked](examples/landing/mobile/pricing-cycles-stacked.webp)

Segundo CTA de fechamento empilhado no rodapé.

![Desktop · footer-second-cta](examples/landing/desktop/footer-second-cta.webp) ![Celular · footer-second-cta](examples/landing/mobile/footer-second-cta.webp)

Menu do celular cobrindo só meia tela, com o hero cortado embaixo.

![Celular · mobile-menu-half-screen](examples/landing/mobile/mobile-menu-half-screen.webp)

404 padrão do framework: outro idioma, sem marca, sem caminho de volta.

![Desktop · not-found-default](examples/landing/desktop/not-found-default.webp)

Página legal sem data de atualização e sem índice.

![Desktop · legal-no-date-no-toc](examples/landing/desktop/legal-no-date-no-toc.webp)

## Antes de terminar

- [ ] O CTA principal tem o mesmo rótulo no cabeçalho, no hero e no fechamento.
- [ ] Nenhuma dobra tem dois CTAs de fechamento.
- [ ] Todo texto sobre foto passa no contraste (`AXS-9`).
- [ ] Cada opção de preço tem botão.
- [ ] Em 390 px nada é cortado, o menu cobre a tela e os toques têm 44 pt.
- [ ] 404 e páginas legais têm marca, idioma e caminho de volta.
