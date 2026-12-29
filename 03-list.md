# Listagem

> **Contexto necessário**: o que a pessoa procura na lista (um item específico? o que está com problema? o que aprovar?), volume esperado, ações por item, e o que o contrato da rota oferece: campos de busca (`SearchSchema`), campos ordenáveis (`SortSchema`), modo e limite de paginação, leitura de contagens e `can` por registro.

Uma lista serve para **varrer, filtrar e agir**. A pessoa precisa achar a exceção em segundos e agir sem sair do contexto.

## Escolha a forma

| Forma | Quando |
|---|---|
| **Tabela** | muitas colunas comparáveis, volume médio/alto, uso operacional (web/admin) |
| **Lista de linhas ricas** | 2–4 informações por item, item com imagem, agrupamento natural (por tipo, por dia) |
| **Extrato** | movimentações no tempo: agrupado por dia, com saldo do dia à direita |
| **Fila de aprovação** | itens que esperam decisão: "Aprovar" e "Recusar" logo depois de Ver detalhes no "…" da linha (tabela), ou no cartão (celular) |
| **Notificações** | eventos para a pessoa: ícone, título + tempo relativo, corpo, ponto de não lido |
| **Calendário + lista** | registros por data: faixa da semana com marcadores + lista agrupada por dia |
| **Linha do tempo** | histórico de alterações: data, ação, autor, em ordem decrescente |

## Anatomia da tabela

0. **Decisão da pessoa dona (D11, vale sobre o print):** a busca fica **sempre aberta**, numa linha própria, com o placeholder **"Pesquise por …" / "Search by …"** nomeando os campos do `SearchSchema`; **abaixo dela, sempre** os filtros válidos da lista como `FilterChip` (nunca uma linha vazia). É o `ApplicationListToolbar` do `packages/web-ui`. Uma lista cujo contrato não tem filtro é bloqueio de contrato, não uma barra vazia. **A barra oferece os filtros úteis que o contrato já aceita**: compare com os parâmetros da rota antes de dar a lista por pronta; o que ficou de fora é decisão, não esquecimento. Uma busca só por lista. **Corpo da lista (D18, 2026-11-29):** ferramentas e tabela formam o **corpo da lista**, `ApplicationList` do `packages/web-ui` — é ele que dá o espaço entre a barra de filtros e a tabela, o mesmo ritmo da página, esteja a lista sob o título ou dentro de uma aba (Membros · Pendentes). Nenhuma tela põe `Page.Toolbar`/`Page.Content` nem espaçamento à mão.
1. Linha de ferramentas (`FilterBar`): **busca**, cujo placeholder nomeia os campos que o `SearchSchema` da rota busca ("Pesquise por número ou e-mail", `TXT-2`) + **"Filtros"** + recortes rápidos + exportar quando faz sentido. **Cada filtro aplicado aparece como um `FilterChip` com ✕**, e "Limpar filtros" é a ação de limpar da própria `FilterBar` (`LST-4`).
2. Cabeçalho com colunas ordenáveis (chevron discreto) — **só os campos do `SortSchema` da rota** ganham chevron.
3. **Primeira coluna = identidade** (avatar, nome, @), fixa à esquerda (`TBL-1`). É ela que a pessoa lê primeiro.
4. **Uma letra só na tabela inteira:** nenhuma coluna menor ou maior que as outras. **Células de duas linhas** para pares de dados (valor + "vence 30/06/2029"; "vence …" + "desde …").
5. **Coluna de situação** perto do fim, com as exceções em `Badge` (ver "Linguagem de status" em `00-foundations.md`).
6. **`ActionMenu` "…" na última coluna** para as ações da linha, com nome acessível "Opções de <item>" (`TBL-5`). A coluna é a mesma em toda tabela (D9): "Opções", o "…" **centralizado na célula**, fixa à direita na rolagem — `useRowActionsColumn` do `packages/web-ui`, nunca uma coluna `actions` montada na mão. O menu aberto começa com o rótulo **"Opções"**.
7. Rodapé: total com plural do dicionário ("9 registros", `TXT-8`) à esquerda e paginação à direita, no modo que o contrato devolve (ver abaixo).

## Paginação

O **contrato decide o modo**, e a tela não o converte (`API-7`):

