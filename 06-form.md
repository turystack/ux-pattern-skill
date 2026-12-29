# Formulário

> **Contexto necessário**: quais campos são obrigatórios, quais têm valor provável (padrão), quais têm regra de unicidade, quais limites de arquivo o contrato declara, o que acontece depois de salvar.

Formulário bom é curto, preenchido de antemão e diz o erro onde ele está. Quando passa de ~8 campos com decisões encadeadas, vire wizard (`07-wizard.md`).

## Anatomia

1. Breadcrumb ou "← Pai" (`RTE-8`) + título com verbo ou objeto novo ("Novo item", "Editar perfil", "Novo documento").
2. **Um cartão em coluna central** (~560–640 px).
3. **Erro do formulário inteiro acima dos campos**, quando houver (`FRM-9`).
4. **Cada campo é um `Form.Field`:** rótulo estático acima, sempre visível; **placeholder com um exemplo do formato** ("ana@empresa.com.br"), nunca o rótulo repetido; **nenhuma dica recitando a validação**: o controle carrega a regra e o erro a diz; descrição só para uma consequência que a pessoa não vê; tooltip quando o campo é um conceito do produto (`FRM-12`). Placeholder nunca substitui rótulo (`ACC-3`).
5. **Obrigatório e opcional pelo marcador do rótulo do react-ui** (`required` desenha o asterisco, `optional` escreve "(opcional)"). Marque o lado que é minoria e mantenha o mesmo padrão no produto.
6. **Pares curtos lado a lado** só no formulário de página, quando são da mesma natureza (Tipo | Variante, Emissão | Validade). **Em painel e diálogo, um campo por linha**, na largura toda: o par ali corta o rótulo e o valor.
7. **Seções com título** ("Fotos", "Preço"), sem a regra recitada ao lado.
8. **Formulário de página que rola, ou pode rolar, tem barra de ações flutuante** (`FloatingBar` do react-ui; pessoa dona, 2026-12-28): um cartão solto do fundo, com cantos arredondados, borda e sombra, na largura da coluna do formulário, com "Cancelar" à esquerda e o primário à direita. O conteúdo rola por trás dela. **Nunca uma faixa presa à borda, de ponta a ponta da tela.** O fim do formulário reserva a altura da barra, e o campo em foco ou com erro nunca fica escondido atrás dela. Com várias seções, o índice delas fica fixo ao lado. No formulário curto, que cabe inteiro na tela, ações no **rodapé direito**: "Cancelar" (terciária, só texto) + primário com verbo ("Cadastrar", "Registrar", "Enviar", "Emitir certificado").

## Regras

- **Preencha o provável.** Tipo padrão selecionado, data/hora = agora, e-mail da conta já no campo. A pessoa corrige em vez de digitar.
- **Valide no envio e depois ao sair do campo.** No primeiro envio, todos os erros aparecem juntos: **mensagem abaixo de cada campo**, e o `Form.Field` com erro ganha a borda de erro do primitivo. A página rola até o primeiro erro e foca nele. Depois disso, cada campo revalida ao sair dele.
- **Exceção: unicidade é conferida enquanto a pessoa digita**, pela leitura de disponibilidade do contrato (`COM-10`). O aviso é consultivo: se a leitura falhar, o campo não bloqueia.
- **"Nenhum" é um interruptor com nome** ("Grátis", "Sem limite"): ligado, o campo e o que depende dele saem da tela; nunca "deixe vazio para…" (`FRM-15`).
- **Interruptor ou caixa com borda é clicável no cartão inteiro**, não só no controle.
- **Quem já existe se escolhe, não se redigita:** onde o formulário pede dados de uma pessoa ou de um item cadastrado, a busca pelo existente vem primeiro e preenche o resto.
- **Erro diz o que fazer** ("Informe a marca", "Informe a data de emissão da licença"), não "Campo inválido".
- **Primário:** em formulário longo, deixe habilitado e valide no envio, senão a pessoa não descobre o que falta. Em formulário curto (perfil, certificado), ele pode ficar **inerte com o motivo** até o mínimo válido ("Preencha nome e e-mail para salvar", `UST-8`) — nunca apagado sem frase.
- **Teclado e preenchimento automático certos** para cada campo (e-mail, número, telefone, código de uso único, senha nova); Enter avança e envia no último (`FRM-14`).
- **Upload:**
  - **As regras vêm do contrato** (tipo, tamanho, quantidade, dimensões — `SCH-12`), nunca escritas à mão, e o formulário confere **todas antes de enviar** qualquer coisa. O backend decide de novo (`UPL-3`).
  - **A área de envio não recita os limites.** O aviso aparece só quando um arquivo não serve: diz qual foi e a regra ("foto.png tem 300 × 200 px; o mínimo é 400 × 400 px"). Os outros da mesma escolha seguem (`UPL-7`).
  - **Cada arquivo tem o próprio estado** (`UPL-4`): selecionado · enviando (progresso + cancelar) · falhou (motivo + tentar de novo, seleção mantida) · cancelado · salvo (substituir).
  - **Vários arquivos são tudo ou nada** (`turystack-frontend-pattern` › `UPL-5`): o registro só é gravado com todos no lugar. O envio do formulário fica **inerte com o motivo** enquanto algum está subindo ou falhou, e o que falhou prende até a pessoa tentar de novo ou tirar. Nunca salve sem ele em silêncio. Acima da cota, o controle de upload continua na tela, inerte, com o motivo.
  - O slot vazio é um "+" tracejado.
