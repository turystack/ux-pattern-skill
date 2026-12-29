# Fundamentos — vale para toda tela

> **Contexto necessário**: superfície (app de gestão web, superfície pública web ou app nativo), quem usa a tela e qual decisão ela apoia.

A casca e o cabeçalho são iguais em todas as telas do produto; o que muda é o miolo. Quem aprende uma tela aprende todas.

Esta skill decide **usabilidade**: o que aparece, em que ordem, com que peso e com que saída. Componente, estados, texto de erro, negação, endereço e contratos são decididos pelas leis de engenharia, que esta skill cita pelo id (`UST-7`, `RSP-1`…) e não reescreve. **Quando esta skill e uma lei divergirem, vale a lei.**

## Decisões da pessoa dona (roadmap 33, 2026-11-28)

Revisão da pessoa dona sobre o projeto gerado. **Onde uma decisão abaixo contraria os prints ou outra seção desta skill, vale a decisão** — nenhum agente volta atrás nesses pontos. Cada uma é conferida mecanicamente (`cli/src/commands/create/templates/web-laws.test.ts`, bloco "the owner decisions of roadmap 33").

| # | Decisão | Onde |
|---|---|---|
| D1 | **Cabeçalho da lateral: só o ícone do projeto + o nome da empresa com o `@endereço` (slug) embaixo** — o ícone é a marca única do projeto, o mesmo arquivo do favicon (`packages/theme/brand/favicon.svg`, servido por todo app como `/favicon.svg`), nunca um ícone de biblioteca nem uma cópia por app; o documento fiscal (CNPJ) no lugar do endereço quando o modelo tem. Nome e endereço alinhados entre si à esquerda e, como bloco, centrados na vertical com o botão de recolher (D5) (`Layout.Sidebar.Brand` com `logo`, `subtitle` e `action`). **É texto, nunca menu:** o cabeçalho não abre seletor nem guarda ação de gestão (nada de `ScopeSwitcher variant="inline"`, nada de Nova/Editar/Excluir organização). Gerir a organização mora no modal de configurações (D3). Substitui a decisão de 2026-11-28 (o nome como seletor inline). Testes: "heads the rail with the mark, the company and its address, and never puts a menu or a management action in it" e "draws the rail’s mark from the same file every app serves as its favicon". | Casca |
| D2 | **Barra superior sem borda.** | Casca |
| D3 | **Trocar ≠ gerir.** *Trocar*: seletor de organização/espaço na lateral, acima do primeiro item, em cartão (`ScopeSwitcher variant="card"`), diferente dos itens — **só com mais de uma organização ou `workspace_mode === 'multi'`**; sem nada para trocar, não há cartão (o cabeçalho já nomeia a empresa, D1). Lista de organizações só com mais de uma (com uma só, o grupo vai com `listed: false`); lista de espaços só se o `workspace_mode` permite vários. O seletor **só troca**: nenhuma ação de criar, editar ou excluir nele. *Gerir*: **abas de gestão no modal de configurações**, num grupo do trilho com o nome da organização, depois das seções da pessoa — **Organização** (nome · endereço · espaços; Editar; Nova organização; Excluir no fim, isolado, vermelho, confirma com o impacto) sempre que a sessão age por uma organização, e **Espaços de trabalho** (lista com "Opções" por espaço: Renomear · Excluir; "Novo espaço") só com `workspace_mode === 'multi'`. Ação sem permissão fica inerte com o motivo, nunca some. Não há telas "Organização" nem "Espaços" no trilho. Testes: "manages the organization and its workspaces in the account settings, never in the rail". | Casca, `09-settings.md` |
| D4 | **Idioma no menu da conta (controle segmentado, D17) e na aba Preferências do modal de configurações; fuso só em Preferências.** Nunca na barra superior. Os dois aplicam na hora (otimista) e voltam com o motivo se a API recusar (no menu, num aviso). | `09-settings.md` |
| D5 | **Ícone de recolher a lateral = painel** (`PanelLeftIcon`), igual ao da referência, nos dois estados. | Casca |
| D6 | **Contêiner menor e respiro maior, o mesmo em toda página**: o shell usa o respiro `lg`; toda página — início, lista e detalhe — passa pelo template de página do `packages/web-ui` (`ApplicationPage`: `Layout.Content maxWidth="lg"` + `Page` sem largura própria). **O detalhe tem a mesma borda esquerda e a mesma largura da sua lista** (pessoa dona 2026-12-02, substitui o `Page width="wide"` do detalhe). Nenhuma rota monta `Layout.Content` ou `Page` à mão. Nada de 100% da largura com respiro pequeno. Teste: "sets every page of a product app in the one page container, detail as wide as its list". | Casca, `05-detail.md` |
| D7 | **Membros e convites numa tela só**, com abas `Membros · Pendentes (n)` (a contagem é o total da API), alinhadas ao início do trilho (`Tabs block`), nunca esticadas na largura; "Convidar" no cabeçalho da tela. | `03-list.md` |
| D8 | **Toda ação confirma com diálogo** — inclusive as não destrutivas ("Reenviar", "Mudar papel", "Sair"; a pessoa dona confirmou que "Sair" da conta também confirma — teste "asks before signing out, and hands the sign-out to the app once confirmed", em `packages/web-ui`). Ficam de fora só o envio de um formulário, uma preferência que aplica na hora (aparência e idioma no menu da conta, D17) e a troca de contexto do seletor. Excluir a organização ou um espaço, agora nas abas de gestão (D3), confirma com o impacto. | `08-overlays.md` |
| D9 | **Menu de ações da linha = "Opções"**: a coluna se chama "Opções", o gatilho "…" tem o nome "Opções de <item>" e **cada item tem ícone**. Vale para toda tabela, incluindo membros e sessões; a coluna de opções não tem fundo diferente. **O menu aberto sempre começa com o rótulo "Opções"** (o `ActionMenu` do react-ui o escreve) e **o "…" fica centralizado na célula**: a coluna é uma só para toda tabela, `useRowActionsColumn` do `packages/web-ui` (2026-11-29). Teste: "gives every table with row actions the one centred Options column". | `08-overlays.md`, `03-list.md` |
| D10 | **"Linhas por página" só oferece tamanhos até o `maxLimit` da rota** e volta à página 1. **Trocar o tamanho é um evento só** (`onRowsPerPageChange`, sem um `onPageChange(1)` ao lado), que leva o tamanho e a página 1 juntos ao endereço — e o tamanho chega à requisição, no Design (o servidor do contrato pagina a lista do mock) e na API (2026-11-29). Teste: "hands a new page size up whole, and proves it reaches the request". | `03-list.md` |
| D11 | **Busca sempre aberta, com placeholder "Pesquise por …" / "Search by …"**, e, abaixo dela, **sempre algum filtro válido para a lista** (nunca uma linha de filtros vazia). | `03-list.md` |
| D12 | **Segurança: Senha e E-mail no mesmo formato de linha** (ícone, nome, valor atual, ação); o título da seção não se repete dentro dela; o subtítulo diz o que a seção guarda. | `09-settings.md` |
| D13 | **Meu perfil em dois cartões: o de identidade (foto, nome, "papel · organização") e o de dados** (pessoa dona, dezembro de 2026), com uma linha por dado, cada uma com ícone, rótulo, valor e, à direita, o botão **"Alterar"**, que abre um diálogo editando **só aquele campo** (nome; e-mail com verificação; senha com o medidor de força). **Nenhum formulário aberto, nenhum campo editado na linha** (`EditableText` saiu, pessoa dona 2026-11-29 — substitui a edição na linha de 2026-11-28). **Organização e papel não são linhas**: a pessoa não os muda ali, e o cartão de identidade já os diz (substitui a linha só de leitura de 2026-12-01). O e-mail muda de verdade: diálogo em dois passos — novo endereço, depois o código enviado a ele (`IAM-29`). Peça: `ApplicationSettingRow`. Teste: "opens no profile form: every changeable row has a Change that opens its dialog; read-only rows have none". | `06-form.md`, `09-settings.md` |
| D14 | **Senha nova com o medidor de força** (`PasswordInput showStrength`) no lugar do texto de regras; a regra só aparece como erro. | `06-form.md`, `01-auth.md` |
| D15 | **Detalhe segue `05-detail.md` literalmente**: voltar, eyebrow + título + chip, ações no título, cartão de situação, seções rótulo/valor (valores legíveis: o idioma pelo nome, nunca o código), abas com a ativa no endereço e alinhadas ao início (`Tabs block`). | `05-detail.md` |
| D16 | **Menu da conta sempre no fim da barra superior, como avatar, em todo app — o backoffice incluído.** Nunca no rodapé da lateral nem como linha com nome e e-mail. Nele, nesta ordem: quem está conectado · as seções das configurações com ícone (Meu perfil, Preferências…) · as escolhas do D17 · Sair. Gestão da organização não entra no menu (D3). Teste: "keeps the account menu in the header of every app". | Casca, `09-settings.md` |
| D17 | **Aparência e Idioma como controles segmentados dentro do menu da conta** (2026-11-29): cada um com rótulo pequeno, em caixa alta e apagado ("APARÊNCIA", "IDIOMA") sobre uma pílula de segmentos — Aparência = Sistema · Claro · Escuro, cada um com ícone; Idioma = cada idioma do repositório pelo próprio nome, só onde há mais de um. Aplicam na hora e deixam o menu aberto; nada de linha que abre um seletor. Peça: `AccountMenu` do react-ui com `appearance` e `preferences`. Testes: "gives every account menu the appearance, and the language where there are several, as choices in the menu"; no navegador, E2E que troca para Escuro (classe `dark` no `<html>`, mantida após recarregar) e para outro idioma (o texto muda e fica após recarregar). | Casca, `09-settings.md` |
| D18 | **Lista padrão: o espaço entre as ferramentas (busca + filtros) e a tabela vem do template de lista** — `ApplicationList` do `packages/web-ui`, o mesmo ritmo da página, esteja a lista logo sob o título ou dentro de uma aba. Nenhuma tela monta esse espaçamento à mão (2026-11-29). Teste: "composes every list screen from the one list template, spaced by it alone". | `03-list.md` |
| D19 | **Título de toda página com ícone** — o mesmo do item da navegação quando a página tem um (Membros = pessoas, Papéis = escudo, Organizações = prédio); o detalhe herda o da lista. Vem do cabeçalho de página do `packages/web-ui` (`ApplicationPageHeader`, `icon` obrigatório) (2026-11-29). Teste: "titles every page with an icon, its rail item’s where it has one". | Casca |
| D20 | **Prova de endereço por código = o diálogo compartilhado `ApplicationCodeVerification`** do `packages/web-ui` (pessoa dona 2026-12-02: "esse modal ficou muito pobre"): cabeçalho com o ícone num quadrado tingido + título + uma linha dizendo por quê; os dois passos visíveis ("Envie o código" · "Digite o código"); passo 1 com o endereço (cartão com o estado, ou o campo do novo endereço) e a lista do que a prova dá, "Enviar código" largura total + "Cancelar"; passo 2 com o endereço em destaque, o `OTPInput` grande e centralizado que **se envia sozinho nos seis dígitos**, "Verificar" largura total (inerte com o motivo até completar), "Reenviar código em 0:45" → "Reenviar código" e a dica (spam; vale uma vez, por poucos minutos); o sucesso **dentro do diálogo** (ícone, título, endereço, "Concluir") **sem toast**. Recusa dentro dele; inesperado em toast + relatório; fechar com algo digitado pergunta. Nenhum diálogo de código montado à mão. Teste: "the code dialog of 2026-12-02". | `08-overlays.md`, `06-form.md` |
| D21 | **Navegar nunca recarrega o documento** (pessoa dona 2026-12-02: o voltar do detalhe "dá um clarão branco"). Todo link que o react-ui desenha — o voltar do cabeçalho, migalha, botão ou cartão com `href` — segue o roteador do app: cada app entrega o `navigate` do TanStack Router ao `TuryProvider` (`navigation`). Clique simples num endereço do app = navegação no cliente; Ctrl/Cmd/Shift/botão do meio, nova aba e endereço de fora ficam com o navegador; continua um `<a href>` de verdade. Nenhum `<a>` cru nas telas. Testes: "hands every app’s router to React UI, so its links never reload the document"; E2E "goes back to the list in the same document, without a reload". | Casca, `05-detail.md` |
| D22 | **Momento é relativo** (pessoa dona 2026-12-02: "Criado em 02/12/2026 — nunca exibir datas assim"). Todo instante na tela (`*_at`: criado, convidado, último acesso, expira…) usa `DateText variant="timestamp"`, a regra do GitHub/Linear/Slack: até 1 min "agora"; até 1 h "há 5 minutos"; até 1 dia "há 3 horas"; depois dias de calendário no fuso de quem lê, "ontem", "há 3 dias", até 7 dias; daí a data curta, "20 de nov." (o ano só se não for o atual). O futuro espelha ("em 3 horas", "amanhã"). Atualiza sozinho a cada minuto; a data e a hora exatas, com o fuso, aparecem num tooltip no hover e no foco. **A linha:** é `timestamp` o que é um instante (tem hora, termina em `_at`); fica `variant="date"`, absoluto, o que é um dia de negócio sem hora (aniversário, vencimento, `*_on`, `*_date`) — "em 3 dias" mudaria de dia em outro fuso. Nenhuma data formatada à mão. Teste: "reads every moment (an _at value) as a timestamp: relative, the exact instant on hover". | `03-list.md`, `05-detail.md` |

