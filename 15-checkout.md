# Checkout

> **Contexto necessário**: o que está sendo comprado (plano recorrente, compra única), quais ciclos e métodos de pagamento o contrato aceita, como a pessoa chega (link do app, landing, e-mail) e para onde volta depois.

Checkout é uma tela de **um objetivo e poucos segundos**: confirmar o que vai pagar, se identificar e pagar. Tudo que não ajuda nisso sai — sem casca do produto, sem navegação, sem oferta paralela. É uma **superfície pública**: responsiva e desenhada a partir do celular (`RSP-1`), ao contrário do app de gestão.

## Anatomia

**Desktop — duas colunas:**

1. **Topo mínimo:** voltar (para quem trouxe a pessoa), logo, alternância de tema. Nada mais.
2. **Coluna do resumo (esquerda):** eyebrow do tipo ("Assinatura"), nome do plano, **preço-herói com o período** ("R$ 29,90 por mês"), uma linha do que se ganha, o item com o ciclo, e a conta: subtotal → desconto (em verde, com o motivo) → **"Total hoje"**. Fecha com a **frase de recorrência** ("Cobrança de R$ 29,90 todo mês. Cancele quando quiser, onde assinou.").
3. **Coluna do pagamento (direita):** título com o método ("Pagar com cartão"), a **identidade** já resolvida (e-mail + "Sair"), **abas de método** (Cartão · Pix), os campos do provedor, o texto de consentimento, **um** primário com o verbo ("Assinar") e os links legais logo abaixo.

**Celular — uma coluna:** resumo compacto primeiro, pagamento depois, e o **total repetido junto do botão** (a pessoa não rola para cima para saber quanto vai pagar).

## Regras

- **O preço que a pessoa vê é o preço que ela paga.** O total, o desconto e a recorrência vêm do contrato (formatados pela plataforma, `TXT-8`); nada é somado no cliente.
- **Trocar o ciclo mostra a economia em dinheiro e em linguagem simples:** chave "anual" com o selo ("2 meses grátis"), a linha de desconto no resumo e o total novo. A recorrência muda junto ("Cobrança única de R$ 299,00 por ano").
- **Identificação antes do pagamento, sem formulário de senha no checkout.** Sem sessão, a pessoa vai para a autenticação (`apps/auth`, OAuth PKCE) com o caminho de volta e o motivo ("Identifique a sua conta para concluir a assinatura"), e volta para o mesmo plano e ciclo (`PRM-3`, `RTE-7`). Com sessão, a identidade aparece como e-mail + "Sair".
- **Quem já é cliente não paga de novo:** a tela vira "Você já é assinante" com o caminho para o produto.
- **Métodos como abas**, cada um com o próprio texto de condição (o Pix anual explica que **não renova sozinho** e que avisamos antes de vencer).
- **Campos de pagamento são do provedor;** o erro de campo fica no campo, **uma vez** — não repita a mesma frase acima do botão.
- **Recusa do cartão tem motivo e saída:** a frase do dicionário para o código da recusa (`ERR-9`), acima do formulário de pagamento — no topo da coluna de pagamento, como todo erro que vale para o formulário inteiro (`FRM-9`) —, e a possibilidade de trocar de método. "Tentar de novo" só aparece quando a falha é transitória (`ARC-RES-2`); uma recusa pede outro cartão ou outro método.
- **Enviando:** o primário mostra o spinner e fica inerte, sem trocar o rótulo (`UST-6`, `FRM-7`); a pessoa não consegue pagar duas vezes (a chave de idempotência é a mesma no reenvio, `ARC-IDM-6`).
- **Pix:** QR, código copia-e-cola com botão que confirma a cópia ("Copiado"), **o valor**, o prazo em contagem regressiva e a frase "assim que o pagamento cair, esta tela avança sozinha". Expirado: o QR some ou é velado e o primário vira **"Gerar novo código"**.
- **Telas de resultado** dizem o que aconteceu e o próximo passo, com um primário: sucesso ("Ir para o app"), processando (o que esperar e quando), erro com motivo ("Usar outro cartão" e "Trocar método"; "Tentar de novo" só em falha transitória), retorno de verificação do banco ("Confirmando…").
- **Alvo de toque de 44 px**, porque a página é tocada num celular (`RSP-4`).
- **URL inválida tem destino:** plano inexistente diz isso e leva aos planos; ciclo inválido cai no padrão **dizendo** que caiu.
- **Texto e forma:** títulos em caixa alta são estilo do componente; o dicionário guarda as palavras em sentence case (`TXT-4`); a entrelinha comporta acentos ("NÃO", "VOCÊ") sem encostar na linha de cima.

## Estados

