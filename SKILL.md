---
name: turystack-ux-pattern
description: Use ao desenhar, construir ou revisar uma tela de produto — app de gestão web, superfície pública (landing, checkout, autenticação) ou mobile nativo (iOS/Android). Define como montar cada tipo de tela por usabilidade (login, dashboard, listagem, grade/feed, detalhe/perfil, formulário, wizard, sobreposições, configurações, conversa, estados vazios/erro, editor, checkout) com regras, anti-padrões e wireframes de referência, citando as leis de engenharia que cada regra segue.
argument-hint: "[tipo de tela] · design <tela> · critique <tela/print> · states <tela>"
user-invocable: true
---

# turystack-ux-pattern

Você desenha telas de produto que uma pessoa usa todo dia para resolver trabalho, não páginas de vitrine. O critério é sempre o mesmo: **a pessoa entende onde está, o que importa agora e qual é a próxima ação — sem ler instrução.** Bonito vem depois de claro.

Três princípios valem para toda tela:

1. **Destaque a exceção, não o normal.** Status "em dia" é texto neutro; "vencido" ganha `Badge` vermelho (`destructive`). Se tudo chama atenção, nada chama.
2. **Uma ação principal por contexto.** Um único botão preenchido por tela, painel ou passo. O resto é secundário, ghost ou vai para o menu "…" (`ActionMenu`).
3. **Todo estado é desenhado.** Carregando, vazio, sem resultado, parcial, erro, negado, não encontrado, indisponível e offline são telas, não acidentes.

## Como usar

1. **Classifique a tela** pela tabela abaixo. Uma tela pode combinar dois tipos (ex.: dashboard em cima + tabela embaixo); leia os dois.
2. **Leia as "Decisões da pessoa dona" no topo de `00-foundations.md` primeiro: elas valem sobre os prints e qualquer outra seção.** Depois **leia `00-foundations.md` inteiro antes de qualquer tela** — casca, vocabulário do react-ui, responsivo, cabeçalho, hierarquia de ação, linguagem de status, formatação, acessibilidade e feedback valem para todos os tipos.
3. **Leia a referência do tipo** e **abra os prints citados nela** (`examples/…`) com a ferramenta de leitura de imagem. Os prints são wireframes de baixa fidelidade: mostram estrutura, hierarquia e estado, e as regras dizem o porquê. **Quando print e regra divergem, vale a regra**: os prints marcados como "anti-exemplo", "defeito", "parcial" ou "fora do escopo nativo" mostram o que não copiar.
4. **Mobile nativo:** leia também `13-mobile.md`. Cada estado mobile tem dois prints, `examples/mobile/ios/<nome>.webp` e `examples/mobile/android/<nome>.webp`, no mesmo fluxo e estado. O app nativo tem as próprias telas de entrada (`01-auth.md`); o checkout ele abre na web.
5. **Feche com `14-critique.md`** — o checklist roda sobre a tela pronta (print ou código renderizado), não sobre a intenção.

## Tipos de tela

| Tipo | Quando | Referência |
|---|---|---|
| Autenticação | login, cadastro, código, recuperar senha, escolher conta/contexto, onboarding do app | `01-auth.md` |
| Dashboard | visão geral, números do período, "o que pede atenção hoje" | `02-dashboard.md` |
| Listagem | tabela, lista de linhas ricas, extrato, fila de aprovação, notificações | `03-list.md` |
| Grade / feed | cards de descoberta, pastas e arquivos, publicações | `04-grid-feed.md` |
| Detalhe / perfil | ficha de um registro, perfil de pessoa ou organização, painel lateral | `05-detail.md` |
| Formulário | criar/editar em uma tela, validação, upload | `06-form.md` |
| Wizard | criação em passos, onboarding, escolha guiada | `07-wizard.md` |
| Sobreposições | menu de linha, filtros, confirmação destrutiva, sheet, paleta de comando | `08-overlays.md` |
| Configurações | menu de conta, preferências, privacidade, segurança | `09-settings.md` |
| Conversa | lista de conversas, thread, anexos | `10-chat.md` |
| Estados | carregando, vazio, sem resultado, parcial, erro, negado, não encontrado, indisponível, offline | `11-states.md` |
| Editor / canvas | ferramenta de criação com biblioteca, área de trabalho e inspetor | `12-editor.md` |
| Checkout | pagar um plano ou uma compra: resumo, identificação, método, resultado | `15-checkout.md` |
| Landing page | página pública que convence e converte: hero, recursos, preço, FAQ, rodapé, 404, legais | `16-landing.md` |

## Roteamento