## Casca da aplicação (web)

- **Barra lateral fixa à esquerda** (`Layout.Sidebar` do react-ui), nesta ordem: **ícone do projeto + nome da empresa com o `@endereço` embaixo (D1)**, texto puro, com o toggle de recolher (ícone de painel, D5) → seletor de organização/espaço em cartão (`ScopeSwitcher`, D3), só quando há o que trocar, e que só troca → itens de navegação com ícone. Gerir a organização e os espaços é aba do modal de configurações (D3), nunca o cabeçalho. A conta não fica na lateral: é o avatar no fim da barra superior, em todo app (D16). Recolher a lateral para só ícones é comportamento do próprio `Layout` (a pessoa recolhe), não uma regra de largura desta tela.
- **Item ativo = fundo preenchido + ícone sólido.** Os outros: ícone em traço, texto neutro. Nunca só mudar a cor do texto.
- **Barra superior fina e sem borda (D2):** atalhos globais à esquerda (Início, Explorar) e, à direita, busca global e paleta de comando (`SpotlightSearch`, `⌘K`), conversas, notificações com contador, avatar. **O idioma não fica aqui** (D4).
- **Contêiner (D6):** toda página fica num contêiner de largura máxima com respiro largo; o detalhe tem a mesma largura da sua lista.
- **Um contexto, um seletor.** O que a lateral troca (organização, espaço, unidade) vale para a tela inteira e não ganha outro seletor na página. Com "todos" escolhido, a tela mostra tudo dizendo de qual é cada parte; o formulário que precisa de um só pergunta nele, e só nesse caso.
- **O alerta que segue a pessoa mora num lugar só.** Quando a casca tem uma faixa de alerta, a pendência aparece nela (e na central de notificações) e **não se repete no corpo** de cada página. No corpo ficam o erro da própria leitura ou do formulário e a situação do registro aberto.
- **Criação global** (o que a pessoa cria de qualquer lugar) mora na barra superior — um botão "+" com o menu do que se cria — ou como comando da paleta (`SpotlightSearch`). **O web não tem botão flutuante (FAB):** o react-ui não tem esse componente. Um "+" flutuante no web é anti-exemplo. O "+" central existe só na barra de abas do app nativo (`13-mobile.md`).
- **Ferramentas de tela cheia saem da casca** (ver `12-editor.md`). A autenticação não é tela do produto: mora em `apps/auth` (ver `01-auth.md`).
- Seções com subnavegação própria (financeiro, comércio) trocam a lista da lateral por um menu local com "← Voltar" no topo.

