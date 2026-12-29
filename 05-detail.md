# Detalhe e perfil

> **Contexto necessário**: o que a pessoa faz com este registro (consultar? editar? decidir? compartilhar?), de onde ela chegou, e quais verbos o `can` do registro publica.

O detalhe responde a duas perguntas: **"está tudo certo com isto?"** e **"o que eu faço com isto?"**. A situação vem antes dos dados, e as ações ficam perto do título.

## Anatomia (ficha de registro)

**Decisão da pessoa dona (D15, "literalmente isso"):** toda página de detalhe segue esta anatomia ponto a ponto — voltar, eyebrow + título + chip, ações no nível do título ("Editar" + "…", destrutiva confirmando, cada uma pelo `can` do registro), cartão de situação, seções rótulo/valor (`DescriptionList layout="inline"`), abas com a ativa no endereço (`?tab=`) e alinhadas ao início do trilho (`Tabs block`), no mesmo contêiner da lista (`ApplicationPage`, D6 — mesma borda esquerda e mesma largura; a coluna estreita `Page width="wide"` saiu em 2026-12-02). O voltar é navegação do roteador, nunca recarrega o documento (D21). Momento na ficha ("Criado", "Último acesso") é `DateText variant="timestamp"`, relativo com o instante exato no tooltip (D22). Valor de seção é legível: idioma pelo nome ("Português (Brasil)"), nunca o código. Ação que o contrato não oferece não é inventada: é bloqueio de contrato.

1. Breadcrumb ou "← Coleção" (o que o projeto escolheu, `RTE-8`) e, se houver, a mídia do item (imagem grande + slots "0/2 fotos").
2. Eyebrow com o tipo ("Produto", "Certificado emitido"), **título**, chip curto (variante/categoria).
3. **Ações no nível do título:** "Editar" secundário + `ActionMenu` "…" para o resto. O `can` do registro decide cada uma: some a que a situação descarta, fica inerte com motivo a que a permissão, o plano ou um limite bloqueia (`ARC-ERR-9`, `UST-8`). A destrutiva fica no "…" ou isolada no rodapé, do lado oposto, e confirma (`UST-7`).
4. **Cartão de situação** logo abaixo: ícone de check/alerta + frase ("Contrato em dia · 23/11/2029 · 1096 dias restantes").
5. Progresso relacionado (anel com %, meta, período).
6. Seções de dados com título ("Identificação", "Uso"), em grade de pares rótulo/valor. **Identificadores de negócio** (protocolo, código) em mono e com botão de copiar; **id interno nunca aparece**.

## Anatomia (documento / registro emitido)

- Título = sujeito (nome da pessoa), eyebrow = tipo do documento, **status no topo à direita** ("Aprovado").
- Bloco de **chave-valor**: rótulo à esquerda em cinza, valor à direita (Avaliação, Emissão, Validade, Protocolo).
- Ação principal embaixo à esquerda ("Baixar PDF"); "Excluir" em vermelho, texto, à direita, com confirmação.

## Anatomia (evento)

- Eyebrow (categoria), título, descrição de uma linha, **status à direita** ("Inscrições abertas").
- Bloco de metadados com ícone por linha (data, local, vagas "5/40 participantes").
- Abas (Info · Participantes · Resultados), com a aba ativa no endereço (`ARC-DEL-8`); seções em cards ("Regras", "Etapas" com ação secundária).
- Mobile: o CTA de participação ("Inscrever-se") fica **fixo no rodapé**.

## Perfil

- Avatar grande + **linha de números** (Seguidores · Seguindo · Atividades), clicáveis.
- Nome + verificado, @, chips de papel ("Membro", "Nível 1"), bio curta.
- **Duas ações de mesmo peso** lado a lado: próprio perfil = "Editar perfil" + "Compartilhar"; perfil alheio = "Seguir/Seguindo" + "Compartilhar" (+ "…").
- Abas por ícone (publicações, conquistas, sobre) com sublinhado na ativa; cada ícone tem nome acessível (`ACC-1`).
- Perfil alheio com pouco conteúdo resume em vez de mostrar um vazio ("2 atividades publicadas. Ver em Explorar").

