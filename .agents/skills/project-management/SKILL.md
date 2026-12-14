---
name: project-management
description: Decide se um objetivo justifica um projeto pessoal e cria, atualiza, pausa ou encerra projetos, preservando estado e referências.
---

# Gerir um projeto

1. Usa context-retrieval para ler o objetivo, as restrições e os projetos relacionados. Se a intenção for uma ação isolada ou responsabilidade recorrente, propõe registá-la em operações. Se já existir um projeto equivalente, propõe a atualização do existente.
2. Para uma iniciativa finita, define resultado, critério verificável, domínio, dependências, primeira ação e estado. Se o utilizador pedir uma entrevista ou a ideia tiver decisões interdependentes, usa [grill-me](../grill-me/SKILL.md). Assume datas apenas quando forem indicadas ou acordadas. Adapta templates/project.md a um README na localização definida em projects/index.md.
3. Se a criação ou atualização estiver autorizada, confirma que o identificador é único e preserva referências no índice. Em mudança de grupo, verifica se o destino está livre, move o projeto sem substituir ficheiros e atualiza ligações na mesma alteração. Caso haja divergência, apresenta-a antes de escrever.
4. Regista progresso observado, bloqueios, próxima ação e decisões aprovadas. Para encerrar, compara o resultado com os critérios, descreve pendências e propõe cancelar ou concluir conforme a evidência. Revê o diff e devolve localização, estado e próximo passo.
