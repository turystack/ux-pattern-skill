# Mobile nativo (iOS e Android)

> **Contexto necessário**: a tela existe no web? qual a ação mais frequente nela no celular?

O mobile não é o web encolhido. **A mesma informação, mas a tela inteira para uma tarefa, e o polegar decide onde fica a ação.** O app é **nativo puro**: SwiftUI no iOS, Compose no Android, cada plataforma com os próprios componentes (os `Tury*` do native-ui). O produto é o mesmo; a convenção é a do sistema.

Cada estado tem **um print iOS** (`examples/mobile/ios/`) **e um Android** (`examples/mobile/android/`) com o mesmo nome, no **mesmo fluxo e estado**. Os dados são os mesmos nos dois lados, salvo no anti-exemplo `detail-file`. Diferença de componente (botão circular × seta, popover × diálogo) é regra.

## O que o app nativo não tem

- **Autenticação da web.** O app tem as próprias telas de entrada, cadastro, código e recuperação, e fala direto com a API. Não abre navegador nem `apps/auth`. O primeiro uso é o onboarding em carrossel; "Entrar" no último slide abre a entrada do app. Um deep link que chegou sem sessão abre depois da entrada (`RTE-7`). Ver `01-auth.md`.
- **Checkout.** Comprar abre o checkout web, que é superfície pública (`15-checkout.md`).
- **Biometria, bloqueio do app ou conta salva.** A sessão nasce na entrada do app e sai pelo "Sair" do Perfil. Não há tela de destravar nem de "Continuar como".

## Navegação

- **Barra de abas inferior** com 4 destinos + **"+" central** para criar (Início · Feed · + · Explorar · Perfil). O perfil usa o avatar como ícone. Este "+" é exclusivo do nativo; o web não tem botão flutuante.
- iOS: barra flutuante com vidro, item ativo em pílula. Android: barra plana, ativo com ícone sólido + rótulo forte.
- **Topo:** voltar **do sistema**, nunca um botão desenhado (`RTE-8`). iOS agrupa ações numa pílula (🔍 +); Android usa ícones soltos e ⋮. Todos com nome acessível (`ACC-1`).
- Telas de topo (Início, Perfil) trocam o título pelo logo ou pelo @ com seletor de conta.
- **Push e link abrem o próprio recurso** (link universal no iOS, App Link no Android): o payload leva ids e tipo; a tela busca pelo id depois de conferir a sessão (`RTE-11`). O recurso abre sobre a sua lista (`LST-6`).
- **Filtro, ordenação, página e o registro aberto vivem no estado de navegação** da tela e voltam depois de restaurar o app ou por deep link (`LST-6`, `RTE-9`).

## Padrões que mudam do web

| Web | Mobile |
|---|---|
| Tabela | lista de linhas: avatar, nome, @, chip de status, chevron |
| Abas com contagem | chips horizontais roláveis com contagem (da leitura de contagens, `TBL-9`) |
| Popover de filtros | sheet com grupos de chips e "Ver N resultados" |
| `ActionMenu` "…" | menu de contexto (iOS) / suspenso ⋮ (Android), a destrutiva por último; item inerte mostra o motivo na segunda linha (`TBL-5`) |
| Formulário longo | wizard de uma pergunta por tela com "2/6" |
| Edição de perfil | lista de linhas → editor de um campo |
| Painel lateral | tela de detalhe ou sheet com detente média (`TBL-7`), com até duas ações no rodapé (`TBL-13`) |
| Botão principal no cabeçalho | CTA de largura total fixo no rodapé, acima do indicador de home |
| `Confirm` | confirmação do native-ui: iOS ancorada no gatilho, Android diálogo central com botões em texto (`COM-8`) |

## Regras

