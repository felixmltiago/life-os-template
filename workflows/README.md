# Fluxos operacionais

[Agendamentos](schedules.toml) contém os fluxos iniciais e o seu estado declarativo. Podes executá-los manualmente com as skills indicadas. As frequências são sugestões para uma futura instância pessoal.

- **Briefing diário** consulta o estado conhecido, prepara ações e devolve um resumo ao utilizador.
- **Revisão semanal** compara resultados, capacidade e prioridades, com propostas de alteração.
- **Reconciliação do Canon** inicia-se por uma interação relevante e autorizada. A autorização de escrita segue a política do Canon.
- **Revisões mensais ou trimestrais** podem reutilizar a revisão semanal com horizonte e objetivos ajustados, quando houver uma necessidade concreta.

## Ativação

Escolhe ambiente, origem, fuso, horário, destino, permissões e condição de paragem. Ensaiar primeiro com dados autorizados permite confirmar acesso e cobertura. Após aprovação, procura um agendamento equivalente, configura apenas um e verifica a próxima execução na plataforma. Podes pausar ou rever pela mesma plataforma. O estado no ficheiro TOML só é alterado após essa verificação.

## Notificações

| Prioridade | Entrega |
| --- | --- |
| P0 · Crítica | Imediata após deteção, se o canal autorizado estiver disponível |
| P1 · Importante | Logo que possível, respeitando a política de disponibilidade acordada |
| P2 · Informativa | Briefing diário |
| P3 · Melhoria | Revisão semanal |
| P4 · Contexto | Registo silencioso se tiver valor de retenção |

Indica acontecimento, impacto, ação proposta, decisão necessária e preparação já concluída. Cumpre as horas de silêncio acordadas. Usa um ID estável por assunto para evitar notificações repetidas. Volta a alertar quando o impacto, o prazo ou a decisão requerida mudar de forma relevante. Sem canal disponível, guarda a pendência autorizada para o próximo contacto.

## Execução e falhas

Para trabalho interrompido ou que vá mudar de agente, cria um registo curto em state/ apenas quando for útil e permitido. Para dados que devam permanecer locais, usa work/ e comunica a limitação de portabilidade. Reaproveita o mesmo ID numa nova tentativa.

| Campo | Conteúdo |
| --- | --- |
| Identificação | ID estável do fluxo e período ou ID do evento |
| Estado | Pendente, em execução, bloqueado, parcial ou concluído |
| Atualidade | Base Git, fontes lidas, data da última verificação e da última execução bem-sucedida |
| Resultado | Entrega ou referência, efeitos já verificados e mudanças locais por publicar |
| Retoma | Bloqueio, responsável, próxima ação e condição para tentar novamente |

Antes de repetir, confirma se o ID já foi concluído e verifica os efeitos de uma tentativa parcial. Se existir execução concorrente, aguarda ou coordena com o responsável. Nunca marques como concluído o que só foi proposto. Com capacidade limitada, dá prioridade a compromissos e riscos materiais. Usa a revisão manual quando o agendamento ou a integração ficar indisponível.
