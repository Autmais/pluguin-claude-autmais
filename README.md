# AutMais

Conecte o AutMais ao seu fluxo contábil e fiscal. Consulte empresas, documentos fiscais, vencimentos de certificados digitais, extratos bancários e informações contábeis. Execute operações disponíveis somente conforme as permissões do usuário conectado, com confirmação explícita para ações de alto risco. As funcionalidades dependem dos módulos contratados, do papel do usuário, das empresas liberadas e do consentimento concedido. O plugin não substitui a revisão de um profissional contábil.

Ao instalar, conecte o servidor `autmais` e entre com sua conta AutMais (OAuth).

## Dados e conexões

O plugin conecta o Claude ao servidor MCP do AutMais em `https://mcp.autmais.com.br/mcp`. Consultas e alterações feitas pelo Claude são enviadas a esse servidor e executadas com as permissões da sua conta. A autenticação é feita por OAuth, e o plugin não armazena senhas nem certificados digitais. Dados sensíveis, como senhas, certificados e tokens, não são exibidos nas respostas.

Para ver a política de privacidade do AutMais, acesse https://www.autmais.com.br/politica-privacidade.

## Permissões e acesso

O plugin não tem permissões próprias. Cada consulta e cada alteração é feita com o usuário que entrou pela autenticação OAuth, e o servidor só responde com o que esse usuário já consegue ver ou fazer na plataforma web do AutMais. Ou seja, o Claude não enxerga nem altera nada além do seu acesso normal.

- **Empresas e módulos**: você vê apenas as empresas liberadas ao seu usuário e os módulos a que ele tem acesso, conforme seu papel e departamento. Para conferir, peça ao Claude "meus acessos", que consulta o que esta autorização pode acessar.
- **Ações de escrita**: exigem o mesmo acesso que a tela equivalente exige na plataforma. Se a plataforma recusar a ação para o seu usuário, o Claude também não a executa.
- **Ferramenta ausente**: se uma ferramenta não aparecer para o Claude, falta escopo, módulo, departamento ou papel para o seu usuário. Nesse caso, peça a quem administra o acesso no AutMais que ajuste as permissões, ou reautorize a conexão. O plugin não contorna essa restrição.
- **Responsabilidade**: as alterações feitas pelo Claude são executadas com o seu usuário, como se fossem feitas por você na plataforma. Revise antes de confirmar qualquer ação de alto risco.
- **Dados sensíveis**: senhas, certificados e tokens não são exibidos nas respostas.

## O que o servidor pode fazer

O servidor `autmais` expõe ferramentas de consulta e de escrita. Ferramentas de consulta apenas leem dados. As de escrita podem:

- **Enviar arquivos e dados ao AutMais**: subir extratos bancários, planilhas, comprovantes, notas fiscais e arquivos de parametrização para processamento, e enviar lançamentos e notas ao sistema contábil integrado.
- **Enviar e-mails**: enviar por e-mail o arquivo de alíquota efetiva aos destinatários informados.
- **Disparar processamentos**: buscar XML de notas no portal nacional, enviar integrações contábeis, detalhar notas de logs e reprocessar OCR de arquivos.
- **Compartilhar acesso**: gerar, renovar, regenerar, bloquear ou desbloquear o link do cliente de uma empresa, e criar grupos de empresas com um usuário do Painel do Cliente.
- **Excluir dados**: excluir extratos, planilhas e comprovantes anexados, lançamentos fiscais, grupos de empresas, etiquetas e configurações de layout. Excluir uma página da wiki não apaga nada diretamente: a ferramenta gera apenas o link da tela em que o responsável confirma a exclusão.
- **Alterar acesso e vínculos**: alterar o acesso ao módulo Financeiro de grupos, vincular ou desvincular empresas de grupos, trocar a empresa dona de uma conexão bancária Open Finance, inativar conexões e pedir nova busca Open Finance.
- **Alterar cadastros**: criar empresas, atualizar dados de empresas (nome, CNPJ, regime tributário, inscrições), alterar parametrização contábil e fiscal, ativar ou inativar módulos, e atualizar seu próprio nome e e-mail.
- **Criar lançamentos**: criar lançamentos de inventário, de NF de entrada e de serviços prestados, e gerar arquivos de importação para o sistema contábil.
- **Manifestar notas fiscais**: registrar, para notas recebidas, a ciência da operação, a confirmação, a operação não realizada ou o desconhecimento da operação.
- **Alterar lançamentos e conciliações**: editar, inserir, excluir ou desmembrar linhas de extratos e planilhas, aplicar regras de classificação, iniciar e excluir conciliações, conciliar ou desconciliar lançamentos e marcar contas como conciliadas.
- **Alterar configurações fiscais**: ler e gravar a configuração fiscal do escritório e dos grupos, incluindo datas de virada e permissões de importação.
- **Editar a wiki de apoio**: propor edições em páginas existentes e enviar páginas em rascunho para revisão.

Não encontramos, entre as ferramentas do servidor, nenhuma que realize pagamentos.

## Ações de alto risco

Operações que alteram dados, enviam informações ou e-mails, manifestam notas ou alteram acesso pedem confirmação explícita antes de serem executadas. Ferramentas que exigem confirmação devolvem `CONFIRMACAO_NECESSARIA` na primeira chamada, sem alterar nada, e só executam depois que você confirmar.