Prints

![web/list-table-members-status](examples/web/list-table-members-status.webp)

Backoffice na mesma casca: título com ícone, subtítulo na língua de quem usa, KPIs, busca e filtros acima da tabela.

![admin/list-table-kpis-filters](examples/admin/list-table-kpis-filters.webp)

## Vocabulário: o nome de cada peça no react-ui

O react-ui é a base de componentes do web e é **só leitura para o produto**. O que faltar se resolve com o que existe, e a pessoa fica sabendo o que falta, com uma recomendação; um primitivo do projeto (`src/ui`) só quando ela pede, nunca uma peça redesenhada na tela (`turystack-harness` › `HRN-27`, `USO-3`, `USO-5`). No nativo, cada peça tem o equivalente `Tury*` do native-ui (`13-mobile.md`).

| Esta skill diz | Componente |
|---|---|
| painel lateral | `Sheet` (`md` por padrão, `lg` só com densidade provada — `TBL-7`) |
| pílula de status | `Badge`: `destructive` (vermelho) · `warning` (âmbar) · `success` (verde); o repouso é texto sem `Badge` |
| menu "…" | `ActionMenu`: gatilho só de ícone ⋯ com nome acessível "Opções de <item>" (`ACC-1`, `TBL-5`), rótulo "Opções" no topo do menu, coluna "Opções" com o "…" centralizado (`useRowActionsColumn`), ícone em cada item (D9) |
| paleta de comando (`⌘K`) | `SpotlightSearch` |
| cartão de número (KPI) | `Stat` |
| faixa âmbar de pendência | `AttentionStrip` |
| seletor de contexto | `ScopeSwitcher` |
| vazio | `EmptyState` |
| indisponível / sem permissão | `Unavailable` (`UST-9`) |
| código de verificação | `OTPInput` |
| filtros | `FilterBar` + um `FilterChip` por filtro aplicado (`LST-4`) |
| confirmação | `Confirm`; com efeito em outros registros, `ActionImpact` (`COM-8`, `ARC-CON-11`) |
| carregando | `Skeleton` · `Loaded` · `LoadingOverlay` · `LoadingBar` da casca (`UST-2`) |
| cabeçalho de página | `Page.Header` (`RTE-8`), composto pelo `ApplicationPageHeader` do `packages/web-ui`, com ícone obrigatório (D19) |
| corpo de lista | `ApplicationList` do `packages/web-ui`: ferramentas + tabela, com o espaço entre as duas (D18) |
| campo de formulário | `Form.Field` (`FRM-12`) |