- **Vincular ou criar:** quando o campo aponta para algo que pode não existir, ofereça o select "Vincular um existente…" e o botão "+ Adicionar" ao lado.
- **Edição de perfil (D13, pessoa dona 2026-11-29, ver `form-profile-avatar.webp`):** nada de formulário aberto com "Salvar" e nenhum campo editado na linha. Cada dado é uma linha — ícone, rótulo, valor atual e, à direita, o botão **"Alterar"** — que abre um diálogo editando **só aquele campo**: o nome; o e-mail com a verificação do código; a senha com o medidor de força (D14). O diálogo traz o valor atual, salva com "Salvar", pergunta antes de fechar com algo digitado e mostra a recusa da API dentro dele. O e-mail troca em dois passos no diálogo compartilhado de prova por código (D20, `08-overlays.md`): o novo endereço com o que a troca muda ("Enviar código"), depois o código que chegou nele ("Alterar e-mail", que se envia sozinho nos seis dígitos, com o contador de "Reenviar código"), e o sucesso dentro do diálogo; o endereço deixado é avisado. **Organização e papel não são linhas**: ficam no cartão de identidade acima dos dados, "papel · organização" (`09-settings.md`). Substitui a edição na linha (`EditableText`) de 2026-11-28.
- **Senha nova (D14):** `PasswordInput showStrength` — o medidor de força fica no lugar do texto de regras; a regra só aparece como erro, depois do envio.
- **Trocar senha por código:** o primeiro passo só confirma o e-mail e envia o código.
- **Sair com alteração não salva pergunta antes** ("Descartar alterações?") em **toda** saída: fechar, Esc, clique fora, voltar do navegador e troca de rota. Formulário intacto ou recém-salvo sai sem perguntar (`FRM-13`).
- **Formulário grande guarda rascunho** (`turystack-frontend-pattern` › `FRM-16`): recarregar, fechar a aba ou perder a sessão devolve o que foi digitado. Vale para criar algo com várias seções ou mais de ~8 campos; não para diálogo curto, edição, login ou pagamento. Ao voltar, uma linha avisa ("Recuperamos o que você tinha digitado") com "Começar de novo". Sair sem salvar, confirmado, apaga o rascunho.

## Envio e resposta

- **Enviando:** o primário mostra spinner e fica inerte (a única inércia sem frase, `FRM-7`); os campos continuam visíveis.
- **Sucesso:** navegue para o item criado/alterado + toast curto ("Item cadastrado"). O formulário só avisa o sucesso; quem o monta navega (`FRM-10`).
- **Item novo numa coleção que atualiza depois** (lista alimentada por índice ou busca): a tela mostra o item a partir da resposta da escrita, sem esperar a lista alcançar (`ARC-CON-7`, `ARC-CON-9`, `SRC-3`).
- **Erro do servidor que vale para o formulário inteiro:** acima do formulário (`FRM-9`), com **a frase do dicionário para o código** (`FRM-11`, `ERR-9`), **mantendo tudo o que foi digitado**. Erro que é de um campo (ex.: e-mail já usado) volta para o campo.
- **Formulário dentro de `Sheet` ou `Modal`:** a falha aparece ali dentro, que continua aberto com o que foi digitado (`ERR-10`).
- **Falha inesperada** (5xx, rede): como manda `ERR-7`. "Tentar de novo" reenvia com **a mesma chave de idempotência** (`ARC-IDM-6`). Limite de taxa (429) vira "Muitas tentativas".

