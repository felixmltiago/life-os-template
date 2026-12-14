# Papéis e trabalho delegado

O agente principal recebe a intenção, determina o âmbito e coordena as alterações. Usa os papéis quando um trabalho independente ou uma revisão separada acrescentar valor. No Codex, os ficheiros em .codex/agents/ apontam para as definições abaixo. Noutro ambiente, o próprio assistente pode aplicar um papel diretamente.

| Papel | Responsabilidade | Skills |
| --- | --- | --- |
| [Contexto](context.md) | Recuperar, conferir e reconciliar o Canon | context-retrieval, canon-update |
| [Revisão](reviewer.md) | Rever portfólio ou entregas com evidência | life-review, context-retrieval |

Um pedido delegado indica objetivo, âmbito, revisão, caminhos autorizados, ações permitidas e resultado esperado. Passa apenas o mínimo de contexto. O retorno indica evidência por caminho ou fonte, recomendação, incertezas, alterações propostas e bloqueios. O agente principal consolida os resultados e valida a base e o diff antes de escrever. Permissões técnicas são as da sessão principal. Os papéis impõem limites de trabalho por instruções.