- **CTA principal no rodapé**, largura total, acima do indicador de home e, com o teclado aberto, acima do teclado (`RTE-8`, `FRM-14`). Em tema escuro, o primário pode ser branco (contraste) e o de criação, a cor de acento.
- **Texto dos botões em sentence case no dicionário** ("Entrar", "Continuar ›"). A caixa alta de um estilo de rótulo do Material é do componente, nunca das palavras (`TXT-4`).
- **Alvo de toque ≥ 44 pt (iOS) / 48 dp (Android)**, inclusive o "…" e os chips (`RSP-4`); o native-ui garante a área (`AXS-7`). A única exceção é o controle do sistema mais baixo que isso — o controle segmentado de 32 pt — que mantém a altura do sistema (`AXS-7`).
- **Teclado e preenchimento automático certos** para o campo: numérico e código de uso único para código, e-mail para e-mail, senha nova no cadastro, busca com botão "buscar" (`FRM-14`).
- **Cartões em faixa horizontal** (documentos, pessoas presentes) cortam o último para indicar rolagem.
- **Confirmação destrutiva sempre**, antes da ação (`UST-7`): iOS ancorada no item; Android em diálogo central com botões em texto (`COM-8`). Falha fica dentro dela (`ERR-10`).
- **Bloqueado por permissão, plano ou limite aparece apagado e continua tocável** (o que a situação do registro descarta some, `ARC-ERR-9`)**:** o toque nunca executa, ele abre o motivo (popover compacto no iOS, tooltip simples persistente no Android) — num menu, o item fica apagado e o motivo é a segunda linha dele; VoiceOver e TalkBack leem o motivo com o nome e anunciam indisponível (`UST-8`, `ACC-8`, `AXS-5`).
- **Formulário alterado num sheet:** o gesto de fechar e o voltar ficam bloqueados e fazem a pergunta de descartar (`FRM-13`).
- **Atualização manual = puxar para atualizar**, com o conteúdo na tela (`UST-2`).
- **Offline** (`UST-12`): faixa "Sem conexão" sob a barra de status; o conteúdo carregado fica, com a hora da última atualização; números que dependem de rede viram "—"; escritas inertes com o motivo "Sem conexão"; **nada fica na fila nem é reenviado sozinho**; ao reconectar, **nada relê sozinho**: puxar para atualizar busca de novo (`PRF-5`).
- **Permissão do sistema** (`UST-13`): pedida no contexto, com uma linha de porquê, nunca na abertura do app. Negada, a tela diz qual permissão está desligada e oferece "Abrir Ajustes"; num upload, as outras formas de escolher arquivo continuam disponíveis (`UPL-9`).
- **Paridade de informação:** os dois lados mostram os mesmos campos e estados; a diferença é de componente, não de conteúdo.
- **Tipo dinâmico** (`ACC-9`): o layout aguenta os maiores tamanhos de acessibilidade sem cortar valor, data ou status — linhas crescem, quebram e empilham.

## Recuse

- Formulário de login, biometria, bloqueio do app, conta salva ou checkout dentro do app.
- Botão de voltar desenhado em vez do voltar do sistema.
- Ação principal no canto superior direito como texto pequeno, quando ela é a ação do fluxo.
- Tabela com rolagem horizontal no celular.
- Componente de uma plataforma imitado na outra (alerta de iOS no Android).
- Dado técnico cru num lado e formatado no outro (ver `detail-file.webp`).
- Escrita guardada offline e enviada sozinha depois.
- Permissão pedida na abertura do app.

## Comparação iOS × Android

Barra de abas inferior com "+" central: vidro flutuante no iOS, barra plana no Android.

![iOS · dashboard-home-personal](examples/mobile/ios/dashboard-home-personal.webp) ![Android · dashboard-home-personal](examples/mobile/android/dashboard-home-personal.webp)

Confirmação destrutiva: popover ancorado no iOS, diálogo central no Android.

![iOS · overlay-destructive-confirm](examples/mobile/ios/overlay-destructive-confirm.webp) ![Android · overlay-destructive-confirm](examples/mobile/android/overlay-destructive-confirm.webp)

