# Sobreposições

> **Contexto necessário**: a ação é sobre um item (menu), sobre a lista (filtro), destrutiva (confirmação), curta (sheet) ou de navegação (paleta)? Se é destrutiva, ela alcança outros registros (a rota declara leitura de impacto)?

Sobreposição resolve uma tarefa curta **sem tirar a pessoa do lugar**. Se a tarefa precisa de rolagem longa ou de outra sobreposição por cima, ela merece uma tela. O contêiner segue a densidade: confirmação → modal → sheet → rota própria (`RSP-5`).

## Menu de ações (linha, card, "+")

- É o `ActionMenu`: abre ancorado no "…" ou no "+", alinhado à borda do gatilho. O gatilho "…" é só ícone, com nome acessível "Opções de <item>" (`ACC-1`, `TBL-5`); a coluna que o leva se chama **"Opções"**, centraliza o "…" na célula e não tem fundo próprio; o menu aberto começa com o rótulo **"Opções"** (D9).
- **Agrupado por intenção com separadores:** ver/registrar → comunicar → cadastrar → editar/copiar → **destrutiva por último, em vermelho**, sozinha no grupo depois de um divisor.
- Cada item com ícone + verbo. Sem submenus.
- **O `can` da linha e a permissão da sessão decidem cada item** (`PRM-6`): o que a situação do registro descarta some; o que a permissão, o plano ou um limite bloqueia fica inerte com motivo (`ARC-ERR-9`, `UST-8`). Abrir o menu não faz requisição.
- Menu de "+" lista o que se cria ali ("Enviar documento", "Nova pasta").
- Teclado: setas navegam, Enter executa, Esc fecha e devolve o foco ao gatilho (`ACC-5`).

## Filtros

- A linha de filtros é a `FilterBar`; "Filtros" abre um popover com grupos titulados (Status, Tipo, Vínculo) e checkboxes.
- **Abrir um filtro já mostra as opções**, sem um seletor dentro do popover: o nome do filtro no topo, sempre; as opções, com rolagem que carrega mais; busca quando são muitas. Escolha única com a bolinha de rádio, múltipla com a caixa, marcadas ou não. Mesmo tamanho e letra em todos.
- **Cada filtro aplicado vira um `FilterChip` com ✕** na barra, com o valor formatado; **"Limpar filtros" é a ação de limpar da `FilterBar`** (`LST-4`).
- Aplica ao marcar; os filtros vão para o endereço (`ARC-DEL-8`) e a lista volta para a página 1.
- **Contagem por opção só onde a leitura de contagens cobre o campo** (status e booleanos — `TBL-9`, `LST-4`). Ela usa os outros filtros, a busca e o fuso da lista; zero aparece em cinza; enquanto carrega ou depois que falha, a opção fica sem número. Nunca é contada no cliente. Contagem por valor sobre busca de texto livre (facetas) só vem da busca (`SRC-5`).

## Confirmação destrutiva

- **Decisão da pessoa dona (D8): toda ação confirma**, não só a destrutiva — "Reenviar convite", "Mudar papel", "Sair" também abrem um `Confirm` com o efeito em uma frase e o verbo no botão. A não destrutiva usa o botão primário comum; a destrutiva, o vermelho. Fora da regra: envio de formulário, preferência que aplica na hora, troca de contexto.
- **Toda ação destrutiva confirma antes** — excluir, revogar, cancelar, tirar acesso, encerrar sessão (`UST-7`). "Desfazer" no toast **nunca** substitui a confirmação. Ela compõe o `Confirm` compartilhado, nunca um modal remontado (`COM-8`).
- Título em pergunta com o objeto ("Excluir este item?").
- Corpo com a consequência **e** se dá para desfazer ("O item sai da sua coleção. Não dá para desfazer."). Nunca "Tem certeza?".
- Botões: "Cancelar" + o verbo destrutivo em vermelho, que nomeia a ação ("Excluir item"). Nunca "OK/Sim".
- **Quando a ação alcança outros registros, o corpo é o impacto lido do backend** (`ARC-CON-11`, `CTL-9`), no `ActionImpact`:
  - o total verdadeiro de cada tipo atingido, uma amostra limitada e "+N" para o que a amostra deixa de fora;
  - o que **bloqueia** a ação deixa o confirmar inerte, com o primeiro bloqueio como motivo;
  - **ação irreversível** pede uma caixa de reconhecimento marcada antes de liberar o confirmar;
  - enquanto o impacto carrega, o confirmar fica inerte com o motivo; se a leitura falha, o confirmar continua visível e inerte, com "Tentar de novo".
- **A confirmação cabe na tela** (`CPS-9`): título e botões sempre à vista, o meio rola. **O que impede vira uma linha por pendência**: o número, o nome dela em palavras (nunca o código, `TXT-9`) e o atalho para onde se resolve. Nada do que a ação atingiria aparece enquanto ela está impedida.
- **Sem caixa de reconhecimento no que dá para desfazer**, e sem seção explicando a ação: uma frase com o efeito basta.
- **Onde o foco começa é decisão do `Confirm`**, não da tela (`ACC-5`).

