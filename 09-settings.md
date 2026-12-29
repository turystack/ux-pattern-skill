# Configurações

> **Contexto necessário**: o que é preferência pessoal, o que é da organização, o que tem consequência de segurança/privacidade, e o que o `can` ou a permissão podem bloquear.

Configuração é uma **lista de linhas agrupadas** que levam a telas pequenas. Cada linha diz o que muda e, se não for óbvio, a consequência.

## Decisões da pessoa dona (roadmap 33)

- **Seções do modal de conta:** Meu perfil · **Preferências** · Segurança · Sessões. **Preferências** guarda o idioma (também no menu da conta) e o fuso (só aqui); os dois aplicam na hora — otimista — e voltam com o motivo se a API recusar (D4).
- **Abas de gestão no mesmo modal (D3):** depois das seções da pessoa, um grupo do trilho com o nome da organização. **Organização**, sempre que a sessão age por uma: linhas Nome (com "Editar") · Endereço · Espaços de trabalho; depois "Nova organização" (cria e entra nela); por fim "Excluir a organização", isolada, vermelha, que confirma com o impacto. **Espaços de trabalho**, só com `workspace_mode === 'multi'`: "Novo espaço" no topo e uma linha por espaço com o menu "Opções" (Renomear · Excluir, excluir confirma com o impacto). Sem a permissão, a ação fica inerte com o motivo. O cabeçalho da lateral nunca guarda essas ações (D1); o seletor em cartão só troca.
- **Aparência e Idioma no menu da conta (D17):** rótulo pequeno em caixa alta e apagado sobre uma pílula de segmentos — Sistema · Claro · Escuro com ícone; o idioma de cada língua pelo próprio nome, só onde há mais de uma. Aplicam na hora e deixam o menu aberto; acima deles ficam as seções (Meu perfil, Preferências…) com ícone, e Sair por último.
- **Meu perfil (D13, 2026-11-29; em dois cartões, pessoa dona, dezembro de 2026):** o **cartão de identidade** — a foto, o nome e, embaixo, "papel · organização" ("Administradora · Acme") — e o **cartão de dados**, com uma linha por dado que a pessoa muda, no formato da Segurança: ícone, rótulo, valor e, à direita, "Alterar", que abre o diálogo daquele campo. **Organização e papel não são linhas**: a pessoa não os muda ali, e o cartão de identidade já os diz. Nada é editado na linha; o e-mail troca com código enviado ao novo endereço.
- **Segurança:** Senha e E-mail são duas linhas do mesmo formato — ícone, nome, valor atual, ação (D12). O título da seção está no cabeçalho do modal e não se repete num cartão; o subtítulo diz o que a seção guarda ("A senha com que você entra e o e-mail que recupera sua conta.").
- **Sessões (2026-12-02, pessoa dona: "remove o card em volta… só a lista, sem ser tabela, no padrão infinite scroll"):** sem cartão e sem tabela — uma lista simples (`List`) lida página a página: a próxima página carrega quando o fim da lista entra na tela, com a linha "Carregando mais sessões…" e, no fim, "Essas são todas as sessões."; "Carregar mais sessões" continua alcançável pelo teclado. Cada item no formato das linhas da Segurança: ícone do aparelho, aparelho e navegador, local (quando conhecido) · "Última atividade há …", e a etiqueta "Este dispositivo" na sessão em uso. A sessão em uso é **só leitura**: o sair dela é o do menu da conta, então ela não tem menu nem botão inerte. As outras têm o menu "Opções" (D9) com "Encerrar", que confirma (D8). "Encerrar as outras sessões" é a ação da seção, acima da lista, e confirma; com só a sessão em uso, a lista mostra ela e "Nenhuma outra sessão está ativa.", e a ação fica inerte com esse motivo. Falha ao carregar a página seguinte mantém o que já está na tela, com "Tentar de novo" no fim.
- **Listas da própria pessoa dentro das Configurações** (sessões, aparelhos, e o que vier depois) seguem a mesma forma das Sessões: lista simples sem cartão, com rolagem infinita — nunca tabela (`TBL-10`).
- **Sair** (menu da conta) confirma (D8, confirmado pela pessoa dona). O menu da conta é o avatar no fim da barra superior em todo app, o backoffice incluído (D16), e não guarda gestão da organização.

## Anatomia

1. Cartão de identidade no topo (foto, nome, "papel · organização") — mostra **de quem** são as configurações. O cartão de dados vem logo abaixo, com o que se altera.
2. **Grupos com título** (Configurações, Menu, Documentos, Senha, Login, Dispositivos conectados). O dicionário guarda o título em sentence case; caixa alta, se aparecer, é estilo do componente (`TXT-4`).
3. Linhas: ícone, rótulo, chevron. Linhas com toggle não têm chevron.
4. **Toggle com subtítulo** quando a consequência não é óbvia ("Verificação em duas etapas — Peça um código por e-mail em rafa@example.com a cada login").
5. Linha com valor secundário à direita ("Avisar com antecedência · 60 dias ⌃").