## Painel lateral (detalhe sem sair da lista)

- É um `Sheet`: compacto (`md`) por padrão, largo (`lg`) só com densidade provada (`TBL-7`).
- **O id do registro aberto vive no endereço**, e o painel busca o registro por esse id (`RTE-9`, `TBL-6`). Quem recebe o link vê o mesmo painel aberto; fechar é navegar de volta.
- **Todo painel é a mesma peça**: mesma largura, cabeçalho, seções e lugar de fechar em todo o produto. Um painel com desenho próprio é defeito.
- Cabeçalho: **a identidade do registro** (avatar ou ícone, nome, @) e fechar; nunca um título genérico ("Detalhes", "Pessoa da equipe").
- **O valor de destaque é só um pouco maior** que o resto do painel; telefone e identificador nunca são destaque.
- **O registro ligado entra na seção do assunto, com o papel que tem ali** ("Dono", "Fatura"), na peça de identidade dele, e clicar abre o detalhe daquele registro. Não existe seção "Relacionados".
- `Badge` de situação no topo do conteúdo.
- Seções chave-valor (Contato, Vínculo, Documentos), progresso, e, por último no corpo, o link "Ver ficha completa →".
- **As ações ficam no rodapé fixo, só as principais: uma ou duas**, a que o registro espera em destaque (`TBL-13`). As demais ficam no "…" da linha ou na página do registro. Nenhum botão no meio do conteúdo, nenhum "…" no painel. Rodapé e menu da linha leem a mesma lista de ações; registro sem passo pendente não tem rodapé.

## Detalhe administrativo

- Cabeçalho com avatar, nome, chips (tipo, plano, situação) e ação de gestão à direita ("Gerenciar assinatura").
- Abas com contagem (Visão geral · Equipe (1) · Membros (9)); a contagem vem do contrato (`TBL-9`).
- Painéis lado a lado em chave-valor (Identificação | Assinatura) e lista de recursos com check, com rótulos humanos.

## Estados

Na ordem de `UST-10`:

- **Carregando:** skeleton do cabeçalho + 2 seções.
- **Negado:** `Unavailable` no lugar do conteúdo, com a permissão que falta e nunca o dado protegido (`UST-9`, `PRM-4`). "Pedir acesso" só quando o contrato informa quem concede.
- **Não encontrado:** o id não resolve — removido, digitado errado **ou de outra organização**, que o backend responde como não encontrado (`PRM-5`). "Este item não existe mais ou não está nesta organização" + voltar à coleção, sem "Tentar de novo".
- **Erro:** a frase do dicionário para o código + "Tentar de novo" quando a falha é transitória.
- **Parcial:** campo ausente ("Não informado" + "Completar" quando a pessoa pode completar; "—" quando a ausência é normal, `UST-5`).

## Recuse

- Dados antes da situação: a pessoa rola para descobrir que algo venceu.
- "Data inválida", data ISO ou "—" em campo que a pessoa precisa preencher.
- Botão destrutivo com o mesmo peso de "Editar".
- Enum técnico no texto. O valor do enum é `snake_case` minúsculo no contrato (`password_reset`, `TAB-10`); a tela mostra o rótulo do i18n para esse valor, como na lista de recursos de `admin/detail-entity-panels.webp`.
- Seção "Relacionados" juntando o que sobrou.
- Tela de "sem permissão" para um registro de outra organização: ela confirma que o registro existe.
- Ação escondida porque falta permissão ou o plano não inclui; ação inerte que a situação do registro já descartou.
- Painel com botão no meio dos dados, ou com três ou mais ações no rodapé.

## Mobile

