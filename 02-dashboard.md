# Dashboard

> **Contexto necessário**: que decisão a pessoa toma ao abrir esta tela, qual período importa, o que "pede atenção", de qual leitura do contrato vem cada número.

Um dashboard responde a três perguntas, nesta ordem: **como estou?**, **o que mudou?** e **o que preciso fazer agora?** Gráfico que não responde a nenhuma das três sai.

## Anatomia

1. **Número-herói** no topo, um só, grande: o saldo, o nível, o total do período. Ao lado ficam as ações que mexem nele ("Receita" primária, "Despesa" secundária) e um botão de ocultar valor quando é dinheiro.
2. **Seletor de período** colado ao número ("Este mês"), com entradas e saídas resumidas ao lado (↗ R$ 7.950,00 · ↘ R$ 3.879,90). O período fica no endereço (`ARC-DEL-8`) e vai para o backend com o fuso de quem usa.
3. **Gráfico principal** de largura total, com legenda curta e cores com significado, dos tokens do tema (entrou = tom de sucesso, saiu = tom de erro).
4. **Blocos de detalhe** em duas colunas: um decompõe o número (categorias com barra e %) e o outro lista o que vence ("Próximos vencimentos" com contador e "Ver tudo").
5. (Operacional) **Cartões de KPI (`Stat`) + tabela do dia** — ver `00-foundations.md`.

## Regras

- **Todo número vem de uma leitura do contrato.** Contagem por recorte vem da leitura de contagens (`TBL-9`, `CTL-13`); total e saldo vêm do resumo que o backend publica. Nada é somado no cliente a partir das linhas carregadas. Enquanto a leitura carrega ou depois que falha, o cartão não mostra número — nunca um "0" falso.
- **Ação pendente sobe.** (Quando a casca tem a faixa de alerta, é nela que a pendência aparece, e só nela; ver `00-foundations.md` › Casca.) "A pagar: R$ 1.350,00 em despesas ainda não quitadas" vira uma faixa clicável (`AttentionStrip`, tom de aviso) acima do histórico, que leva à lista filtrada. A pessoa vê o problema antes da estatística.
- **Progresso em anel ou barra com meta explícita** ("2.270 / 4.000", "Etapa 1 de 3 · 6 de 8 sessões"). O número sem meta não diz se está bom.
- **Todo bloco tem saída.** "Ver tudo", "Detalhes" ou o próprio bloco clicável levam à listagem filtrada, com o filtro no endereço.
- **Admin: filtros globais na primeira linha** (período, plataforma, perfil), no endereço, e abas por tema. Aba "em breve" fica inerte com a etiqueta e o motivo (`UST-8`), não some nem quebra.
- **Ranking com barra proporcional** e variação percentual por item; a variação negativa fica no tom de erro.
- **Dashboard pessoal mostra identidade + progresso + atalhos;** dashboard operacional mostra números + fila do dia.

## Estados

Cada bloco tem o próprio resultado, na ordem de `UST-10`:

- **Carregando:** skeleton com a forma dos blocos na primeira carga; numa atualização com conteúdo válido na tela, overlay sobre o bloco, não skeleton (`UST-2`).
- **Negado:** o bloco que a pessoa não pode ver vira `Unavailable` no lugar dele, com a permissão que falta e nunca o dado protegido (`UST-9`, `PRM-4`). Os outros blocos continuam.
- **Erro num bloco:** o bloco mostra a frase do dicionário para o código e "Tentar de novo" quando a falha é transitória; os outros continuam.
- **Período sem dado:** cartões com 0 real, gráfico com "Sem movimentação neste período".
- **Parcial:** dado insuficiente para tendência (só o número, sem delta).
- **Offline:** o que já carregou fica, com a hora da última atualização; número que só a rede sabe agora mostra "—" (`UST-12`).

## Recuse

- Quatro cartões de KPI sem relação com a tela de baixo ("hero metrics" decorativas).
- Número contado no cliente a partir das linhas que vieram numa página.
- Gráfico de pizza para mais de 4 categorias; use barras horizontais ordenadas.
- Gráfico vazio sem explicação. Com um ponto só, mostre o número e "Dados insuficientes para tendência", como o bloco "Novos usuários" em `admin/dashboard-overview-widgets.webp`; nunca um ponto solto num gráfico vazio.
- Variação percentual sem base ("+100%" com 1 cadastro). Mostre o absoluto.

## Mobile

- Número-herói centralizado com ações redondas logo abaixo (Receita, Despesa, Categorias, Extrato), com rótulo sob cada ícone.
- Grade de tiles 2×N para atalhos e números. O tile de destaque (progresso principal) ganha a cor de acento cheia.
- Faixa horizontal rolável para cartões de documento e de "presentes agora". O corte do último cartão indica que há mais.
- Barra de abas inferior com o "+" central para criar (só no nativo; ver `13-mobile.md`).
- Atualização manual por puxar para atualizar, mantendo o conteúdo na tela (`UST-2`).

## Exemplos

Herói, período, pendência, gráfico, decomposição, vencimentos.

![web/dashboard-finance-balance-chart](examples/web/dashboard-finance-balance-chart.webp)

Identidade + anel de progresso + números + inventário com meta.

![web/dashboard-personal-progress](examples/web/dashboard-personal-progress.webp)

KPIs do dia + tabela com ação por linha.

![web/dashboard-ops-kpis-table](examples/web/dashboard-ops-kpis-table.webp)

![admin/dashboard-overview-widgets](examples/admin/dashboard-overview-widgets.webp)

![admin/dashboard-analytics-filters-chart](examples/admin/dashboard-analytics-filters-chart.webp)

![admin/dashboard-ranking-bars](examples/admin/dashboard-ranking-bars.webp)

![admin/dashboard-jobs-status](examples/admin/dashboard-jobs-status.webp)

![iOS · dashboard-finance](examples/mobile/ios/dashboard-finance.webp) ![Android · dashboard-finance](examples/mobile/android/dashboard-finance.webp)

![iOS · dashboard-home-personal](examples/mobile/ios/dashboard-home-personal.webp) ![Android · dashboard-home-personal](examples/mobile/android/dashboard-home-personal.webp)

![iOS · dashboard-home-business](examples/mobile/ios/dashboard-home-business.webp) ![Android · dashboard-home-business](examples/mobile/android/dashboard-home-business.webp)

![iOS · dashboard-progress](examples/mobile/ios/dashboard-progress.webp) ![Android · dashboard-progress](examples/mobile/android/dashboard-progress.webp)

![iOS · dashboard-stats-chart](examples/mobile/ios/dashboard-stats-chart.webp) ![Android · dashboard-stats-chart](examples/mobile/android/dashboard-stats-chart.webp)

## Antes de terminar

- [ ] Há um número claramente maior que todos os outros.
- [ ] O bloco que pede ação está acima do primeiro gráfico.
- [ ] Cada bloco tem "Ver tudo" ou é clicável.
- [ ] Período e meta estão escritos na tela, e o período está no endereço.
- [ ] Cada número vem de uma leitura do contrato; nenhum mostra "0" enquanto carrega ou depois de falhar.
- [ ] Cada bloco tem carregando, negado, erro e vazio desenhados.
- [ ] Nenhum delta percentual sem base.
