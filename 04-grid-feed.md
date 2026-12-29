# Grade e feed

> **Contexto necessário**: o item é reconhecido pela imagem/ícone (grade) ou pelo texto e pela pessoa que publicou (feed)? Qual o modo de paginação do contrato?

Grade é para **reconhecer e escolher**; feed é para **acompanhar** o que mudou. Os dois perdem para a tabela quando a pessoa precisa comparar atributos.

## Grade de descoberta

- Busca larga + filtro de lugar + **chips de tipo** ("Todos · Pessoas · Profissionais · Empresas"), com o chip ativo preenchido. A busca e o tipo ativo vivem no endereço (`ARC-DEL-8`).
- Card: avatar grande centralizado, nome (truncado), @, linha de contexto (cidade), **ação de relação no rodapé do card** ("Seguir" ou "Seguindo").
- Cards de largura fixa; a grade preenche da esquerda e não estica um card único para a largura toda.

## Pastas e arquivos

- **Pastas primeiro, arquivos depois**, cada grupo com título e contagem ("Pastas · 2", "Arquivos · 4"). A contagem vem do contrato, não das linhas carregadas (`TBL-9`).
- Alternância grade/lista no canto direito da barra de busca.
- Card de arquivo: ícone do tipo, nome truncado, descrição/tipo, **status de validade no rodapé** ("Vencido" em `Badge` `destructive`, "Vence em breve" em `warning`, "Em dia" em texto neutro).
- No mobile os arquivos se agrupam por tipo de documento, com o título do grupo destacado (caixa alta, se houver, é estilo do componente — `TXT-4`).

## Cards-resumo (carteiras, categorias)

- Card com ícone, nome, etiqueta ("Padrão"), `ActionMenu` "…" e **o valor como protagonista**; sub-itens abaixo; ações do card no rodapé ("Nova conta", "Ver no extrato"). Os itens do "…" vêm do `can` do registro e os indisponíveis ficam inertes com motivo (`PRM-6`).
- Total de todos os cards no cabeçalho da seção ("Total R$ 4.330,00"), vindo do contrato.
- Categoria: nome, descrição de uma linha e contador no canto. O card inteiro filtra a lista.

## Feed

- Coluna central de leitura, **~680–720 px** no web, com cards empilhados.
- Cabeçalho do post: avatar, @ + verificado, contexto (onde/quando), **status do conteúdo** ("Validada"), "…".
- Corpo: título com ícone de tipo, a métrica principal grande (ex.: "Sessões 12"), texto, mídia. A mídia reserva o próprio tamanho antes de chegar.
- Rodapé: curtir e comentar com contagem à esquerda, compartilhar à direita.
- Post sem mídia não ganha placeholder; o card encolhe.
- Paginação por cursor com "Carregar mais" focável e sem total (`API-7`, ver "Paginação" em `03-list.md`); feed sem limite é janelado (`PRF-2`).

## Estados

Carregando (skeleton com a forma do card na primeira carga, `UST-2`) · negado (`Unavailable` no lugar da grade, `UST-9`) · erro (a frase do dicionário + "Tentar de novo") · grade sem resultado (termo + "Limpar filtros") · pasta vazia ("Arraste ou envie um arquivo") · feed vazio (o que seguir para ver conteúdo + link para Explorar) · parcial (mais itens por "Carregar mais").

## Recuse

- Grade de cards para dados tabulares (o mesmo layout com 6 campos de texto por card).
- Card que estica para largura total quando há só um item.
- Feed sem distinção entre conteúdo validado e não validado, quando essa distinção existe no produto.
- Contador de grupo calculado a partir dos itens carregados.

## Mobile

- Grade de descoberta: abas de tipo no topo (o texto em sentence case no dicionário; caixa alta é estilo do componente, `TXT-4`), cards de 2 colunas.
- Feed: card sem borda, separado por espaço; ações do post como ícones com contagem.
- Barra de abas inferior com o item ativo destacado (iOS: pílula de vidro; Android: ícone sólido + rótulo).

## Exemplos

![web/grid-discover-chips](examples/web/grid-discover-chips.webp)

![web/grid-folders-files](examples/web/grid-folders-files.webp)

![web/grid-summary-cards](examples/web/grid-summary-cards.webp)

![web/grid-event-cards](examples/web/grid-event-cards.webp)

![web/feed-post-cards](examples/web/feed-post-cards.webp)

![admin/grid-category-cards](examples/admin/grid-category-cards.webp)

![admin/grid-token-groups](examples/admin/grid-token-groups.webp)

![iOS · grid-discover](examples/mobile/ios/grid-discover.webp) ![Android · grid-discover](examples/mobile/android/grid-discover.webp)

![iOS · feed](examples/mobile/ios/feed.webp) ![Android · feed](examples/mobile/android/feed.webp)

![iOS · list-files-grouped](examples/mobile/ios/list-files-grouped.webp) ![Android · list-files-grouped](examples/mobile/android/list-files-grouped.webp)

## Antes de terminar

- [ ] Cada card tem um elemento visual reconhecível (avatar, ícone de tipo, miniatura); se não tem, a forma certa é lista.
- [ ] Status de validade/aprovação aparece no card, não só no detalhe.
- [ ] Um item único mantém a largura de card.
- [ ] A paginação segue o modo do contrato e as contagens vêm dele.
