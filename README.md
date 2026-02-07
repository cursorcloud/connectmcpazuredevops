# Connect MCP Azure DevOps

Configuração MCP (Model Context Protocol) para integração com Azure DevOps no Cursor/VS Code.

## Configuração

O arquivo `.vscode/mcp.json` define o servidor MCP do Azure DevOps. Ao iniciar, será solicitado o nome da sua organização do Azure DevOps (ex: `contoso`).

## Como usar

1. Abra o Cursor ou VS Code neste projeto
2. O MCP solicitará a organização do Azure DevOps
3. Após configurado, você poderá interagir com work items, boards e pipelines do Azure DevOps através do assistente de IA

## Estrutura

- `.vscode/mcp.json` - Configuração do servidor MCP Azure DevOps
- `.github/copilot-instructions.md` - Instruções para o assistente de IA
