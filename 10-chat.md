# Conversa

> **Contexto necessário**: conversa livre ou pedidos estruturados (solicitar documento, aprovar), quem inicia, se há anexos.

## Anatomia

- **Web: dois painéis.** À esquerda a lista (título "Conversas", botão de nova conversa, busca "Pesquise por nome ou @usuário"); à direita a thread ou o vazio. A conversa aberta vive no endereço (`ARC-DEL-8`), e uma notificação abre a própria conversa (`RTE-11`).
- **Linha da lista:** avatar, nome, @, prévia da última mensagem (truncada), tempo relativo, **contador de não lidas** em `Badge`.
- **Thread:** cabeçalho com avatar, nome, @ e "…"; separador de dia ("Hoje"); bolhas da pessoa à direita com hora e status de entrega (✓ enviado / ✓✓ lido, no tom de sucesso); anexo como card com ícone do tipo e "Toque para abrir"; **eventos do sistema em texto pequeno, fora das bolhas** ("Entregue sem assinatura digital").
- **Ação estruturada no rodapé** quando o canal serve para pedidos ("+ Solicitar documento"), no lugar ou ao lado da caixa de texto.

## Regras

- Pedido estruturado vira mensagem com título ("Solicitação: Comprovante de vínculo"), não texto livre.
- Vazio do painel da direita: ícone, "Nenhuma conversa ainda", "As conversas com suas organizações aparecem aqui."
- Filtro na lista quando há tipos de conversa (pendentes, aprovadas).
- Mensagem que falhou fica na thread com "Não enviada · Tentar de novo". O reenvio é manual e usa a mesma chave de idempotência (`ARC-IDM-6`), para a mensagem não chegar duas vezes.
- Mensagens novas entram no lugar, sem carregar (`UST-2`); o histórico antigo vem por "Carregar mais" (cursor, `API-7`).

## Estados

Lista vazia · nenhuma conversa selecionada (painel da direita com instrução) · conversa não encontrada (link para uma conversa removida ou de outra organização: motivo + voltar à lista, `UST-10`) · enviando (bolha esmaecida) · falha de envio (aviso na bolha + reenviar) · offline (caixa de texto inerte com "Sem conexão"; nada fica na fila nem é enviado sozinho ao voltar, `UST-12`).

## Recuse

- Thread sem separador de dia.
- Anexo mostrado como link de texto cru.
- Status de entrega sem diferença entre enviado e lido.
- Mensagem guardada offline e enviada sozinha quando a conexão volta.

## Exemplos

![web/state-empty-two-pane](examples/web/state-empty-two-pane.webp)

![iOS · chat-list](examples/mobile/ios/chat-list.webp) ![Android · chat-list](examples/mobile/android/chat-list.webp)

![iOS · chat-thread](examples/mobile/ios/chat-thread.webp) ![Android · chat-thread](examples/mobile/android/chat-thread.webp)

## Antes de terminar

- [ ] A linha da lista tem prévia, tempo relativo e contador de não lidas.
- [ ] A thread tem separador de dia e o status de entrega distingue enviado de lido.
- [ ] Anexo é card com tipo, não link.
- [ ] Os eventos do sistema estão fora das bolhas.
- [ ] Offline, a caixa de texto fica inerte com motivo e nada é enviado sozinho.