**O que o primitivo garante não é decisão da tela:** anel de foco, contraste, estilo do rótulo, borda vermelha do campo inválido, aparência do controle inerte e área de toque (`AXS-3`, `AXS-5`, `AXS-7`, `AXS-9`). A tela compõe o primitivo; a crítica mede os números (ver "Acessibilidade").

## Responsivo (web)

A superfície decide a largura (`RSP-1`).

- **App de gestão** (painel, admin, console, back office): **só desktop**, desenhado para janela de **≥ 1280 px** e fluido acima. Não há reorganização por largura, não há variante de celular, não há "modo mobile". Quem está no celular usa o app nativo (`13-mobile.md`). Tabelas densas são desenhadas para 1440 px e conferidas em 1280.
- **Tabela mais larga que o contêiner rola dentro do próprio contêiner**, com a **coluna de identidade fixa à esquerda** (`RSP-3`, `TBL-1`). Cada coluna declara largura e truncamento. Nenhuma coluna some por falta de largura: a de situação continua na tabela, alcançável pela rolagem.
- **Superfície pública** (landing, checkout, página pública ou de compartilhamento, autenticação — o projeto declara quais): **responsiva e mobile-first**. A coluna estreita é a base e a largura é melhoria (`RSP-1`). O alvo de toque é lido como 44 px, porque é tocado num celular (`RSP-4`).
- **Breakpoint só dos tokens do design system** (`RSP-2`), nunca um px inventado.

## Cabeçalho de página

Ordem fixa, de cima para baixo (`Page.Header`, `RTE-8`):

1. **Breadcrumb ou link de volta** ("← Pai") quando a página é filha (detalhe, formulário). É **um dos dois**, escolhido pelo design do projeto e igual no app inteiro. Página de topo não leva nenhum.
2. **Ícone + título H1** curto, o nome do objeto ou da coleção ("Membros", "Novo item", nome da pessoa). O ícone é o do item da navegação quando a página tem um; o detalhe usa o da sua lista (D19).
3. **Subtítulo de uma linha** dizendo para que a tela serve, na língua de quem usa ("Quem faz parte da organização.", "Entradas e saídas, dia a dia."). Um subtítulo que só repete o título é melhor apagar.
4. **Ação principal à direita**, alinhada ao título: botão preenchido com ícone "+" e verbo ("Adicionar", "Nova venda", "Registrar entrada").
5. **Painel e diálogo têm o mesmo par**, título e uma linha curta; no painel de um registro, a linha é a situação com o dado principal.
6. **Abas** abaixo, quando a coleção tem recortes. A aba mostra contagem quando a contagem ajuda a decidir ("Solicitações 2", "Pendentes 3"); o número vem da leitura de contagens (`TBL-9`). **Em janela e painel, as abas ficam fixas no cabeçalho** e só o conteúdo rola (`08-overlays.md`).