Menu de ações: menu de contexto com vidro no iOS, menu suspenso no Android.

![iOS · overlay-context-menu](examples/mobile/ios/overlay-context-menu.webp) ![Android · overlay-context-menu](examples/mobile/android/overlay-context-menu.webp)

Filtros em sheet com a contagem no CTA.

![iOS · overlay-filter-sheet](examples/mobile/ios/overlay-filter-sheet.webp) ![Android · overlay-filter-sheet](examples/mobile/android/overlay-filter-sheet.webp)

Recortes em chips com contagem e aprovação inline.

![iOS · list-inline-approve](examples/mobile/ios/list-inline-approve.webp) ![Android · list-inline-approve](examples/mobile/android/list-inline-approve.webp)

CTA de participação fixo no rodapé.

![iOS · detail-event-sticky-cta](examples/mobile/ios/detail-event-sticky-cta.webp) ![Android · detail-event-sticky-cta](examples/mobile/android/detail-event-sticky-cta.webp)

Offline: faixa sob a barra de status, com a hora da última atualização (só Android).

![Android · state-offline-banner](examples/mobile/android/state-offline-banner.webp)

## Exemplos por tipo

- Auth: `auth-welcome` (último slide do onboarding, ver `01-auth.md`). Telas da entrada: `auth-login`, `auth-login-validation`, `auth-login-wrong-credentials`, `auth-signup-email`, `auth-otp-code`.
- Dashboard: `dashboard-home-personal`, `dashboard-home-business`, `dashboard-finance`, `dashboard-progress`, `dashboard-stats-chart`.
- Lista: `list-status-chips` (anti-exemplo do repouso, ver `03-list.md`), `list-inline-approve`, `list-compact-actions`, `list-rich-cards`, `list-ledger`, `list-orders-tabs-chips`, `list-tabs-live`, `list-event-card`, `list-notifications-modal`, `list-files-grouped`.
- Grade/feed: `grid-discover`, `feed`.
- Detalhe: `detail-item`, `detail-member`, `detail-event-sticky-cta`, `detail-profile-own`, `detail-profile-other`, `detail-profile-org`, `detail-file` (anti-exemplo).
- Wizard/form: `wizard-option-grid`, `wizard-option-list`, `wizard-text-step`, `wizard-review`, `wizard-finished-lands-on-list`, `wizard-onboarding-disabled-cta`, `form-single-field-editor`.
- Sobreposições: `overlay-context-menu`, `overlay-destructive-confirm`, `overlay-filter-sheet`, `overlay-add-menu`, `overlay-form-sheet`, `overlay-account-sheet`, `overlay-action-sheet`.
- Configurações: `settings-menu`, `settings-grouped-rows`, `settings-toggles`, `settings-radio-cards`, `settings-security`.
- Conversa: `chat-list`, `chat-thread`.
- Estados: `state-empty-icon`, `state-empty-tab`, `state-empty-with-cta`, `state-no-results`, `state-permission-denied`, `state-offline-banner`, `state-unavailable-weak` (anti-exemplo).

Todos em `examples/mobile/ios/<nome>.webp` e `examples/mobile/android/<nome>.webp`.

## Antes de terminar

- [ ] Não há formulário de login, biometria, bloqueio do app, conta salva nem checkout no app.
- [ ] A ação principal do fluxo está no rodapé, ao alcance do polegar e acima do teclado.
- [ ] Cada plataforma usa o próprio componente de navegação, menu e confirmação, e o voltar é o do sistema.
- [ ] Todo alvo de toque tem pelo menos 44 pt / 48 dp, salvo o controle do sistema mais baixo (segmentado de 32 pt, `AXS-7`).
- [ ] Controle indisponível continua tocável e o toque mostra o motivo.
- [ ] Offline mantém o conteúdo datado, deixa as escritas inertes e não reenvia nada.
- [ ] Os dois lados mostram os mesmos campos e estados.