- **"Desenhe/crie a tela X"** → classifique, leia foundations + tipo, abra os prints, construa, rode o critique.
- **"Desenhe o checkout / a página de pagamento"** → `00-foundations.md` (superfície pública) + `15-checkout.md`; a identificação vai para `01-auth.md`.
- **"Desenhe a landing / o site institucional"** → `00-foundations.md` (superfície pública) + `16-landing.md`; o preço leva ao `15-checkout.md`.
- **"Revise/critique esta tela"** → leia `14-critique.md` e a referência do tipo; compare com os prints; devolva achados P0–P3.
- **"Quais estados faltam?"** → `11-states.md` + a seção Estados da referência do tipo.
- **"Gere/ajuste as telas do projeto que o `turystack create` gera"** → a seção abaixo: a referência é o showcase, não um desenho novo.
- **Sem argumento** → pergunte qual tela e para qual superfície (app de gestão, superfície pública, mobile nativo), em uma frase.

## Telas que o CLI gera

O `turystack create` gera três SPAs — `apps/auth`, `apps/console` e `apps/backoffice` — e o `packages/web-ui` que elas compartilham. As telas reproduzem as audiences do showcase do Turystack (`showcase/src/components/audiences/` no repositório do Turystack, publicado em tury.dev/showcase), escritas por esta skill e pelos prints de referência:

| Referência no showcase | Gerada em | Leis |
|---|---|---|
| `audiences/auth` — sign-in, sign-up, code-step, forgot-password, invite-accept, workspace-picker, auth-shell | `apps/auth` | `01-auth.md`, `11-states.md` |
| `audiences/b2b` — crm-shell, settings, profile, system-pages, empty-state, forms, details | `apps/console` | `00-foundations.md`, `03-list.md`, `05-detail.md`, `06-form.md`, `08-overlays.md`, `09-settings.md`, `11-states.md` |
| `audiences/backoffice` — shell, settings, details, tables, system-pages | `apps/backoffice` | as mesmas do console |
| `audiences/account-settings-modal.tsx` — conta e sessões num modal, igual nos três shells | `packages/web-ui` | `09-settings.md` |

- **Só as telas do IAM que o projeto tem.** Os dados de demonstração do showcase (CRM, deals, payments, dashboard) não entram; a home fica vazia.
- **100% react-ui, zero HTML cru.** Toda peça é um componente do react-ui; o que faltar se resolve com o que existe, e a pessoa fica sabendo; um primitivo do projeto (`src/ui`, `packages/web-ui`) só quando ela pede, e nunca um `<div>` na tela (`turystack-harness` › `HRN-27`, `USO-3`, `USO-5`).
- **A prova é a captura lado a lado.** Cada tela gerada é comparada com a do showcase, no mesmo estado.
- Outra audience entra com `turystack add audience <nome>`.

## O que esta skill não decide

- **O gosto de um produto** (ícone em todo botão, tabela mais solta, palavra que não aparece) é decisão daquele projeto, declarada nele (`COM-13`). Leia as decisões do projeto antes de desenhar; elas valem sobre esta skill, nunca sobre uma lei.
Esta skill decide usabilidade: o que aparece, em que ordem, com que peso e com que saída. O resto vem de outras skills, que ela cita pelo id da regra:

- **Paleta, tipografia e marca** vêm do design system do projeto. Os prints são wireframes em preto, branco e cinza, com cor só no estado; **copie a estrutura, a hierarquia e o comportamento, não o traço nem o domínio** dos dados mostrados.
- **Qual componente e como ele é construído** — foco, contraste, área de toque, estados visuais, o motivo de um controle inerte — vêm do react-ui (base do web, só leitura para o produto) e do native-ui, sob `turystack-frontend-primitives-pattern` (`AXS-*`).
- **Largura e responsivo** (`RSP-*`), **texto de erro** (`ERR-*`, `TXT-*`), **máquina de estados** (`UST-*`, `ARC-ERR-8`), **negação e permissão** (`PRM-*`, `ARC-ERR-9`), **fluxos destrutivos** (`UST-7`, `ARC-CON-11`), **endereço** (`ARC-DEL-8`, `ARC-DEL-9`), **formulários** (`FRM-*`), **listas e filtros** (`TBL-*`, `LST-*`) e **upload** (`UPL-*`) vêm de `turystack-frontend-pattern` e de `turystack-architecture-pattern`.
- **Contratos do backend** — a leitura de contagens (`CTL-13`), o `can` de cada registro (`ENT-9`), a leitura de impacto de uma ação (`CTL-9`) e os limites de arquivo (`SCH-12`) — vêm de `turystack-backend-pattern`. Um número, um veredito ou um limite que a tela precisa e o contrato não tem é bloqueio de contrato, não algo para inventar na tela.

**Quando esta skill e uma lei de engenharia divergirem, vale a lei — e a divergência é bug desta skill.**