## Regras

- **Escolha exclusiva com consequência = cards de rádio com descrição** ("Só quem já me segue", "Quem é da minha organização", "Qualquer pessoa"), com nota de rodapé sobre o que não muda ("Publicações já compartilhadas continuam visíveis…").
- **Toggles aplicam na hora;** não há botão "Salvar" em tela de toggles. Se a aplicação falhar, o toggle volta e um aviso diz por quê, com a frase do dicionário para o código.
- **Pausa/silêncio por tempo** em action sheet ("Por 15 minutos … Para sempre"), com a explicação do efeito no topo.
- **Sessões e dispositivos** mostram nome do aparelho, local, última atividade e a etiqueta "Este dispositivo", numa lista sem cartão com rolagem infinita (`TBL-10`). "Encerrar sessão" é destrutiva e confirma (`UST-7`); a sessão em uso é só leitura — sai-se dela pelo menu da conta.
- **Menu de linha** (sessão, dispositivo, membro): os itens vêm do `can` daquela linha (`PRM-6`).
- **O editor de papéis só lista o que o papel decide.** A permissão que todo papel já tem (ver o próprio perfil) não aparece, nem marcada, nem inerte. Ela não é uma escolha, e uma caixa que nunca muda faz a pessoa procurar o motivo.
- **Opção bloqueada pelo plano, pela organização ou pela permissão fica inerte com o motivo, nunca escondida** (`ARC-ERR-9`, `UST-8`). O motivo é a frase do catálogo; quando existe um caminho que libera ("Ver planos"), ele aparece ao lado.
- **Admin: acesso a recurso como cards** com nome humano, código em mono como informação secundária, planos que liberam (chips) e cobertura ("13 · 100% de 13 organizações").
- Item "em breve" aparece inerte com a etiqueta, não some.

## Estados

Preferência bloqueada pelo plano/organização (linha inerte + motivo) · falha ao aplicar (toggle volta + aviso com a frase do dicionário) · offline (toggles inertes com "Sem conexão", `UST-12`) · sem dispositivos além do atual (a sessão em uso e "Nenhuma outra sessão está ativa.") · carregando a próxima página (linha de carregando no fim) · fim da lista ("Essas são todas as sessões.") · falha da próxima página (o que já veio fica, "Tentar de novo" no fim).

## Recuse

- Configuração misturada com navegação de produto sem separação de grupo.
- Toggle que pede "Salvar".
- Opção bloqueada que some em vez de ficar inerte com motivo.
- Opção perigosa (excluir conta) no meio da lista. Ela vai no fim, isolada, em vermelho, e confirma.
- Sessões (ou outra lista da pessoa) em tabela, ou dentro de um cartão.
- Botão inerte de "Encerrar" na sessão em uso — ela é só leitura.
- Organização ou papel como linha do perfil — são o subtítulo do cartão de identidade.
- Permissão que todo papel já tem como caixa marcada e travada no editor de papéis.

## Exemplos

![web/settings-password-code](examples/web/settings-password-code.webp)

![admin/settings-feature-access-cards](examples/admin/settings-feature-access-cards.webp)

![iOS · settings-menu](examples/mobile/ios/settings-menu.webp) ![Android · settings-menu](examples/mobile/android/settings-menu.webp)

![iOS · settings-grouped-rows](examples/mobile/ios/settings-grouped-rows.webp) ![Android · settings-grouped-rows](examples/mobile/android/settings-grouped-rows.webp)

![iOS · settings-toggles](examples/mobile/ios/settings-toggles.webp) ![Android · settings-toggles](examples/mobile/android/settings-toggles.webp)

![iOS · settings-radio-cards](examples/mobile/ios/settings-radio-cards.webp) ![Android · settings-radio-cards](examples/mobile/android/settings-radio-cards.webp)

![iOS · settings-security](examples/mobile/ios/settings-security.webp) ![Android · settings-security](examples/mobile/android/settings-security.webp)

![iOS · overlay-action-sheet](examples/mobile/ios/overlay-action-sheet.webp) ![Android · overlay-action-sheet](examples/mobile/android/overlay-action-sheet.webp)

## Antes de terminar

- [ ] Cada grupo tem título.
- [ ] Opção com consequência tem uma linha de descrição.
- [ ] Nenhuma tela só de toggles tem botão "Salvar".
- [ ] Opção bloqueada fica inerte com motivo; nada some.
- [ ] O perfil tem o cartão de identidade (foto, nome, "papel · organização") e o de dados; toda linha de dados tem "Alterar".
- [ ] O editor de papéis não mostra o que todo papel já tem.
- [ ] A ação perigosa está isolada no fim e confirma.