## Prova de endereço por código (D20, pessoa dona 2026-12-02)

Verificar o e-mail, trocar o e-mail e qualquer outro "prove que este endereço é seu" usam **um diálogo só**, o `ApplicationCodeVerification` do `packages/web-ui`. O assunto entra com as palavras dele e as duas chamadas (enviar o código, conferir o código); passos, contador, recusas e a pergunta ao sair são da peça. Nunca um `Modal` com `OTPInput` montado à mão.

1. **Cabeçalho:** o ícone do assunto num quadrado tingido, o título ("Verifique seu e-mail") e **uma linha dizendo por quê** ("…para receber códigos de recuperação e avisos de segurança"), com o ✕.
2. **Os dois passos à vista** (`Stepper`): "Envie o código" · "Digite o código"; no sucesso, os dois marcados.
3. **Passo 1 — o endereço:** o cartão com o endereço em destaque e o estado ("Não verificado"), ou o campo do novo endereço; embaixo, **a lista curta do que a prova dá** (cada item com ✓, nada que o backend não faça). "Enviar código" primário em largura total, "Cancelar" logo abaixo.
4. **Passo 2 — o código:** "Digite o código de 6 dígitos que enviamos para" + **o endereço em destaque** na linha seguinte; o `OTPInput` grande e centralizado, já com o foco; **seis dígitos se enviam sozinhos**; "Verificar" em largura total, inerte com o motivo até o código estar completo; "Reenviar código em 0:45" inerte enquanto conta (o contador é o motivo) e "Reenviar código" quando zera, recomeçando a cada reenvio; a dica embaixo ("Não chegou? Confira a caixa de spam. O código vale uma vez, por poucos minutos.").
5. **Sucesso dentro do diálogo:** ícone de sucesso, o título ("Seu e-mail foi verificado"), o endereço e o que ele faz a partir de agora, "Concluir" em largura total. **Sem toast** — o diálogo continua aberto dizendo o resultado e a linha atrás dele já se atualizou (exceção ao `FRM-10`, ver `00-foundations.md`).
6. **Falhas:** a recusa da API fica no diálogo, num `Alert` acima do passo, com a frase do dicionário (`ERR-10`); o inesperado vira toast + relatório (`ERR-7`). O passo não avança.
7. **Sair:** com o novo endereço digitado ou o código pela metade, ✕, Esc, clique fora e "Cancelar" perguntam antes (`FRM-13`); intacto ou no sucesso, fecha direto.

O endereço aparece **inteiro**, como em toda tela que diz para onde o código foi (`01-auth.md`).

## Painel lateral

- Detalhe de um item da lista (`Sheet`), com a lista esmaecida atrás (ver `05-detail.md`).
- O id do item aberto vive no endereço (`RTE-9`, `ARC-DEL-9`). Fecha com ✕, Esc e clique fora — **só o de cima**, quando há outra sobreposição embaixo —, e **fechar é navegar de volta**. Com formulário alterado dentro, toda saída pergunta antes (`FRM-13`).
- **Abas ficam fixas no cabeçalho**, no painel e na janela: o título, a linha de baixo e as abas não saem da tela, e só o conteúdo da aba rola.
- **As ações ficam no rodapé, no máximo duas** (`TBL-13`); as demais, no "…" da linha ou na página. "Ver ficha completa →" leva a ela.
- **O que tem um assunto abre ali; a coleção inteira navega.** Clicar numa pessoa, numa fatura ou num número que resume uma fila abre o painel daquilo sem tirar a pessoa da tarefa; "Ver todos" vai para a lista.

## Paleta de comando (`⌘K`)

- É o `SpotlightSearch`: fundo desfocado, caixa centralizada no terço superior, busca "Pesquise por tela ou ação", resultados agrupados ("Navegação", "Criar"), o primeiro já destacado.
- É também onde mora a criação global do web (não há FAB).
- Totalmente navegável por teclado (↑ ↓, Enter, Esc). Item indisponível aparece inerte com o motivo.

## Sheet (mobile e formulário curto)

- **Sheet de formulário:** "Cancelar" à esquerda, título no centro, ação à direita ("Lançar").
- **Sheet de filtros:** "Limpar · Filtros · Fechar" no topo, grupos de chips e o primário "Ver N resultados" no rodapé. O N vem do contrato (o total da lista filtrada); enquanto carrega, o botão fica sem número. Numa lista em modo cursor não há total, então o botão fica sem N: "Ver resultados".
- **Action sheet de escolha:** explicação curta no topo, opções empilhadas, "Cancelar" separado embaixo.
- **Seletor de conta:** lista com a atual marcada (✓ + borda) e "+ Adicionar conta" (que abre a entrada: `apps/auth` na web, a tela do app no nativo).

## Estados