- **Modo página:** total de registros, página atual ("Página 1 de 1 ‹ ›") e escolha de tamanho **até o `maxLimit` da rota** — o seletor não oferece tamanho maior (D10), e trocar o tamanho volta à página 1. Trocar o tamanho é **um evento só**, que escreve tamanho e página 1 juntos no endereço; dois eventos (tamanho, depois página) fazem o segundo desfazer o primeiro. O tamanho escolhido chega à requisição — no Design, o servidor do contrato devolve a página pedida do mock. O tamanho padrão e o máximo vêm do contrato (o padrão da query-dsl da rota, `API-7`) — a tela não fixa número. É o modo da tabela operacional: a pessoa precisa voltar ao mesmo lugar.
- **Modo cursor:** "Carregar mais" focável no fim (ou ‹ › sem número de página), **sem total** — o contrato não promete um. É o modo de feed e notificações.
- **Extrato:** rolagem agrupada por dia, com o período no filtro.
- **Rolagem infinita (2026-12-02, pessoa dona):** a forma das listas da própria pessoa dentro das Configurações (sessões) — lista simples, sem cartão e sem tabela, sem total nem número de página na tela. A próxima página carrega quando o fim da lista entra na tela, com uma linha de carregando; "Carregar mais" fica focável para o teclado; quando nada falta, a lista diz que acabou. A página seguinte é pedida no modo que o contrato devolveu — a próxima página ou o cursor que veio (`API-7`). Falha da página seguinte não apaga o que já está na tela: o aviso e "Tentar de novo" ficam no fim. Item que mudou de página enquanto a pessoa rolava aparece uma vez só (`TBL-10`).
- **Mudar busca, filtro ou ordenação volta para a página 1** (`TBL-2`).
- **Lista sem limite no contrato é janelada** (`PRF-2`): só o que está visível é desenhado.

## Endereço

**Busca, filtros, ordenação, aba, página e o painel lateral aberto vivem no endereço** (`ARC-DEL-8`, `ARC-DEL-9`, `LST-1`, `RTE-9`). Recarregar, voltar ou abrir o link leva ao mesmo recorte, na mesma página, com o mesmo item aberto. No nativo, o mesmo estado vive no estado de navegação da tela (`LST-6`).

## Regras

- **Ordenação pelo cabeçalho**, nas colunas em que faz sentido (nome, e-mail, datas, situação; nunca texto livre nem contagem): o cabeçalho mostra a ordem em vigor — a padrão quando o endereço não diz outra —, a ordem vem do servidor pela lista inteira e fica no endereço; mudar a ordem volta para a primeira página (pessoa dona, 2026-12-04, `TBL-12`).
- **Clique na linha abre sempre o Ver detalhes** — nunca a edição nem outra ação (pessoa dona, 2026-12-04, `TBL-11`). O menu "…" de toda lista começa por **Ver detalhes**, seguido de **Editar** quando o registro é editável (inerte com o motivo quando a permissão, o plano ou um limite bloqueia). **O painel de detalhe age só no rodapé, com as ações principais, no máximo duas**; as demais ficam no menu da linha ou na página do registro, e cada uma abre o seu próprio diálogo ou formulário (pessoa dona, 2026-12-23, `TBL-13`). A edição tem endereço próprio. O detalhe abre num painel lateral (`Sheet`) quando a pessoa vai voltar à lista em seguida (dossiê, revisão). A linha só emite a seleção; quem abre o painel é o endereço (`TBL-8`). A lista continua visível e esmaecida atrás. **Fechar o painel é navegar de volta.** Página própria quando o detalhe é denso demais para o painel (`RSP-5`, `TBL-7`).
- **Membros e convites são uma tela só (D7):** abas `Membros · Pendentes (n)`, a aba no endereço, alinhadas ao início como no print (`Tabs block`, nunca esticadas), "Convidar" no cabeçalho.
- **Abas com contagem para os recortes que pedem ação** ("Solicitações 2", "Pendentes 3"). O número vem da leitura de contagens, com os mesmos filtros, busca e fuso da lista (`TBL-9`, `CTL-13`); a aba "Todos" mostra o `total`. Enquanto a contagem carrega ou depois que falha, a aba funciona sem número. Abas cujo número nunca muda viram filtro.
- **KPIs acima da lista resumem os mesmos recortes das abas** (Registradas 52 · Pendentes 3 · Neste mês 14), da mesma leitura de contagens.
- **Nada é contado no cliente.** As linhas carregadas são uma página; contá-las mostra 10 num recorte de 4.300.
- **Decidir sem abrir:** na tabela, "Aprovar" e "Recusar" são os primeiros itens do "…" depois de Ver detalhes, e cada um confirma; a pessoa não abre o registro para decidir o óbvio. **Nenhuma coluna de dado tem botão ou interruptor** (`TBL-5`). Decidido o registro, os dois itens somem (`ARC-ERR-9`).
- **O registro vem completo:** foto, nome e situação do que a linha cita chegam na resposta da lista; nenhuma linha pede o que falta (`API-12`).
- **O "…" existe em toda linha**, mesmo que só reste Ver detalhes; coluna Opções vazia não existe.
- **Ações da linha vêm do `can` da própria linha** (`PRM-6`, `TBL-5`): some o que a situação do registro descarta; fica inerte com o motivo o que a permissão, o plano ou um limite bloqueia (`ARC-ERR-9`). Abrir o menu não faz requisição. A destrutiva fica por último, depois de um divisor, e confirma (`UST-7`).
- **Agrupe quando o grupo ajuda a achar:** por tipo ("Tipo A · 1", "Tipo B · 1"), por dia ("Qua, 23/12/2026" + "Saldo R$ 4.330,00").
- **Linha rica:** miniatura à esquerda, título, chip curto (variante/categoria), pares rótulo-valor em mono para identificadores de negócio, status com ponto, progresso pequeno.
- **Ação em massa só com seleção visível** (checkbox na primeira coluna), e a barra de ação em massa aparece só quando há seleção.
- **A busca filtra enquanto digita** (com ~300 ms de espera), mantém o termo visível com botão de limpar e mostra o estado "sem resultado" com "Limpar filtros" (ver `11-states.md`).
- **Item novo numa lista alimentada por índice ou busca** aparece a partir da resposta da escrita, sem esperar o índice alcançar (`ARC-CON-7`, `SRC-3`).
- **Itens em tempo real** (presença, "presente agora") ganham ponto no tom de sucesso no avatar e na célula, atualizados no lugar, sem carregar (`UST-2`).
- **Teclado:** setas navegam nas linhas, Enter abre o detalhe, o "…" é alcançável por Tab.
- **Coluna de momento é relativa (D22):** "Criado", "Último acesso", "Expira" em `DateText variant="timestamp"` — "há 5 minutos", "ontem", depois "20 de nov." —, o instante exato no tooltip. Data de negócio sem hora (vencimento) fica absoluta.
- **Abrir o detalhe e voltar não recarregam o documento (D21):** o detalhe abre na mesma largura da lista (D6), e o voltar dele é navegação do roteador.