- iOS: voltar do sistema e "…" circular no topo, título no corpo da página. Android: seta do sistema e ⋮ na barra.
- Abas com texto em sentence case no dicionário ("Visão geral · Registros · Itens · Documentos"; caixa alta, se aparecer, é estilo do componente, `TXT-4`); ações rápidas como 2–3 botões com ícone acima do rótulo.
- Números em grade 2×2 com ícone colorido e rótulo curto ("Registros (12 m)").
- Detalhe aberto sobre a lista como sheet: detente média por padrão, grande só para conteúdo denso (`TBL-7`); o id fica no estado de navegação, e um deep link reabre o sheet (`RTE-9`).
- "Não encontrado" volta para a tela da coleção (`UST-10`).

## Exemplos

Ficha com situação antes dos dados.

![web/detail-item-hero-status](examples/web/detail-item-hero-status.webp)

Documento emitido.

![web/detail-key-value-document](examples/web/detail-key-value-document.webp)

Evento com metadados e abas.

![web/detail-event-tabs](examples/web/detail-event-tabs.webp)

Detalhe com aba de sublista e ação de criar. As ações de cada linha ficam no "…", com a destrutiva por último no `ActionMenu`.

![web/detail-tabs-sublist](examples/web/detail-tabs-sublist.webp)

![web/detail-profile-own](examples/web/detail-profile-own.webp)

![web/detail-profile-other](examples/web/detail-profile-other.webp)

Painel lateral sobre a lista.

![web/overlay-side-panel-detail](examples/web/overlay-side-panel-detail.webp)

![admin/detail-entity-panels](examples/admin/detail-entity-panels.webp)

![iOS · detail-item](examples/mobile/ios/detail-item.webp) ![Android · detail-item](examples/mobile/android/detail-item.webp)

![iOS · detail-member](examples/mobile/ios/detail-member.webp) ![Android · detail-member](examples/mobile/android/detail-member.webp)

![iOS · detail-event-sticky-cta](examples/mobile/ios/detail-event-sticky-cta.webp) ![Android · detail-event-sticky-cta](examples/mobile/android/detail-event-sticky-cta.webp)

![iOS · detail-profile-own](examples/mobile/ios/detail-profile-own.webp) ![Android · detail-profile-own](examples/mobile/android/detail-profile-own.webp)

![iOS · detail-profile-other](examples/mobile/ios/detail-profile-other.webp) ![Android · detail-profile-other](examples/mobile/android/detail-profile-other.webp)

![iOS · detail-profile-org](examples/mobile/ios/detail-profile-org.webp) ![Android · detail-profile-org](examples/mobile/android/detail-profile-org.webp)

**anti-exemplo**: o iOS mostra data ISO e "Data inválida"; o Android acerta só as datas ("02/03/2028 · Válida"). Os dois lados ainda mostram o primário "Abrir documento" apagado sem explicar por quê — ele fica inerte com o motivo, e o toque mostra o motivo (`UST-8`) — e "Tamanho —".

![iOS · detail-file](examples/mobile/ios/detail-file.webp) ![Android · detail-file](examples/mobile/android/detail-file.webp)

## Antes de terminar

- [ ] A situação está visível sem rolar.
- [ ] A ação principal está ao lado do título (ou fixa no rodapé no mobile).
- [ ] A destrutiva está separada, em vermelho, e confirma.
- [ ] Nenhum valor técnico cru; ação sem permissão ou fora do plano fica inerte e diz por quê, e a que não cabe na situação não aparece.
- [ ] O painel age só no rodapé, com no máximo duas ações.
- [ ] Negado e não encontrado estão desenhados e são telas diferentes.
- [ ] O painel aberto sobrevive a recarregar e ao link.
- [ ] Mesma borda esquerda e mesma largura da lista; voltar sem clarão (sem recarregar o documento).
- [ ] Todo momento relativo ("há 3 horas"), o instante exato no hover e no foco; só dia de negócio é absoluto.