Carregando (skeleton **do preço e do resumo**, nunca um preço padrão) · plano inexistente (motivo + caminho para os planos) · checkout indisponível (a frase do dicionário + "Tentar de novo" + contato clicável) · muitas tentativas (429, `rate_limit.exceeded`) · sem conexão ("Assinar" inerte com "Sem conexão", nada reenviado sozinho, `UST-12`) · sem sessão (ida e volta ao auth) · já assinante · método indisponível para o ciclo (Pix mensal) · validação do cartão · recusado · processando · verificação do banco · sucesso · Pix aguardando / copiado / expirado / pago / erro ao gerar.

## Recuse

- Preço padrão exibido enquanto o plano real carrega (`loading-shows-fake-price`).
- Skeleton pulsando para sempre quando a criação falha, com uma linha vermelha pequena embaixo.
- Tela de erro sem saída ("Assinatura indisponível" sem tentar de novo nem contato clicável).
- Formulário de senha dentro do checkout.
- Mesma mensagem de erro duas vezes (no campo e acima do botão).
- Pix expirado com o QR ainda nítido e o botão de gerar novo menor que o de copiar.
- Pix sem mostrar o valor.
- Botões de resultado num estilo diferente do resto do checkout.

## Exemplos

Os campos de cartão são do provedor de pagamento; copie a estrutura, não o desenho dos campos.

Resumo com ciclo mensal e anual (economia, desconto e recorrência).

![Desktop · summary-monthly](examples/checkout/desktop/summary-monthly.webp)

![Desktop · summary-annual-discount](examples/checkout/desktop/summary-annual-discount.webp) ![Celular · summary-annual-discount](examples/checkout/mobile/summary-annual-discount.webp)

Cartão preenchido, processando, recusado.

![Desktop · card-filled](examples/checkout/desktop/card-filled.webp)

![Desktop · card-processing](examples/checkout/desktop/card-processing.webp) ![Celular · card-processing](examples/checkout/mobile/card-processing.webp)

![Desktop · card-declined](examples/checkout/desktop/card-declined.webp) ![Celular · card-declined](examples/checkout/mobile/card-declined.webp)

Pix: aguardando, pago, erro ao gerar.

![Desktop · pix-waiting](examples/checkout/desktop/pix-waiting.webp) ![Celular · pix-waiting](examples/checkout/mobile/pix-waiting.webp)

![Desktop · pix-paid](examples/checkout/desktop/pix-paid.webp) ![Celular · pix-paid](examples/checkout/mobile/pix-paid.webp)

![Desktop · pix-error](examples/checkout/desktop/pix-error.webp)

Resultados: sucesso, processando, erro com motivo, já assinante, retorno do banco.

![Desktop · result-success](examples/checkout/desktop/result-success.webp) ![Celular · result-success](examples/checkout/mobile/result-success.webp)

![Desktop · result-processing](examples/checkout/desktop/result-processing.webp)

![Desktop · result-error-reason](examples/checkout/desktop/result-error-reason.webp)

![Desktop · result-already-subscribed](examples/checkout/desktop/result-already-subscribed.webp)

![Desktop · return-3ds-confirming](examples/checkout/desktop/return-3ds-confirming.webp)

Identificação: o motivo e os provedores, sem formulário de senha — "Continuar com e-mail" leva ao `apps/auth` e volta para o mesmo plano.

![Desktop · identify-modal](examples/checkout/desktop/identify-modal.webp) ![Celular · identify-modal](examples/checkout/mobile/identify-modal.webp)

![Desktop · identify-2fa-code](examples/checkout/desktop/identify-2fa-code.webp)

Loading e carregamento do pagamento.

![Desktop · payment-loading](examples/checkout/desktop/payment-loading.webp)

Plano inexistente: o motivo e o caminho para os planos, sem preço nenhum.

![Desktop · invalid-plan](examples/checkout/desktop/invalid-plan.webp)

**Anti-exemplos (não copie):**

Preço padrão mostrado enquanto o plano real carrega.

![Desktop · loading-shows-fake-price](examples/checkout/desktop/loading-shows-fake-price.webp) ![Celular · loading-shows-fake-price](examples/checkout/mobile/loading-shows-fake-price.webp)

Erro do campo repetido acima do botão.

![Celular · card-incomplete-duplicate-error](examples/checkout/mobile/card-incomplete-duplicate-error.webp)

Pix expirado com o QR ainda nítido.

![Desktop · pix-expired](examples/checkout/desktop/pix-expired.webp)

Telas sem saída: indisponível e conta a reativar.

![Desktop · unavailable-dead-end](examples/checkout/desktop/unavailable-dead-end.webp)

![Desktop · identify-dead-end](examples/checkout/desktop/identify-dead-end.webp)

## Antes de terminar

- [ ] Nenhum preço aparece antes do preço real.
- [ ] O total está visível junto do botão de pagar, no celular também.
- [ ] A recorrência (ou a ausência dela) está escrita em uma frase.
- [ ] Sem formulário de senha no checkout; a volta do auth cai no mesmo plano e ciclo.
- [ ] Cada erro aparece uma vez e tem saída.
- [ ] O Pix mostra valor, prazo e o que acontece quando expira.
