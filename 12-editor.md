# Editor / canvas

> **Contexto necessário**: o que se cria (cena, template, layout), se há pré-visualização/simulação, como se salva (manual, rascunho, versão).

Ferramenta de criação ocupa a tela inteira e **sai da casca do produto**. A pessoa precisa de área de trabalho, não de navegação.

## Anatomia (três painéis)

1. **Barra superior:** "← Voltar" / nome do documento à esquerda; à direita, ações de arquivo em secundário ("Modelos", "Configurações", "Salvar modelo") e **"Salvar" primário**, o único preenchido da barra.
2. **Biblioteca à esquerda:** título + instrução ("Clique para adicionar ao canvas"), itens agrupados por categoria, cada um com marcador de cor do tipo.
3. **Área central:** canvas com **barra de ferramentas flutuante** (desfazer/refazer · ferramentas · ação de modo como "Simular" · câmera) e controles de zoom no canto ("+ 123% −", tela cheia). A ação de modo pode ser preenchida **dentro da toolbar**; ela não compete com o "Salvar" porque muda a visualização, não o documento.
4. **Inspetor à direita:** propriedades do item selecionado; **vazio = instrução** ("Selecione um item no canvas para configurá-lo.").
5. **Dica de atalhos** discreta no rodapé do canvas ("Setas: navegar · Ctrl+D duplica · Delete remove").

## Editor de conteúdo (texto/template)

- Abas Conteúdo · Configurações · Versões · Histórico. Abas sem dado ainda ficam inertes com o motivo, não somem (`UST-8`).
- **Edição à esquerda, pré-visualização à direita** ao vivo.
- Canal/formato em select no topo; inserir variável por botão ("Variável"), não por digitação de sintaxe.

## Regras

- Um só "Salvar" primário na barra; estado "Salvo · há 2 min" / "Alterações não salvas" visível perto dele.
- Sair com alteração não salva pergunta antes, em toda saída (`FRM-13`).
- Atalhos de teclado para o que se repete, com a dica à vista no começo.
- Selecionar no canvas destaca no inspetor, e vice-versa.
- Remover um item do canvas é edição do documento (desfazer cobre); excluir o documento é destrutivo e confirma (`UST-7`).

## Estados

Canvas vazio (instrução "Arraste da biblioteca para começar") · nada selecionado (inspetor com instrução) · salvando (spinner no "Salvar") · falha ao salvar (alerta na barra com a frase do dicionário para o código; nada se perde; "Tentar de novo" com a mesma chave de idempotência, `ARC-IDM-6`) · offline ("Salvar" inerte com "Sem conexão", `UST-12`) · pré-visualização sem dado (mostre um exemplo marcado como exemplo).

## Recuse

- Inspetor vazio em branco.
- Barra lateral do produto ocupando espaço do canvas.
- Sintaxe crua (`{{variavel}}`) como única forma de inserir dado.
- Dois preenchidos na barra superior.

## Exemplos

![web/editor-canvas-3pane](examples/web/editor-canvas-3pane.webp)

![admin/editor-content-preview](examples/admin/editor-content-preview.webp)

![admin/grid-token-groups](examples/admin/grid-token-groups.webp)

## Antes de terminar

- [ ] A casca do produto não aparece.
- [ ] Há um único preenchido na barra superior, e o estado de salvamento está visível.
- [ ] O inspetor vazio tem instrução.
- [ ] Os atalhos estão visíveis em algum lugar da tela.
- [ ] Sair com alteração não salva pergunta antes.
