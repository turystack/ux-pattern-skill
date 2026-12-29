# Critique — revisar uma tela pronta

> **Contexto necessário**: a tela renderizada (print ou app rodando), o tipo dela e a superfície (app de gestão, superfície pública ou nativo). Revisar código sem ver a tela não conta.

A revisão roda sobre o que a pessoa vê, não sobre a intenção do código. Abra o print, abra a referência do tipo e compare com os prints de `examples/`. Alguns prints são anti-exemplos, marcados assim nas referências; não use um deles como régua. Cada achado cita a regra desta skill e, quando houver, o id da lei de engenharia que ele viola (`UST-8`, `TBL-9`…).

## Passo a passo

1. **Classifique** a tela (`SKILL.md`) e leia a referência do tipo.
2. **Teste dos 5 segundos:** olhando o print, responda onde estou, o que importa e qual é a próxima ação. Se uma das três não sai, é P1.
3. **Varra a hierarquia:** conte os botões preenchidos do conteúdo (deve ser 1 por contexto). No web não pode existir botão flutuante. Ache a destrutiva: está separada, em vermelho, e confirma?
4. **Varra o indisponível:** a ação sem permissão, fora do plano ou no limite está visível, inerte e com motivo alcançável por hover, foco e leitor de tela — no nativo, por toque (`ARC-ERR-9`, `UST-8`)? A que a situação do registro descarta sumiu (abra um registro de cada situação)? Algo foi apagado sem frase? A única inércia sem frase permitida é a do envio em andamento.
5. **Varra o status:** a exceção salta? O repouso está neutro? Há no máximo 2 variantes de `Badge` na tela em repouso?
6. **Varra o texto:** apague de cabeça cada frase que não é rótulo, valor ou a linha do cabeçalho; se a tarefa continua possível, a frase sai. Procure dado técnico cru (ISO, enum, id interno, flag/variável), plural "(s)", subtítulo redundante, erro escrito à mão em vez da frase do dicionário, maiúsculas nas palavras em vez de estilo do componente, e truncamento em valor/data/status.
7. **Varra o endereço:** recarregue a tela. Busca, filtros, ordenação, aba, página e painel aberto continuam iguais (`ARC-DEL-8`, `ARC-DEL-9`)? Fechar o painel volta no histórico?
8. **Varra as leituras:** na aba de rede, a página com 20 linhas faz o mesmo número de requisições que com 5 (`API-12`), e nada é pedido de novo com a tela parada, ao voltar para a aba ou quando a rede volta (`PRF-5`). **Varra os números:** cada contagem de aba, KPI e opção de filtro vem da leitura de contagens (`TBL-9`)? Nenhuma mostra "0" enquanto carrega ou depois de falhar? A paginação segue o modo do contrato (`API-7`)?
9. **Varra a acessibilidade:** meça o que o primitivo deveria garantir — contraste do texto ≥ 4,5:1 e do não-texto ≥ 3:1 (`AXS-9`), foco visível, alvo de toque (`RSP-4`), nome acessível em botão só de ícone (`ACC-1`), status que não depende só de cor, e o maior tamanho de texto sem corte (`ACC-9`).
10. **Varra os estados:** a seção Estados da referência do tipo foi coberta — carregando, negado, não encontrado, erro, vazio, sem resultado, parcial, offline (`UST-10`, `UST-12`)? Negado e não encontrado não oferecem "Tentar de novo"?
11. **Varra a largura:** app de gestão em 1280 px sem reorganização por largura e com a tabela rolando dentro do contêiner; superfície pública na largura de um celular (`RSP-1`, `RSP-3`).
12. **Mobile:** a ação principal está ao alcance do polegar? O componente é o da plataforma? Não há formulário de login nem checkout nativo?
13. **Varra a repetição:** o mesmo alerta, seletor, ação ou dado aparece em dois lugares da tela? A mesma entidade tem dois desenhos? Um painel, filtro ou vazio difere dos outros? Fica um.
14. **Leia as decisões deste produto** (`COM-13`) e confira a tela contra elas. Uma correção que vale para todas as telas é declarada e varrida em todas, não feita numa.
15. **Rode o checklist "Antes de terminar"** da referência do tipo.

## Severidade

- **P0 — impede a tarefa:** ação principal ausente ou escondida, dado errado ou técnico onde a pessoa decide ("Data inválida" num prazo), destrutiva sem confirmação, ação que alcança outros registros sem impacto na confirmação, texto ilegível (contraste < 3:1), registro de outra organização mostrado como "sem permissão".
- **P1 — confunde:** duas primárias, situação abaixo da dobra, estado vazio genérico, ação sem permissão ou fora do plano escondida, ação apagada sem motivo, ação inerte que a situação já descartou, painel de detalhe com ação fora do rodapé, erro sem instrução ou fora do dicionário, erro de servidor que apaga o que foi digitado, contagem calculada no cliente, estado de lista que some ao recarregar, "Tentar de novo" em negado ou não encontrado.
- **P2 — atrita:** falta contagem onde a leitura de contagens a oferece, falta padrão preenchido, truncamento em valor, ordem de grupo de menu, delta sem base, filtro aplicado sem chip.
- **P3 — acabamento:** alinhamento, espaçamento, ícone inconsistente, copy pouco natural.

## Sinais de tela montada no automático

- Quatro cartões de número no topo que não têm relação com o resto.
- `Badge` colorido em todas as linhas.
- Cartão dentro de cartão dentro de cartão.
- Subtítulo que repete o título.
- Rótulo de eyebrow em cima de todo título.
- Ícone decorativo sem função em cada linha.
- Botão "Salvar" em tela de toggles.
- Estado vazio igual em todas as telas.
- Botões apagados sem motivo.
- A mesma tela no mobile com a tabela espremida.

## Formato do relatório

| # | Sev. | Onde | Problema | Correção | Referência |
|---|---|---|---|---|---|
| 1 | P1 | cabeçalho | "Salvar" e "Publicar" preenchidos | "Publicar" primário, "Salvar" secundário | foundations › Hierarquia de ação |
| 2 | P1 | menu da linha | "Excluir" some para quem não tem a permissão | item inerte com o motivo da permissão | foundations › Hierarquia de ação (`PRM-6`, `UST-8`) |

Feche com uma linha: o que está bom e deve ficar.
