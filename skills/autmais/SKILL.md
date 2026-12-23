---
name: autmais
description: "Como usar o servidor MCP autmais-mcp (Autmais, SaaS contábil e fiscal): a wiki embutida (wiki_query / wiki_read) é a fonte oficial e o catálogo fechado de ferramentas está em mcp/ferramentas.md. Use sempre que o pedido envolver ler ou gravar dado do Autmais via MCP, ou antes de afirmar que algo não é possível pelo MCP."
---

# Autmais — como usar o MCP `autmais-mcp`

A **wiki embutida no servidor é a fonte oficial**. Este guia só aponta o caminho: nunca decida
de memória o que uma ferramenta faz, aceita ou recusa.

## Para onde ir

| Preciso de… | Ir para |
| --- | --- |
| Saber se o MCP faz algo, achar a ferramenta | `wiki_read("mcp/ferramentas.md")` — regras comuns e índice. **Ler antes de dizer "não dá".** |
| Campos, ações e recusas de uma ferramenta | página do grupo linkada no hub (`mcp/ferramentas-<assunto>.md`). **Abrir antes da 1ª chamada.** |
| Caminho de tela, conceito, "como o Autmais trata X" | `wiki_query(termo curto)` → `wiki_read` no melhor resultado |
| Falha ou chamado conhecido | `wiki_query` em `suporte/` |
| Wiki sem resposta | dizer que **não está documentado**; não completar de cabeça |

"Como ver / onde acho X": responder com o **caminho de clique do usuário** (menu → item →
filtro → botão), não com rota de API.

## Roteiro com dado

1. `consultar_meus_acessos` — o que o usuário pode (departamentos, módulos, empresas barradas).
2. `listar_empresas` — guardar o `idCompanie` (quase toda ferramenta pede ele, não o código).
3. **Ler antes de escrever**: achar o identificador do registro e conferir que é da empresa certa.
4. Escrever. Ação de alto risco: a 1ª chamada **não altera nada** e devolve
   `CONFIRMACAO_NECESSARIA`; só repetir após o ok explícito do usuário.
5. Conferir pela leitura indicada em `comoVerificar`. `aceito: true` não é concluído.

## Não desistir cedo

Pedido informal que parece não ter ferramenta ("quantos extratos exportei essa semana") não é
motivo de recusa. Antes de dizer que o MCP não faz:

1. **Traduza o verbo** para o que o sistema registra (exportar, subir, mandar → importado /
   enviado) e confira no hub e na página do grupo qual ferramenta cobre.
2. **Chame as candidatas** com os filtros que elas aceitam (período, usuário, empresa, status,
   inclusive excluídos). Nunca conclua "seria preciso criar uma ferramenta" sem ter chamado.
3. **Responda com o que existe**, dizendo qual interpretação usou e o que a ferramenta não
   informa. Resposta aproximada e explicada vale mais que recusa.
4. Pedido sobre o próprio usuário ("eu", "meus"): descubra quem ele é (`listar_meu_perfil`,
   `consultar_meus_acessos`) e filtre por ele.
5. Período relativo ("esta semana", "hoje"): calcule datas absolutas (semana começa na
   segunda) e diga o intervalo usado.
6. Contagem: use o `total` da leitura e diga se inclui registros excluídos.
7. Não peça ao usuário para "usar as ferramentas": use-as, e só pergunte se houver dúvida real.

## Armadilhas

- Ferramenta fora de `tools/list` = falta escopo, módulo, departamento ou papel; **não** é
  "o Autmais não tem". Pedir ao usuário que ajuste o acesso ou reautorize; nunca contornar.
- Campo desconhecido dá `ENTRADA_INVALIDA` (a mensagem lista os aceitos): não mande campo "por garantia".
- `tudo` / `limite: 0` cortam em 300 em várias leituras sem avisar: pagine por `pagina` e `temMais`.
- Trate erro pelo `codigo`, não pela mensagem.
- Complexidade (várias chamadas encadeadas) não é motivo para recusar; só a ausência confirmada
  na wiki e no catálogo é.
- Identificador ambíguo ("empresa 2"): resolver sozinho listando e casando nome/código; só
  perguntar se houver zero ou mais de um candidato, já mostrando as opções.
- Dado sensível (senha, certificado, token) nunca vai para resposta, log ou página da wiki.
- Editar a wiki (`wiki_ingest_*`, `wiki_propor_edicao`, `wiki_lint_*`, `wiki_review`) é só do time:
  ler `mcp/ferramentas-wiki.md` antes.
