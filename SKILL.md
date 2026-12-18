---
name: figma-read-optimized
description: "Lê telas, componentes e fluxos no Figma com baixo consumo de contexto, escolhendo entre design context, metadados, screenshot, variáveis e assets. Use ao analisar ou implementar um design recebido por link ou seleção do Figma."
---

# Leitura otimizada do Figma

Obtenha fidelidade estrutural e visual sem carregar o arquivo inteiro. A fonte principal para implementação é o contexto estruturado do nó; screenshot é verificação visual, não substituto de estrutura.

## Escolha o modo antes de chamar ferramentas

- **Implementação ou handoff:** use `get_design_context` no nó exato e uma `get_screenshot` da mesma seleção. Consulte variáveis e assets somente quando necessários.
- **Inventário ou navegação em arquivo grande:** comece com `get_metadata`, escolha os IDs relevantes e consulte cada trecho necessário com `get_design_context`.
- **Revisão puramente visual:** comece com `get_screenshot`. Busque contexto estruturado apenas para confirmar medidas, hierarquia, texto ou comportamento.
- **Tokens e estilos:** use `get_variable_defs` na menor seleção que contenha os estilos necessários.
- **Exportação:** use `download_assets` apenas para entregar ou implementar imagens e vetores já identificados. Screenshot não é asset de produção.

Não chame todas as ferramentas por rotina. Escolha somente as que respondem à tarefa.

## Fluxo de leitura

1. Extraia do link o arquivo e o `nodeId`. Prefira sempre um link para a seleção específica.
2. Avalie o escopo:
   - nó pequeno ou médio e bem delimitado: chame `get_design_context` diretamente;
   - página, fluxo ou frame muito grande: chame `get_metadata` primeiro;
   - pedido exclusivamente visual: chame `get_screenshot` primeiro.
3. Se `get_design_context` vier truncado ou excessivo, não repita a mesma chamada. Use `get_metadata`, divida pelos filhos relevantes e leia esses IDs separadamente.
4. Para implementação, obtenha uma screenshot do mesmo estado ou variante depois de conhecer a estrutura. Use-a para conferir composição, não para inferir valores que o contexto fornece.
5. Consulte `get_variable_defs` somente se a tarefa exigir fidelidade de cores, tipografia, espaçamento ou tokens.
6. Baixe apenas os assets efetivamente usados, depois de identificá-los no contexto.
7. Antes de nova chamada, verifique se a informação já está disponível no resultado anterior.

## Orçamento de contexto

- Não leia o arquivo inteiro quando um frame, componente ou variante basta.
- Uma screenshot por estado, variante ou breakpoint relevante é o padrão. Repita somente se o nó mudou ou se a primeira imagem não resolveu uma ambiguidade concreta.
- Não consulte metadados antes de um nó pequeno já identificado; isso adiciona uma chamada sem melhorar a leitura.
- Não solicite variáveis globais quando bastam as variáveis da seleção.
- Em listas, tabelas e grades repetidas, leia uma instância representativa e a estrutura do contêiner. Expanda outras instâncias apenas quando houver diferenças relevantes.
- Preserve um registro curto dos IDs já lidos, screenshots obtidas, estados cobertos e dúvidas restantes. Não despeje respostas brutas no relato ao usuário.
- Faça chamadas independentes em lote quando a ferramenta e o cliente permitirem, mas não aumente o escopo apenas para reduzir o número de chamadas.

## O que cada fonte prova

- `get_design_context`: hierarquia, conteúdo, layout, estilos e relações úteis à implementação.
- `get_metadata`: mapa leve de IDs, nomes, tipos, posições e dimensões; não prova fidelidade estilística.
- `get_screenshot`: aparência renderizada, proporções e composição; não prova Auto Layout, tokens ou semântica.
- `get_variable_defs`: nomes e valores de variáveis e estilos usados pela seleção.
- `download_assets`: arquivos finais ou fontes de imagem; não é necessário para apenas compreender a tela.

Quando estrutura e screenshot parecerem divergir, relate a divergência e investigue o menor nó capaz de resolvê-la. Não invente medidas a partir da imagem se houver uma fonte estruturada disponível.

## Integração com o código

O código semelhante a React/Tailwind retornado pelo Figma é uma representação do design, não uma exigência de stack. Traduza para os padrões reais do repositório e reutilize componentes existentes.

Siga o `AGENTS.md` e a stack do repositório em que a tarefa está sendo feita. Não introduza React, Tailwind ou outra biblioteca só porque a saída do MCP veio nesse formato. Se o projeto tiver skill de UI ou de framework, use-a junto com esta.

## Uso de JavaScript no arquivo

Prefira as ferramentas de leitura especializadas. Use `use_figma` somente quando uma consulta estrutural específica não puder ser respondida por elas, por exemplo contagem de filhos ou inspeção programática incomum. Antes de qualquer chamada a `use_figma`, carregue a skill `figma-use` e siga suas regras. Leitura não autoriza alteração do arquivo.

## Entrega

Resuma apenas o que afeta a decisão ou implementação:

- nós e estados analisados;
- componentes, tokens e assets relevantes;
- comportamento responsivo observado ou ainda não demonstrado;
- ambiguidades e limitações reais.

Não declare que um breakpoint, interação ou estado foi validado se ele não apareceu no contexto ou em uma seleção correspondente.
