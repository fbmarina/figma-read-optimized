# figma-read-optimized

Skill para ler telas, componentes e fluxos no Figma com baixo consumo de contexto. O agente escolhe entre design context, metadados, screenshot, variáveis e assets, em vez de carregar o arquivo inteiro.

## Instalação

```bash
npx skills add fbmarina/figma-read-optimized
```

Para conferir se o repositório é reconhecido, sem instalar:

```bash
npx skills add fbmarina/figma-read-optimized --list
```

## O que a skill faz

- Lê o nó certo no Figma, com o menor conjunto de chamadas que responde à tarefa.
- Usa o contexto estruturado como fonte principal e a screenshot como conferência visual.
- Traduz a saída do MCP para a stack e os componentes do repositório consumidor.

## Licença

MIT. Veja [LICENSE](LICENSE).