## Hierarquia de ação

- **Primária:** preenchida, **uma por contexto** (página, painel, diálogo, passo). Uma ação de **modo** (Simular, Pré-visualizar) pode ser preenchida dentro de uma toolbar flutuante de editor, nunca na barra do cabeçalho.
- **Secundária:** contorno ou fundo sutil ("Despesa" ao lado de "Receita", "Compartilhar", "Voltar" no wizard).
- **Terciária:** só texto ("Cancelar" em formulário e diálogo, "Esqueci minha senha", "Ver tudo", "Limpar filtros").
- **Destrutiva:** texto ou ícone vermelho, **separada** das outras (último item do menu, lado oposto do primário). Nunca é o botão preenchido de uma tela comum, e **sempre passa por confirmação** (`UST-7`, ver `08-overlays.md`).
- **Toda ação confirma (D8):** não só a destrutiva — reenviar, mudar papel, sair também abrem um `Confirm` que diz o efeito. Ficam de fora o envio de formulário, a troca de contexto e o que aplica na hora e **volta com o mesmo gesto** (interruptor, marcar como lida, arquivar, filtro, reordenar).
- **Ações por linha** vão para o `ActionMenu` "…" no fim da linha; a linha inteira clicável abre o detalhe. O `can` daquela linha decide cada item: fora, inerte com motivo ou habilitado (`PRM-6`, `TBL-5`).
- **A causa decide se a ação fica** (`ARC-ERR-9`). **O que a pessoa pode destravar sem o registro mudar** — a permissão que falta, o plano, o limite da conta, um cadastro pendente — fica **inerte com motivo, nunca escondido**. **O que a situação do registro já descarta some**: fatura paga não tem "Pagar", pedido entregue não tem "Entregar"; a situação ao lado já diz. Quem separa os dois é o código do veredito, numa lista só do app, nunca a tela.
- **Inerte com motivo** (`UST-8`): o controle continua visível e alcançável pelo teclado. O motivo é uma frase do catálogo que aparece no hover e no foco e é lida pelo leitor de tela com o controle (`ACC-8`); no nativo, o toque abre o motivo (`AXS-5`). Vale também para a primária de um formulário curto ou de um passo que ainda não está válido: o motivo diz o que falta ("Escolha um tipo para continuar"). **A única inércia sem frase é a do envio em andamento** — o spinner do botão já é o motivo. A aparência do inerte é do primitivo.

## Linguagem de status

- **Três temperaturas e um neutro, nas variantes do `Badge`:** `destructive` (vermelho) = o problema já aconteceu (vencido, recusado, reprovado); `warning` (âmbar) = vai acontecer ou espera alguém (vence em 30 dias, pendente, aguardando); `success` (verde) = confirmação; neutro = estado de repouso, sem ação, em texto sem `Badge`.
- **`Badge` com ponto** para status em tabela/lista; **texto no tom da temperatura** para datas dentro da célula ("venceu 02/10/2026" no tom de erro, "vence 14/12/2026" no tom de aviso).
- **O repouso não ganha `Badge`.** "Em dia" ou "Ativa" ficam como texto neutro. **Verde vira `Badge` só quando a confirmação é a notícia**: uma decisão recém-tomada numa fila (Aprovada × Pendente × Recusada), um pagamento que acabou de cair. Assim a coluna de situação fica legível por varredura. Teste: **no máximo 2 variantes de `Badge` na tela em repouso.**
- **Status do objeto fica no topo à direita do título** no detalhe ("Aprovado", "Inscrições abertas").
- **Instante relativo, dia de negócio absoluto** (D22): o que aconteceu ou vai acontecer numa hora é `DateText variant="timestamp"` ("há 20 horas", "ontem", depois "20 de nov."), com o instante exato no tooltip; um prazo sem hora é data absoluta ("vence 22/05/2027").

Prints que seguem a regra: `examples/web/list-table-members-status.webp` (exceções em pílula, "Em dia" neutro). Prints que a quebram, para não copiar: `examples/mobile/{ios,android}/list-status-chips.webp` ("Em dia" em chip verde em toda linha de repouso). `examples/web/list-table-approvals-kpis-tabs.webp` é uma fila de decisão, onde a pílula verde é legítima.

Segue a regra:

![web/list-table-members-status](examples/web/list-table-members-status.webp)

Quebra a regra — não copie:

![iOS · list-status-chips](examples/mobile/ios/list-status-chips.webp) ![Android · list-status-chips](examples/mobile/android/list-status-chips.webp)

Fila de decisão, onde a pílula verde é legítima:

![web/list-table-approvals-kpis-tabs](examples/web/list-table-approvals-kpis-tabs.webp)

## Formatação

