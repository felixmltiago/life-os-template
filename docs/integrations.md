# Dot, assistentes e Google Drive

O Dot é a interface prevista para uma instância pessoal. Abre o repositório diretamente no Codex ou no Claude Code para iniciar manualmente. Num chat sem acesso ao Git, fornece um pacote de contexto mínimo com caminhos e revisão e pede propostas de alteração.

## Instrução inicial para o Dot

> Usa a cópia privada do Life OS que eu indicar. Abre AGENTS.md e canon/index.md na revisão acessível. Consulta apenas o contexto necessário para o meu pedido. Quando precisares de delegar para Codex, inclui o repositório, a revisão, o objetivo, os caminhos permitidos e o resultado esperado. Indica o que conseguires verificar e os bloqueios. Aplica governança antes de publicar, agendar ou partilhar.

Configura acesso através das opções autorizadas da tua conta e do ambiente escolhido. Para tarefas cloud, confirma que o ambiente Codex está associado à cópia certa. Para acesso a checkout local, confirma a ligação ao dispositivo e as permissões. Revê na atividade do Dot se a sessão iniciada corresponde ao pedido. [Guia oficial do Dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot).

## Matriz de validação

**Verificado** indica evidência para este template. **Parcial** indica comportamento documentado ou validação estática com ensaio da instância pendente. **Por verificar** indica ausência de evidência local. **Indisponível** aplica-se quando um ambiente testado confirma a falta de acesso ou suporte.

| Verificação | Estado inicial | Como validar e alternativa |
| --- | --- | --- |
| Dot encontra o repositório | Por verificar | Indicar a cópia privada e pedir que devolva nome e SHA de uma revisão acessível. Se falhar, indicar o checkout num ambiente Codex autorizado. |
| Dot lê Canon e projetos | Por verificar | Pedir referências a duas entradas fictícias num ensaio privado. Dar um excerto mínimo se faltar acesso. |
| Dot delega em Codex | Parcial | A delegação está documentada. Pedir uma leitura curta, conferir a sessão iniciada e a revisão. Em alternativa, abrir o pedido diretamente no Codex. |
| Codex descobre AGENTS.md | Parcial | Confirmar que uma sessão nova na raiz aplica estas instruções. É possível pedir a leitura explícita do ficheiro. |
| Codex descobre e usa skills | Parcial | Confirmar que a sessão encontra daily-briefing na lista e executa com um caso fictício. Por leitura direta, aplicar o SKILL.md correspondente. |
| Codex invoca agentes do projeto | Parcial | Delegar uma leitura independente a life_context e life_review e conferir os resultados. Em alternativa, o agente principal aplica os papéis. |
| Escrita aprovada no GitHub | Parcial | A autorização e o estado do remoto foram verificados para o template. Cada instância deve confirmar o seu ambiente com um commit autorizado e o SHA remoto. Sem escrita, entregar proposta em diff. |
| Dot consulta o estado atualizado | Por verificar | Fazer mudança aprovada num ensaio e, noutra tarefa, verificar se Dot recupera o novo SHA e a mudança. Fornecer a revisão quando necessário. |
| Dot recebe o resultado delegado | Por verificar | Comparar a saída do Codex com o resumo e as referências recebidas no Dot. Em alternativa, devolver um handoff curto. |
| Dot executa briefing agendado | Parcial | Agendamento está documentado. Ensaiar a leitura manual, configurar com autorização e validar uma execução. Executar manualmente se a rotina ou as fontes falharem. |
| Dot ou Codex acede ao Drive | Por verificar | Testar em cada ambiente com um ficheiro privado de ensaio. Se faltar acesso, usar um excerto autorizado. |
| Dot comunica conclusão e bloqueios | Parcial | O produto documenta atividade e atualizações. Em ensaio, provocar um caso de sucesso e um de acesso bloqueado, confirmando o resultado no canal pretendido. |

As convenções de descoberta e os campos de configuração seguem [AGENTS.md no Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [skills do Codex](https://learn.chatgpt.com/docs/build-skills) e [subagentes no Codex](https://learn.chatgpt.com/docs/agent-configuration/subagents). No Claude Code, CLAUDE.md importa as instruções comuns. [Memória no Claude Code](https://code.claude.com/docs/en/memory).

## Google Drive e aplicações

1. Confirma a conta, o conector disponível e o acesso mínimo necessário em cada ambiente. Usa um ficheiro de ensaio sem dados pessoais.
2. Guarda o ID ou a ligação privada em [recursos](../registry/resources.md). Faz uma leitura e confirma metadados e conteúdo contra o ficheiro esperado.
3. Acrescenta só as referências necessárias aos registos e mantém a fonte no Drive. Aplica o mesmo procedimento a calendário, email ou outros conectores quando houver uma necessidade concreta.
4. Se faltar acesso, preserva o estado da tarefa e comunica que fonte ficou por consultar. Para trabalho continuado, segue [execução e falhas](../workflows/README.md#execução-e-falhas).

É possível configurar o Drive por ambiente sem migrar as pastas existentes. A possibilidade de ligar o Drive a um produto depende da conta, da sessão e dos controlos do workspace. [Configuração do Google Drive no ChatGPT](https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt).
