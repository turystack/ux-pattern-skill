# Estados

> **Contexto necessário**: por que a tela pode estar sem conteúdo (primeiro uso? filtro? permissão? registro inexistente? recurso desligado? sem rede?) e o que a pessoa pode fazer em cada caso.

Estado é a tela que a pessoa vê **quando a coisa não está pronta**. Cada causa tem uma mensagem e uma saída diferentes. Um "Nenhum dado" genérico para tudo é um bug de design. Cada referência de tipo tem uma seção **Estados** com os casos dela; este arquivo é o catálogo comum.

A máquina de estados é lei de engenharia, não escolha de tela. Toda leitura remota tem cinco resultados — carregando, vazio, parcial, erro e sucesso (`ARC-ERR-8`) — e, decididos junto com eles, negado e não encontrado. Eles saem de uma derivação única, nesta ordem: **carregando → negado → não encontrado → erro → vazio → sucesso** (`UST-10`). A tela escolhe **como** cada um aparece, nunca **se** ele existe.

## Anatomia comum

Ícone do domínio num quadrado suave ou solto → **título curto em negrito** → **uma ou duas linhas** dizendo o porquê ou quando vai aparecer → **ação**, se existir. Tudo centralizado na área onde o conteúdo estaria, **dentro da moldura** da lista/tabela, com cabeçalhos e KPIs ainda visíveis. Vazio é `EmptyState`; negado é `Unavailable`.

## Catálogo

| Estado | Título | Corpo | Ação |
|---|---|---|---|
| **Carregando** | skeleton com a forma e **a altura** do conteúdo final (`Skeleton`): nada pula quando o dado chega | — | — |
| **Negado no produto** (`UST-9`, `PRM-4`) | "Você não tem acesso" | a permissão que falta, do catálogo; **nunca o dado protegido** | "Pedir acesso" só quando o contrato informa quem concede; sem "Tentar de novo" |
| **Indisponível para a conta** (`UST-9`) | "Verificação indisponível no seu plano" | o que libera | "Ver planos", quando o produto tem esse caminho |
| **Não encontrado** (`UST-10`, `PRM-5`) | "Este item não existe mais" | removido, id errado ou de outra organização — a mesma tela nos três casos, sem confirmar que o registro existe | voltar à coleção; sem "Tentar de novo" |
| **Erro de carregamento** (`UST-4`) | a frase do dicionário para o código do erro | — | "Tentar de novo", só para falha transitória (`ARC-RES-2`) |
| **Muitas tentativas** (429, `rate_limit.exceeded`) | a frase do dicionário para o código | quando dá para tentar de novo, se o contrato informa | "Tentar de novo" depois; nada é reenviado sozinho |
| **Primeiro uso** (`UST-3`) | "Nenhum pedido ainda" | quando aparece ("Quando alguém comprar — na loja, na comanda ou no balcão — o pedido aparece aqui.") | criar, se a pessoa pode ("Informar evento", "Criar um plano"); se não pode, o botão fica inerte com o motivo |
| **Fila vazia** | "Nenhum pedido na fila" | ordem em que vão chegar ("da mais antiga para a mais nova") | uma saída terciária ("Ver concluídos", "Ver histórico") (`TXT-3`) |
| **Sem resultado** (busca/filtro) | "Nenhum item encontrado" | "Ajuste ou limpe os filtros para ver sua coleção." | **"Limpar filtros"** (a ação de limpar da `FilterBar`) |
| **Filtro vazio** (admin) | "Nenhum evento" | "Sem registros de auditoria para o filtro atual." | limpar filtro |
| **Parcial** (`UST-5`) | — | a página atual com navegação honesta; campo nulo com "—" deliberado | "Carregar mais" ou a paginação do contrato |
| **Recurso desligado** | "Programa desligado neste ambiente" | por que, **em linguagem de negócio**, e quem pode ligar; nunca o nome da flag | contato/doc, se houver |
| **Sem permissão do sistema** (`UST-13`) | "Câmera sem permissão" | qual permissão está desligada e para que ela serve ("Autorize o acesso à câmera nos Ajustes…") | **"Abrir Ajustes"** (no web, a instrução das configurações do site) |
| **Offline** (`UST-12`) | faixa "Sem conexão" no topo | o conteúdo carregado continua, com a hora da última atualização | escritas inertes com o motivo "Sem conexão" |

## Regras