- **Formate pelo formatador da plataforma**, na locale ativa e na região de quem lê, com o relógio de 12/24 h dela: data, hora, número, dinheiro e tamanho de arquivo (`TXT-8`). Nunca concatene moeda, data ou separador à mão.
- **Uma locale por app, para texto e formato** (`TXT-1`, `TXT-8`): a língua das palavras e a dos números, datas e dinheiro são a mesma. Texto em inglês com "1.204 ms" ou "R$ 1,3 mi" é defeito; a moeda (BRL) não muda a locale, só o símbolo. O dinheiro abreviado e o completo da mesma tela saem do mesmo formatador.
- **O mesmo nome, o mesmo valor:** um plano, um método de pagamento ou um status tem a mesma grafia e o mesmo preço em todas as telas do produto ("Pix", nunca "PIX" numa e "Pix" noutra).
- **Plural vem das formas de plural do dicionário** ("1 registro", "9 registros"), nunca "registro(s)" nem um ternário de contagem (`TXT-8`, `TXT-1`).
- **Nunca mostre dado técnico cru:** nome interno de um tipo de registro (`team_membership`, `TXT-9`), fornecedor por trás do produto (diga o que importa: "o pagamento"), data ISO (`2025-12-30T22:10:00.000Z`), valor de enum (`password_reset`), id interno, nome de flag ou variável de ambiente (`ARC-ERR-5`). O valor de um conjunto fechado é `snake_case` minúsculo no contrato (`TAB-10`); a tela mostra o rótulo do i18n para aquele valor.
- **Id interno nunca aparece; identificador de negócio, sim.** Protocolo, código do pedido ou número do documento aparecem em mono e com botão de copiar (`CopyButton`).
- **Valor ausente:** "Não informado" com ação de completar quando a pessoa pode completar; "—" em célula de tabela ou campo nulo onde a ausência é normal (`UST-5`).
- **Valor monetário** alinhado à direita, com sinal explícito em movimentações ("+ R$ 3.600,00", "– R$ 1.140,00").
- **Filtro de período envia o fuso de quem usa**, e a lista e as contagens leem o mesmo fuso (`TBL-9`).

## Cartões de número (KPI)

- `Stat`: ícone pequeno num quadrado no topo, **número grande**, rótulo curto embaixo. Opcional: delta comparativo ("+12% vs. 30 dias anteriores").
- **O número vem do contrato, nunca da contagem das linhas carregadas.** O KPI que resume um recorte da lista lê a leitura de contagens (`TBL-9`, `CTL-13`). Enquanto essa leitura carrega ou depois que ela falha, o cartão não mostra número — nunca um "0" falso.
- **Sem base, sem delta.** Se o período anterior é zero ou tem amostra mínima, oculte a porcentagem e mostre o absoluto.
- 3–4 por linha, **acima** da lista que eles resumem. Cada número corresponde a um recorte que a pessoa consegue abrir (aba ou filtro).
- Zero real é um valor válido: mostre "0", não esconda o cartão.

Prints

![web/list-table-approvals-kpis-tabs](examples/web/list-table-approvals-kpis-tabs.webp)

![web/dashboard-ops-kpis-table](examples/web/dashboard-ops-kpis-table.webp)

Cada KPI é um recorte que os filtros abrem; o zero real aparece ("0 Em tolerância").

![admin/list-table-kpis-filters](examples/admin/list-table-kpis-filters.webp)

## Identidade de pessoas e entidades

- **Uma peça por entidade** (`Identity`: foto ou iniciais, nome, a informação principal dela), a mesma na tabela, na lista, no painel, no diálogo e **nas opções e no valor escolhido de um seletor** (`COM-6`). Nome solto ou link no lugar dela é a peça que faltou.
- **Avatar com iniciais** quando não há foto, sempre no mesmo lugar (início da linha). A ausência ("Sem responsável") usa a mesma peça, com avatar neutro, na mesma letra e tamanho.
- **Nome em destaque + @usuário em cinza** embaixo. O @ é o identificador estável; o nome pode repetir.
- Selo de verificado ao lado do nome, nunca no lugar dele.

## Texto

- **A tela não se explica.** Fora a linha do cabeçalho, não há parágrafo dizendo como a tela funciona, nota de rodapé, legenda do que já está escrito nem caixa "entenda". Se precisa de explicação, mude o rótulo, a ordem ou o controle. Sobra uma linha só onde a pessoa pode perder dado ou dinheiro, junto da ação que causa a perda.
- **Campo não recita a própria regra** ("até 80 caracteres"): o controle a carrega e o erro a diz (`FRM-12`).
- **Opção em cartão:** ícone, título e descrição de **uma linha curta**.
- **Todo texto vem do dicionário da locale ativa** (`TXT-1`).
- Rótulos são substantivos curtos; botões começam pelo verbo ("Emitir certificado", "Marcar como pago"). **O dicionário guarda tudo em sentence case**; maiúsculas, quando aparecem, são estilo do componente (`TXT-4`).
- Mensagens de vazio dizem **quando** o conteúdo vai aparecer ("Quando alguém comprar — na loja, na comanda ou no balcão — o pedido aparece aqui."). Vazio e erro vêm em par: o que aconteceu + a ação de agora (`TXT-3`).
- **Erro de validação diz o que fazer** ("Informe a marca", "A senha deve ter ao menos 6 caracteres").
- **Erro da API é a frase do dicionário para o código do erro**, nunca uma frase escrita na tela nem reescrita a partir da mensagem (`ERR-9`, `TXT-6`).
- **Placeholder de busca e de filtro declara a intenção** ("Buscar por nome ou e-mail", "Filtrar por status"), nunca uma opção ("Todos") (`TXT-2`, `TBL-4`).
- Texto truncado com reticências só onde o texto inteiro está a um clique; **nunca em valor, data ou status** (`ACC-9`).

