# Wizard

> **Contexto necessário**: quantas decisões, quais dependem das anteriores, o que a pessoa vê ao terminar.

Wizard é **uma decisão por tela**. Use quando as escolhas mudam o que vem depois, quando a pessoa faz isso raramente, ou no mobile, onde o formulário longo cansa.

## Anatomia

1. **Progresso:**
   - Web: barra segmentada (um segmento por passo) logo abaixo do título da página.
   - Mobile: contador "2/6" no canto superior direito + **barra fina contínua logo acima do CTA do rodapé**.
   - Onboarding: "Passo 1 de 3" em eyebrow acima do título (caixa alta, se houver, é estilo do componente — `TXT-4`).
2. **Título do passo, de preferência como pergunta** ("Que tipo de item?", "O que você vai registrar?", "Como esse item se chama?"), com uma linha de ajuda que explica o porquê ("É o nome que o comprador vê na venda."). Um substantivo ("Categoria") também serve, desde que a linha de ajuda diga o que escolher.
3. **Opções como cards selecionáveis**: ícone, título, descrição curta. Selecionado = borda de acento + fundo tingido; no mobile, + check no canto.
4. Rodapé:
   - Web: **"Voltar" secundário + "Continuar" primário**, metade/metade.
   - Mobile: **"Continuar ›" de largura total**, fixo acima do teclado (`FRM-14`).
5. **Último passo = revisão** ("Tudo certo?" + "Confira antes de finalizar. Use a seta do topo para editar."), com o resumo do que vai ser criado e o primário "Finalizar".
6. **Nada é gravado, enviado nem convidado antes do último botão.** Os passos juntam; "Finalizar" grava tudo de uma vez. O que precisa de resposta antes (nome livre, e-mail já usado) é conferido enquanto se digita (`COM-10`). Sair no meio não deixa cadastro pela metade.
7. **Ao terminar, aterrisse na coleção com o item novo visível**, não numa tela de "Sucesso!" sem saída (`FRM-10`).

## Regras

- **"Continuar" fica inerte com o motivo até escolher** ("Escolha um tipo para continuar"), nunca só apagado (`ARC-ERR-9`, `UST-8`). No web, o motivo aparece no hover e no foco; no nativo, o toque mostra o motivo e o leitor de tela o lê com o botão (`ACC-8`). Sem opção pré-selecionada quando a escolha define a conta (onboarding); com a mais comum pré-selecionada quando é um registro do dia a dia.
- **Grade de ícones para tipos visuais** (2 colunas, um ícone por tipo); **lista de cards com descrição** quando a diferença precisa ser explicada (perfis de conta).
- **Saída do fluxo:** no mobile, "✕" no primeiro passo e "‹" nos seguintes. No web, o breadcrumb ou "← Coleção" no cabeçalho sai do fluxo e "Voltar" no rodapé volta um passo (no primeiro passo, "Voltar" = sair). Sair no meio pergunta antes só se já há dado digitado, e pergunta em toda saída (`FRM-13`).
- **Um campo de texto por passo** no mobile; o teclado abre sozinho, com o tipo certo para o campo (`FRM-14`).
- **Revisão em pares rótulo/valor**, compacta, com o item como ele vai aparecer, **sem truncar data, valor ou status** (`ACC-9`).

## Estados

Passo com dado dependente carregando (skeleton das opções) · erro ao finalizar (fica na revisão, a frase do dicionário acima do resumo, `FRM-9`; nada se perde; "Tentar de novo" reenvia com a mesma chave de idempotência, `ARC-IDM-6`) · offline ("Finalizar" inerte com "Sem conexão", `UST-12`) · rascunho retomado ("Continuar de onde parou?").

## Recuse

- Stepper com nomes de etapas longos no topo do mobile; use número + barra.
- "Próximo" que só valida no fim.
- Passo pulado porque a escolha anterior já o preencheu: mostre-o preenchido, a pessoa confere.
- "Continuar" apagado sem dizer o que falta.
- Revisão que repete os passos campo a campo em tela cheia.
- Tela de sucesso sem caminho de volta para o que foi criado.

## Exemplos

Barra segmentada, cards com descrição (título em substantivo + ajuda), Voltar/Continuar.

![web/wizard-step-option-cards](examples/web/wizard-step-option-cards.webp)

![iOS · wizard-option-grid](examples/mobile/ios/wizard-option-grid.webp) ![Android · wizard-option-grid](examples/mobile/android/wizard-option-grid.webp)

![iOS · wizard-option-list](examples/mobile/ios/wizard-option-list.webp) ![Android · wizard-option-list](examples/mobile/android/wizard-option-list.webp)

![iOS · wizard-text-step](examples/mobile/ios/wizard-text-step.webp) ![Android · wizard-text-step](examples/mobile/android/wizard-text-step.webp)

![iOS · wizard-finished-lands-on-list](examples/mobile/ios/wizard-finished-lands-on-list.webp) ![Android · wizard-finished-lands-on-list](examples/mobile/android/wizard-finished-lands-on-list.webp)

CTA do onboarding antes da escolha: inerte, com o que falta escrito logo acima ("Escolha um perfil para continuar") (`UST-8`).

![iOS · wizard-onboarding-disabled-cta](examples/mobile/ios/wizard-onboarding-disabled-cta.webp) ![Android · wizard-onboarding-disabled-cta](examples/mobile/android/wizard-onboarding-disabled-cta.webp)

Revisão compacta. O valor longo ("28/01/2027 · Vence em 31 dias") ocupa a linha inteira; a data nunca corta.

![iOS · wizard-review](examples/mobile/ios/wizard-review.webp) ![Android · wizard-review](examples/mobile/android/wizard-review.webp)

## Antes de terminar

- [ ] Cada passo tem um título e uma decisão.
- [ ] O progresso mostra o passo atual e o total.
- [ ] "Continuar" inerte sempre diz o que falta.
- [ ] Existe revisão antes de criar, sem valores truncados.
- [ ] O fim leva ao item criado.