- **Mantenha a moldura.** Tabela vazia ou negada continua com o cabeçalho de colunas e as ferramentas; dashboard vazio mostra os cartões com 0 real. A pessoa entende o que vai aparecer ali, e a tela não encolhe entre duas contas (`UST-9`).
- **Sem resultado ≠ vazio.** Se há filtro ou busca ativa, diga isso e ofereça limpar.
- **Negado ≠ vazio ≠ erro.** Não haver nada, não poder ver o que há e a leitura ter falhado são fatos diferentes, com telas diferentes (`UST-4`, `UST-9`).
- **Não encontrado ≠ negado.** Registro de outra organização é não encontrado, nunca "sem permissão" (`PRM-5`).
- **Aba vazia conta 0 na própria aba** ("Solicitações 0") quando a leitura de contagens diz 0, e mostra o vazio específico. Enquanto a contagem carrega, a aba fica sem número.
- **Dia sem registro numa lista por data** fica como "Sem atividades." em cinza, sem ícone grande.
- **Carregando honesto** (`UST-2`): skeleton na primeira carga ou quando a região inteira vai ser trocada; **overlay sobre o conteúdo válido** (`LoadingOverlay`) numa atualização, nunca skeleton por cima do que a pessoa estava lendo; spinner só no botão durante a ação ou numa operação compacta de forma desconhecida. Atualização em tempo real entra no lugar, sem carregar. No toque, atualização manual é puxar para atualizar sobre o conteúdo.
- **Nada relê sozinho** (`PRF-5`): abrir lê e guarda; depois, só quando a pessoa atualiza, o cache vence e a tela é aberta de novo, ou uma gravação invalida. Voltar à aba ou à rede não relê. Perguntar de tempos em tempos só enquanto alguém espera (um pagamento, um alerta), e para sozinho.
- **Nada pisca:** uma navegação que termina em menos de 200 ms não mostra a barra de carregamento da casca (`LoadingBar`).
- **Offline não apaga o que já foi visto** (`UST-12`): o conteúdo fica, datado; número que só a rede sabe agora mostra "—"; toda escrita fica inerte com "Sem conexão"; **nada vai para uma fila nem é reenviado sozinho**. Quando a conexão volta, as escritas voltam a ficar disponíveis, sem disparar, e **nada relê sozinho**: a tela mantém a hora da leitura e oferece atualizar (`PRF-5`). Uma escrita cortada pela queda mostra o erro com "Tentar de novo" manual, com a mesma chave de idempotência (`ARC-IDM-6`).
- **Permissão do sistema é pedida no contexto**, quando a pessoa busca o recurso, com uma linha dizendo por quê — nunca na abertura do app e nunca de novo em loop (`UST-13`).
- **Erro num bloco não derruba a tela:** só o bloco mostra o erro com "Tentar de novo".
- **Texto de erro é a frase do dicionário para o código**, nunca uma frase escrita na tela (`ERR-9`); falha inesperada (5xx, rede) segue `ERR-7`.

## Recuse

- Texto solto sem ícone, sem título e sem saída.
- Ilustração grande e engraçadinha em ferramenta de trabalho.
- A mesma mensagem para vazio, erro, negado e não encontrado.
- "Tentar de novo" em negado ou não encontrado: tentar de novo não muda nada.
- Erro técnico na tela (status HTTP, stack, nome de flag ou variável).
- Escrita guardada offline e enviada sozinha depois.

## Exemplos

Vazio dentro da tabela, KPIs zerados e sem porcentagem (ver "Sem base, sem delta" em `00-foundations.md`).

![web/state-empty-table-with-kpis](examples/web/state-empty-table-with-kpis.webp)

Vazio do painel de conteúdo.

![web/state-empty-two-pane](examples/web/state-empty-two-pane.webp)

![admin/state-empty-table-cta](examples/admin/state-empty-table-cta.webp)

![admin/state-empty-filtered](examples/admin/state-empty-filtered.webp)

Fila vazia, com a saída terciária ("Ver concluídos").

![admin/state-empty-queue-kpi](examples/admin/state-empty-queue-kpi.webp)

![admin/list-exports-empty](examples/admin/list-exports-empty.webp)

![iOS · state-empty-icon](examples/mobile/ios/state-empty-icon.webp) ![Android · state-empty-icon](examples/mobile/android/state-empty-icon.webp)

![iOS · state-empty-tab](examples/mobile/ios/state-empty-tab.webp) ![Android · state-empty-tab](examples/mobile/android/state-empty-tab.webp)

![iOS · state-empty-with-cta](examples/mobile/ios/state-empty-with-cta.webp) ![Android · state-empty-with-cta](examples/mobile/android/state-empty-with-cta.webp)

![iOS · state-no-results](examples/mobile/ios/state-no-results.webp) ![Android · state-no-results](examples/mobile/android/state-no-results.webp)

Permissão do sistema negada, com "Abrir Ajustes".

![iOS · state-permission-denied](examples/mobile/ios/state-permission-denied.webp) ![Android · state-permission-denied](examples/mobile/android/state-permission-denied.webp)

Offline: faixa no topo com a hora da última atualização, conteúdo carregado mantido, números de rede em "—" e o "+" inerte (`UST-12`).

![Android · state-offline-banner](examples/mobile/android/state-offline-banner.webp)

**Anti-exemplos (copie no máximo a estrutura):**

Ícone + título estão certos, mas o corpo vaza a variável de ambiente ("PARTNERS_ENABLED=true").

![admin/state-feature-off](examples/admin/state-feature-off.webp)

Texto solto num cartão vazio, sem ícone, título ou saída.

![web/state-unavailable-inline](examples/web/state-unavailable-inline.webp)

![iOS · state-unavailable-weak](examples/mobile/ios/state-unavailable-weak.webp) ![Android · state-unavailable-weak](examples/mobile/android/state-unavailable-weak.webp)

## Antes de terminar

- [ ] Cada causa de "sem conteúdo" tem a sua mensagem, na ordem de `UST-10`.
- [ ] Negado, não encontrado e erro são telas diferentes; só o erro tem "Tentar de novo".
- [ ] Sem resultado oferece "Limpar filtros".
- [ ] Sem permissão do sistema leva aos Ajustes; negado no produto diz a permissão que falta.
- [ ] Offline mantém o conteúdo datado, deixa as escritas inertes com motivo e não reenvia nada sozinho.
- [ ] A moldura (colunas, ferramentas, KPIs) continua visível.
- [ ] Nenhum nome de flag, variável ou código HTTP na tela.