## Estados

Carregando dados para editar (skeleton dos campos) · sem permissão para editar (campos em leitura + o motivo com a permissão que falta, `PRM-4`) · não encontrado (editar um id que não resolve: motivo + voltar à coleção, `UST-10`) · offline (envio inerte com "Sem conexão", nada fica na fila nem é reenviado sozinho, `UST-12`).

## Recuse

- Validar letra a letra antes do primeiro envio (vermelho enquanto a pessoa ainda digita) — exceto a disponibilidade de um campo único.
- Mensagem de erro só num toast genérico no topo.
- Erro do servidor no rodapé, depois dos campos.
- Frase de erro da API escrita na tela em vez da frase do dicionário.
- Dois botões preenchidos no rodapé.
- Barra de ações presa ao fundo de ponta a ponta, ou barra flutuante cobrindo o último campo.
- Rótulo dentro do campo, ou placeholder que repete o rótulo.
- Limite de arquivo escrito à mão, ou recitado antes de alguém escolher.
- Campo de data com máscara mas sem calendário, ou calendário sem digitação.
- Pedir dado que o produto já tem.
- "Até 80 caracteres" embaixo do campo, ou "deixe em branco para…".

## Mobile

- **Edição campo a campo:** a lista de configurações abre um editor de um campo só, com "✕" à esquerda, título = nome do campo e "✓" à direita. O teclado já vem aberto.
- Formulário curto em sheet (ver `08-overlays.md`) com "Cancelar · Título · Ação" no topo. Com alteração não salva, o gesto de fechar e o voltar ficam bloqueados e fazem a mesma pergunta (`FRM-13`).
- Seletor segmentado para escolhas binárias ("Item pessoal | Item da organização").
- Rótulo estático pequeno acima do campo, nas duas plataformas.
- O campo em foco e o botão do rodapé ficam acima do teclado (`FRM-14`).

## Exemplos

Formulário longo em seções, pares lado a lado.

![web/form-long-sections](examples/web/form-long-sections.webp)

Todos os erros no lugar depois do envio, com a borda de erro no campo, foco no primeiro e a barra de ações flutuante.

![web/form-validation-inline](examples/web/form-validation-inline.webp)

Tipo e data já preenchidos.

![web/form-prefilled-defaults](examples/web/form-prefilled-defaults.webp)

Rótulos estáticos acima de selects. O primário fica inerte até o mínimo válido, com o motivo ao lado (`UST-8`).

![web/form-selects-disabled-submit](examples/web/form-selects-disabled-submit.webp)

Upload curto. Os limites não aparecem, e é assim: só falam quando um arquivo não serve.

![web/form-upload-short](examples/web/form-upload-short.webp)

![web/form-profile-avatar](examples/web/form-profile-avatar.webp)

![web/settings-password-code](examples/web/settings-password-code.webp)

Edição com pré-visualização ao lado.

![admin/editor-content-preview](examples/admin/editor-content-preview.webp)

![iOS · form-single-field-editor](examples/mobile/ios/form-single-field-editor.webp) ![Android · form-single-field-editor](examples/mobile/android/form-single-field-editor.webp)

![iOS · overlay-form-sheet](examples/mobile/ios/overlay-form-sheet.webp) ![Android · overlay-form-sheet](examples/mobile/android/overlay-form-sheet.webp)

## Antes de terminar

- [ ] Cada campo tem rótulo visível mesmo preenchido, e o placeholder mostra o formato.
- [ ] O que tem valor provável já vem preenchido.
- [ ] O envio inválido mostra todos os erros no lugar e foca o primeiro.
- [ ] Há exatamente um botão preenchido e nenhum botão flutuante solto no canto (FAB).
- [ ] Formulário de página que rola tem a barra de ações flutuante, e nenhum campo termina atrás dela.
- [ ] Toda primária inerte diz o que falta, exceto durante o envio.
- [ ] O erro do servidor fica acima do formulário, vem do dicionário e mantém os dados digitados.
- [ ] As regras de arquivo vêm do contrato, são conferidas antes do envio e só aparecem quando um arquivo não serve; cada arquivo mostra o próprio estado.
- [ ] Um arquivo que falhou prende o envio até tentar de novo ou tirar.
- [ ] Formulário grande de criação sobrevive a recarregar, e a volta avisa com "Começar de novo".
- [ ] Toda saída de um formulário alterado pergunta antes de descartar.