## Acessibilidade (checável no print ou no app)

- **Contraste e foco são garantidos pelo primitivo** (`AXS-3`, `AXS-9`); **a crítica mede**: texto ≥ 4,5:1 contra o fundo (texto de apoio e placeholder inclusos); borda de campo, anel de foco e ícone com significado ≥ 3:1; nos temas claro e escuro. Cinza escuro sobre quase preto costuma reprovar: meça, não estime. Uma tela que desenha o próprio controle perde essa garantia.
- **Foco visível** em todo elemento interativo. A ordem de Tab segue a leitura (`ACC-4`).
- **Alvo de toque:** o primitivo garante a área (`AXS-7`) e a tela não a encolhe (`RSP-4`). A crítica mede: ≥ 44 pt (iOS) / 48 dp (Android); no web, o mínimo do token, nunca abaixo de 24 px, e 44 px numa superfície pública.
- **Botão só de ícone tem nome acessível** (`ACC-1`). Isso inclui os botões circulares do iOS, o "…" ("Opções de <item>") e o fechar.
- **Status nunca só por cor:** o `Badge` tem texto ("Vencido"), não só o ponto vermelho.
- **O texto acompanha o tamanho escolhido por quem lê** (`ACC-9`): no maior tamanho (200 % no web), nenhum valor, data ou status é cortado ou sobreposto.
- **Movimento:** respeite reduzir movimento; nenhum dado só em animação (`ACC-6`).
- **Sobreposição prende o foco e o devolve ao gatilho ao fechar** (`ACC-5`); onde o foco começa é decisão do primitivo (`Confirm`, `Sheet`, `Modal`), não da tela.

## Feedback de ação

- **Botão em envio:** o próprio botão mostra spinner e fica inerte; o rótulo não muda de tamanho (`UST-6`, `FRM-7`).
- **Sucesso que cria ou altera algo visível:** navegue até o item (ou atualize no lugar) + toast curto ("Item cadastrado") (`FRM-10`). Sucesso invisível pede toast. **Exceção (D20):** o diálogo de prova por código termina no próprio estado de sucesso, que já diz o resultado — sem toast repetindo.
- **Destrutiva sempre confirma antes** (`UST-7`). "Desfazer" no toast **não** substitui a confirmação. Quando a ação alcança outros registros, a confirmação mostra o impacto lido do backend (`ARC-CON-11`, ver `08-overlays.md`).
- **Erro de validação:** no campo (ver `06-form.md`).
- **Erro do servidor que vale para o formulário inteiro:** acima do formulário (`FRM-9`), com a frase do dicionário para o código (`FRM-11`), mantendo tudo o que foi digitado. Erro de um campo volta para o campo.
- **Falha dentro de um `Confirm`, `Modal` ou `Sheet` aberto** aparece ali dentro, que continua aberto com o que foi digitado (`ERR-10`). Toast só quando nenhuma superfície continua aberta.
- **Falha inesperada** (5xx, rede): toast + limite de erro + relatório, como manda `ERR-7`.
- **"Tentar de novo" só para falha transitória** (rede, 5xx, tempo esgotado, limite de taxa — `ARC-RES-2`). Uma recusa de regra não melhora reenviando. **Limite de taxa** (429, código `rate_limit.exceeded`) vira o estado "Muitas tentativas", com a frase do dicionário, e nada é reenviado sozinho.
- **Reenvio manual de uma escrita usa a mesma chave de idempotência** (`ARC-IDM-6`), para que uma escrita que já chegou não seja aplicada duas vezes.

## Densidade

- Web operacional (tabelas, filas): densa, linhas de duas linhas de texto, 9–12 linhas visíveis numa tela de 900 px.
- **Cartões lado a lado têm a mesma altura**, e título, ícone e ação caem na mesma linha em todos.
- **Uma informação por vez:** a mesma coisa vista de dois jeitos (dia/semana, quadro/lista) é um alternador, nunca as duas empilhadas.
- Leitura e decisão (detalhe, perfil, formulário): coluna central de ~640–720 px, com muito respiro lateral.
- Admin: igual à web operacional; os filtros e os números vêm antes da lista.

## Recuse

- Duas ações preenchidas no mesmo contexto sem uma ser claramente a principal.
- `Badge` colorido em todas as linhas (inclusive no repouso).
- Subtítulo que repete o título; título genérico ("Gerenciamento", "Dados").
- Dado técnico vazando para a interface.
- Ícone sem rótulo na navegação principal.
- Cartão dentro de cartão dentro de cartão. Agrupe por espaçamento e título de seção antes de pôr outra borda.
- Ação escondida porque a pessoa não pode usá-la, ou apagada sem dizer por quê.
- Botão flutuante (FAB) no web.
- Peça redesenhada à mão quando o react-ui já tem o componente.
- Tela de gestão que muda de layout por largura de janela.
- O mesmo alerta na faixa do topo e no corpo da página.
- Texto explicando a tela, o campo ou o botão.
- "Atualizado às …" permanente: a hora da leitura só aparece quando o que está na tela parou de atualizar (offline, `UST-12`).

## Leis citadas e a skill dona

Esta skill não define lei: ela cita as das outras. O texto de cada uma, e o gate que a confere, estão na skill dona.

