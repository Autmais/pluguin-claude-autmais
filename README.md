# AutMais

Conecte o AutMais ao seu fluxo contábil e fiscal. Consulte empresas, documentos fiscais, vencimentos de certificados digitais, extratos bancários e informações contábeis. Execute operações disponíveis somente conforme as permissões do usuário conectado, com confirmação explícita para ações de alto risco. As funcionalidades dependem dos módulos contratados, do papel do usuário, das empresas liberadas e do consentimento concedido. O plugin não substitui a revisão de um profissional contábil.

Ao instalar, conecte o servidor `autmais` e entre com sua conta AutMais (OAuth).

## Dados e conexões

O plugin conecta o Claude ao servidor MCP do AutMais em `https://mcp.autmais.com.br/mcp`. Consultas e alterações feitas pelo Claude são enviadas a esse servidor e executadas com as permissões da sua conta. A autenticação é feita por OAuth, e o plugin não armazena senhas nem certificados digitais. Dados sensíveis, como senhas, certificados e tokens, não são exibidos nas respostas.

Para ver a política de privacidade do AutMais, acesse https://www.autmais.com.br/politica-privacidade.

## Ações de alto risco

Operações que alteram dados pedem confirmação explícita antes de serem executadas.