## Estados

Na ordem de `UST-10`: carregando (skeleton de 5–8 linhas na primeira carga; overlay sobre as linhas numa atualização, `UST-2`) · negado (`Unavailable` no lugar das linhas, com cabeçalho e ferramentas mantidos, `UST-9`) · erro (na área da tabela, a frase do dicionário + "Tentar de novo") · primeiro uso (cabeçalho de colunas mantido) · sem resultado (com o termo e "Limpar filtros") · aba vazia (0 vindo da leitura de contagens) · parcial (página atual + navegação honesta, `UST-5`) · offline (`UST-12`) — detalhes em `11-states.md`.

## Recuse

- Coluna de id interno ou de timestamp ISO.
- Botão ou interruptor numa coluna de dado, inclusive o de aprovar.
- Paginação em modo página sem total de registros; total inventado em modo cursor.
- Abas e filtros que fazem a mesma coisa.
- Tabela espremida ou com a coluna de situação cortada. O contêiner rola na horizontal e a identidade fica fixa (`RSP-3`).
- Contagem de aba, KPI ou opção de filtro calculada a partir das linhas carregadas.
- Busca, filtro, página ou painel aberto que se perdem ao recarregar.
- Filtro aplicado que não aparece como chip.

## Mobile

- A tabela vira **lista de linhas**: avatar, nome, @, **chip de status abaixo do nome** e chevron à direita.
- Recortes viram **chips horizontais com contagem** ("Solicitações 2 · Todos 8 · Em dia 3 · A vencer 2"), roláveis, com o último cortado na borda. A contagem vem da mesma leitura de contagens.
- Busca e "+" no cabeçalho; iOS agrupa os dois numa pílula, Android usa ícones soltos.
- Aprovação inline continua: "✓ Aprovar" preenchido e "✕ Recusar" contornado abaixo do nome.
- Extrato: chips de "Ordenar / Período / Categorias" no topo, grupos por dia com saldo, valor alinhado à direita com status embaixo ("Pendente" em âmbar, "Pago" em verde).
- Filtro, ordenação e página vivem no estado de navegação da tela; um push ou deep link abre o próprio registro sobre a lista (`LST-6`).

## Exemplos

Tabela completa com as exceções destacadas, o repouso neutro e o total no plural certo ("8 membros").

![web/list-table-members-status](examples/web/list-table-members-status.webp)