Menu com ação sem permissão ou fora do plano (item inerte + motivo no hover e no foco; no nativo, o motivo como segunda linha — não some) · filtro que zera o resultado (opção com contagem 0 em cinza) · confirmação lendo o impacto (confirmar inerte com motivo) · confirmação bloqueada (motivo do bloqueio) · confirmação executando (botão destrutivo com spinner, Cancelar inerte) · falha na ação (a sobreposição continua aberta com a frase do dicionário inline, `ERR-10`, `UST-6`).

## Recuse

- Modal para mostrar informação que cabe na página.
- Ação de um menu ou de um botão que executa sem confirmar (D8). Salvar um formulário, uma preferência que aplica na hora e trocar de contexto ficam de fora.
- "Desfazer" no lugar da confirmação de uma ação destrutiva.
- Confirmação de ação que alcança outros registros sem o impacto lido do backend.
- Menu com a destrutiva no meio, ou sem separação visual.
- Item de menu escondido porque falta permissão ou o plano não inclui; item inerte que a situação do registro já descartou.
- Diálogo empilhado em diálogo.
- Confirmação mais alta que a tela, ou com uma lista de nomes para ler antes de decidir.
- Popover de filtro com um seletor fechado dentro.
- Abas de janela ou painel que rolam junto com o conteúdo.
- Diálogo de código montado à mão, ou o diálogo de prova sem ícone, sem o porquê, sem contador de reenvio ou sem o sucesso dentro dele (D20).
- Contagem de opção calculada no cliente, ou inventada para um campo que a leitura de contagens não cobre.
- Sobreposição que não devolve o foco ao gatilho ao fechar.

## Mobile

- iOS: menu de contexto flutuante com vidro, confirmação ancorada no item com um único botão destrutivo. Android: menu suspenso e diálogo centralizado "Cancelar · Excluir" em texto. As duas compõem a confirmação do native-ui (`COM-8`).
- Sheets com alça no topo; detente média por padrão, grande só para conteúdo denso ou formulário que o teclado cobriria (`TBL-7`).

## Exemplos

![web/overlay-row-menu-grouped](examples/web/overlay-row-menu-grouped.webp)

Contagem só na situação, que a leitura de contagens cobre; as janelas de data ficam sem número (`TBL-9`).

![web/overlay-filter-popover-counts](examples/web/overlay-filter-popover-counts.webp)

![web/overlay-command-palette](examples/web/overlay-command-palette.webp)

![web/overlay-side-panel-detail](examples/web/overlay-side-panel-detail.webp)

![iOS · overlay-context-menu](examples/mobile/ios/overlay-context-menu.webp) ![Android · overlay-context-menu](examples/mobile/android/overlay-context-menu.webp)

![iOS · overlay-destructive-confirm](examples/mobile/ios/overlay-destructive-confirm.webp) ![Android · overlay-destructive-confirm](examples/mobile/android/overlay-destructive-confirm.webp)

![iOS · overlay-filter-sheet](examples/mobile/ios/overlay-filter-sheet.webp) ![Android · overlay-filter-sheet](examples/mobile/android/overlay-filter-sheet.webp)

![iOS · overlay-add-menu](examples/mobile/ios/overlay-add-menu.webp) ![Android · overlay-add-menu](examples/mobile/android/overlay-add-menu.webp)

![iOS · overlay-form-sheet](examples/mobile/ios/overlay-form-sheet.webp) ![Android · overlay-form-sheet](examples/mobile/android/overlay-form-sheet.webp)

![iOS · overlay-account-sheet](examples/mobile/ios/overlay-account-sheet.webp) ![Android · overlay-account-sheet](examples/mobile/android/overlay-account-sheet.webp)

![iOS · overlay-action-sheet](examples/mobile/ios/overlay-action-sheet.webp) ![Android · overlay-action-sheet](examples/mobile/android/overlay-action-sheet.webp)

## Antes de terminar

- [ ] O título da linha ou do item que está sendo decidido continua visível atrás da sobreposição.
- [ ] Toda destrutiva confirma; está por último, em vermelho, e o texto diz se dá para desfazer.
- [ ] Ação que alcança outros registros mostra o impacto do backend, com bloqueio e reconhecimento quando irreversível.
- [ ] As abas da janela ou do painel continuam à vista com o conteúdo rolado até o fim.
- [ ] Contagem de opção só onde a leitura de contagens cobre o campo; cada filtro aplicado é um chip com ✕.
- [ ] Sem permissão ou no limite do plano, o item fica inerte com motivo; fora da situação do registro, não aparece.
- [ ] Fecha por ✕, Esc/gesto e clique fora (só a de cima), sem piscar outro conteúdo ao sair, e devolve o foco.
- [ ] Com o maior número de pendências, título e botões da confirmação continuam à vista em 1280 × 720.
- [ ] Toda prova de endereço por código é o `ApplicationCodeVerification`, com cabeçalho de ícone, os dois passos, contador de reenvio e o sucesso dentro do diálogo (D20).