**turystack-backend-pattern:** `turystack-backend-pattern` › `CTL-9` · `turystack-backend-pattern` › `CTL-13` · `turystack-backend-pattern` › `SCH-12` · `turystack-backend-pattern` › `ENT-9` · `turystack-backend-pattern` › `SRC-3` · `turystack-backend-pattern` › `SRC-5`

**turystack-frontend-pattern:** `turystack-frontend-pattern` › `ACC-1` · `turystack-frontend-pattern` › `ACC-3` · `turystack-frontend-pattern` › `ACC-4` · `turystack-frontend-pattern` › `ACC-5` · `turystack-frontend-pattern` › `ACC-6` · `turystack-frontend-pattern` › `ACC-8` · `turystack-frontend-pattern` › `ACC-9` · `turystack-frontend-pattern` › `API-7` · `turystack-frontend-pattern` › `API-12` · `turystack-frontend-pattern` › `COM-6` · `turystack-frontend-pattern` › `COM-8` · `turystack-frontend-pattern` › `COM-10` · `turystack-frontend-pattern` › `COM-13` · `turystack-frontend-pattern` › `ERR-7` · `turystack-frontend-pattern` › `ERR-9` · `turystack-frontend-pattern` › `ERR-10` · `turystack-frontend-pattern` › `FRM-7` · `turystack-frontend-pattern` › `FRM-9` · `turystack-frontend-pattern` › `FRM-10` · `turystack-frontend-pattern` › `FRM-11` · `turystack-frontend-pattern` › `FRM-12` · `turystack-frontend-pattern` › `FRM-13` · `turystack-frontend-pattern` › `FRM-14` · `turystack-frontend-pattern` › `FRM-15` · `turystack-frontend-pattern` › `LST-1` · `turystack-frontend-pattern` › `LST-4` · `turystack-frontend-pattern` › `LST-6` · `turystack-frontend-pattern` › `PRF-2` · `turystack-frontend-pattern` › `PRF-5` · `turystack-frontend-pattern` › `PRM-3` · `turystack-frontend-pattern` › `PRM-4` · `turystack-frontend-pattern` › `PRM-5` · `turystack-frontend-pattern` › `PRM-6` · `turystack-frontend-pattern` › `RSP-1` · `turystack-frontend-pattern` › `RSP-2` · `turystack-frontend-pattern` › `RSP-3` · `turystack-frontend-pattern` › `RSP-4` · `turystack-frontend-pattern` › `RSP-5` · `turystack-frontend-pattern` › `RTE-7` · `turystack-frontend-pattern` › `RTE-8` · `turystack-frontend-pattern` › `RTE-9` · `turystack-frontend-pattern` › `RTE-11` · `turystack-frontend-pattern` › `TBL-1` · `turystack-frontend-pattern` › `TBL-2` · `turystack-frontend-pattern` › `TBL-4` · `turystack-frontend-pattern` › `TBL-5` · `turystack-frontend-pattern` › `TBL-6` · `turystack-frontend-pattern` › `TBL-7` · `turystack-frontend-pattern` › `TBL-8` · `turystack-frontend-pattern` › `TBL-9` · `turystack-frontend-pattern` › `TBL-10` · `turystack-frontend-pattern` › `TBL-11` · `turystack-frontend-pattern` › `TBL-12` · `turystack-frontend-pattern` › `TBL-13` · `turystack-frontend-pattern` › `TXT-1` · `turystack-frontend-pattern` › `TXT-2` · `turystack-frontend-pattern` › `TXT-3` · `turystack-frontend-pattern` › `TXT-4` · `turystack-frontend-pattern` › `TXT-6` · `turystack-frontend-pattern` › `TXT-8` · `turystack-frontend-pattern` › `TXT-9` · `turystack-frontend-pattern` › `UPL-3` · `turystack-frontend-pattern` › `UPL-4` · `turystack-frontend-pattern` › `UPL-7` · `turystack-frontend-pattern` › `UPL-9` · `turystack-frontend-pattern` › `UST-2` · `turystack-frontend-pattern` › `UST-3` · `turystack-frontend-pattern` › `UST-4` · `turystack-frontend-pattern` › `UST-5` · `turystack-frontend-pattern` › `UST-6` · `turystack-frontend-pattern` › `UST-7` · `turystack-frontend-pattern` › `UST-8` · `turystack-frontend-pattern` › `UST-9` · `turystack-frontend-pattern` › `UST-10` · `turystack-frontend-pattern` › `UST-12` · `turystack-frontend-pattern` › `UST-13`

**turystack-frontend-primitives-pattern:** `turystack-frontend-primitives-pattern` › `AXS-3` · `turystack-frontend-primitives-pattern` › `AXS-5` · `turystack-frontend-primitives-pattern` › `AXS-7` · `turystack-frontend-primitives-pattern` › `AXS-9` · `turystack-frontend-primitives-pattern` › `CPS-9` · `turystack-frontend-primitives-pattern` › `USO-3` · `turystack-frontend-primitives-pattern` › `USO-5`

**turystack-modeling-pattern:** `turystack-modeling-pattern` › `IAM-26` · `turystack-modeling-pattern` › `IAM-27` · `turystack-modeling-pattern` › `IAM-28` · `turystack-modeling-pattern` › `IAM-29` · `turystack-modeling-pattern` › `TAB-10`