KPIs + abas + fila de decisão (aqui a pílula verde "Aprovada" é legítima).

![web/list-table-approvals-kpis-tabs](examples/web/list-table-approvals-kpis-tabs.webp)

Fila com "Aprovar" e "Recusar" no "…" da linha, depois de Ver detalhes (`TBL-5`).

![web/list-requests-inline-actions](examples/web/list-requests-inline-actions.webp)

Linhas ricas agrupadas por tipo.

![web/list-grouped-rich-rows](examples/web/list-grouped-rich-rows.webp)

Extrato por dia com saldo.

![web/list-ledger-day-groups](examples/web/list-ledger-day-groups.webp)

Itens a vencer com "Marcar como pago".

![web/list-due-actions](examples/web/list-due-actions.webp)

Semana + lista por dia, dias vazios em cinza.

![web/list-week-calendar](examples/web/list-week-calendar.webp)

![web/list-notifications-unread](examples/web/list-notifications-unread.webp)

![web/list-records-status-badge](examples/web/list-records-status-badge.webp)

KPIs + filtros + tabela: só a exceção ("Bloqueada") ganha `Badge`; "Ativa" e "Gratuita" ficam em texto.

![admin/list-table-kpis-filters](examples/admin/list-table-kpis-filters.webp)

![admin/list-table-entities](examples/admin/list-table-entities.webp)

![admin/list-table-templates](examples/admin/list-table-templates.webp)

![admin/list-table-campaigns-metrics](examples/admin/list-table-campaigns-metrics.webp)

![admin/list-table-catalog-codes](examples/admin/list-table-catalog-codes.webp)

![admin/list-timeline](examples/admin/list-timeline.webp)

![iOS · list-inline-approve](examples/mobile/ios/list-inline-approve.webp) ![Android · list-inline-approve](examples/mobile/android/list-inline-approve.webp)

![iOS · list-compact-actions](examples/mobile/ios/list-compact-actions.webp) ![Android · list-compact-actions](examples/mobile/android/list-compact-actions.webp)

![iOS · list-rich-cards](examples/mobile/ios/list-rich-cards.webp) ![Android · list-rich-cards](examples/mobile/android/list-rich-cards.webp)

![iOS · list-ledger](examples/mobile/ios/list-ledger.webp) ![Android · list-ledger](examples/mobile/android/list-ledger.webp)

![iOS · list-orders-tabs-chips](examples/mobile/ios/list-orders-tabs-chips.webp) ![Android · list-orders-tabs-chips](examples/mobile/android/list-orders-tabs-chips.webp)

![iOS · list-tabs-live](examples/mobile/ios/list-tabs-live.webp) ![Android · list-tabs-live](examples/mobile/android/list-tabs-live.webp)

![iOS · list-event-card](examples/mobile/ios/list-event-card.webp) ![Android · list-event-card](examples/mobile/android/list-event-card.webp)

![iOS · list-notifications-modal](examples/mobile/ios/list-notifications-modal.webp) ![Android · list-notifications-modal](examples/mobile/android/list-notifications-modal.webp)

![iOS · list-files-grouped](examples/mobile/ios/list-files-grouped.webp) ![Android · list-files-grouped](examples/mobile/android/list-files-grouped.webp)

Chips de recorte certos; **"Em dia" em chip verde em toda linha é o anti-exemplo** da regra do repouso.

![iOS · list-status-chips](examples/mobile/ios/list-status-chips.webp) ![Android · list-status-chips](examples/mobile/android/list-status-chips.webp)

## Antes de terminar

- [ ] Olhando só a coluna de situação, em até 3 s dá para apontar todas as exceções.
- [ ] No máximo 2 variantes de `Badge` na tela em repouso.
- [ ] A primeira coluna identifica o item e fica fixa quando a tabela rola.
- [ ] Em 1280 px a tabela cabe ou rola dentro do contêiner; nenhuma coluna é cortada pela página.
- [ ] A paginação segue o modo do contrato; o total aparece no modo página, e o estado sem resultado está desenhado.
- [ ] Busca, filtros, ordenação, aba, página e painel aberto sobrevivem a recarregar.
- [ ] Toda contagem vem da leitura de contagens; nada é contado no cliente.
- [ ] As ações da linha estão no "…", vêm do `can` da linha: a que não cabe na situação some, a sem permissão ou no limite do plano fica inerte com motivo.
- [ ] Nenhuma coluna de dado age, e nenhuma linha faz leitura própria.
- [ ] O "…" começa por Ver detalhes (e Editar, quando editável), e o clique na linha abre esse mesmo Ver detalhes.
