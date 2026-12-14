# Arquitetura

O assistente conversa com o utilizador e faz a triagem. Um ambiente de execução, por exemplo Codex, lê as instruções, aplica os procedimentos e submete alterações autorizadas. O repositório privado mantém o contexto e os registos duradouros. Um conector autorizado pode recuperar dados dinâmicos ou ativos privados de outra fonte.

## Decisões iniciais

- **Markdown como base comum.** O núcleo não depende da memória do assistente nem de um serviço de recuperação. [AGENTS.md](../AGENTS.md), os índices e a pesquisa local permitem recuperar o mínimo necessário. As skills são procedimentos legíveis que funcionam também por leitura direta.
- **Um registo por estado.** O Canon guarda contexto atual. A memória preserva histórico útil. A informação de um domínio herda contexto global através de ligações. Um projeto guarda o seu próprio estado e o [índice](../projects/index.md) aponta para o caminho atual.
- **Estrutura progressiva.** Mantém alguns índices permanentes e cria ficheiros operacionais a pedido. A estrutura de um projeto cresce quando o trabalho exigir um plano, entregável ou histórico próprio.
- **Papéis portáteis.** Os [papéis](../agents/README.md) são a referência. Os ficheiros nativos do Codex remetem para os papéis, preservando a configuração de segurança da sessão. O agente principal consolida propostas e gere escrita.
- **Separação de ativos.** O [registo de recursos](../registry/resources.md) guarda referências privadas. A fonte continua a deter o ficheiro original e a controlar o acesso.
- **Agendamento explícito.** Os [fluxos](../workflows/README.md) são executáveis manualmente. Os registos declarativos descrevem cadência e estado. A plataforma escolhida é responsável pelo disparo, pelas permissões e pela entrega.

## Usar contexto já existente

Se já usas o AI Project Template, escolhe os dados autorizados para importar. Encaminha preferências e situação atual para o Canon, objetivos e progresso para o projeto correspondente e decisões passadas úteis para a memória. Revê duplicados e divergências antes de gravar. Mantém ligações privadas para ativos. Preserva a organização das pastas no Drive e migra apenas o contexto com valor.

Para mudar de assistente, usa [fechar](../commands/close.md) e [iniciar](../commands/start.md). Se só houver acesso de leitura, passa a revisão e um conjunto mínimo de referências. Quando houver escrita autorizada, reconcilia a versão remota e verifica a publicação. Segue a [governança](../governance/README.md) para tratar conflitos.
