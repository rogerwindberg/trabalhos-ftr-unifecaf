# Ritmo

Ritmo é um planejador móvel de sessões de estudo para universitários com rotinas fragmentadas. O protótipo demonstra como transformar uma tarefa acadêmica em uma sessão com data, horário e duração, confirmando o agendamento no plano do dia.

## Fluxo principal

| Tela | Ação |
| --- | --- |
| 01 · Boas-vindas | Toque em **Começar**. |
| 02 · Meu dia vazio | Toque em **Adicionar tarefa**. |
| 03 · Escolher disciplina | Selecione **Estatística**. |
| 04 · Detalhes da tarefa | Confira os dados de exemplo e toque em **Revisar tarefa**. |
| 05 · Revisar tarefa | Use **Voltar aos detalhes** para conferir os dados novamente ou **Agendar tarefa** para confirmar. |
| 06 · Meu dia com tarefa | Confira **Tarefa agendada** e localize **Revisar probabilidade**, das 19h00 às 19h30. |

O caso é uma simulação guiada com dados fixos. As três etapas de criação têm retorno. O campo preenchido é um componente visual e os valores do exemplo são predefinidos.

## Decisões de design

- **Jornada.** O plano abre com uma única ação principal. A criação foi dividida em três etapas com indicador textual para facilitar a orientação.
- **Prevenção e retorno.** O resumo repete a disciplina, o dia e o horário. A etapa de revisão permite voltar aos detalhes antes de agendar.
- **Interface.** A tipografia Inter, as margens consistentes e os estilos locais de cor tornam a hierarquia previsível. O verde escuro marca a ação primária. Botões, campo preenchido e cartão de disciplina são componentes editáveis e reutilizáveis.
- **Acessibilidade.** Os principais alvos de toque têm 48 px de altura ou mais. Progresso e confirmação combinam texto com indicações visuais. O design system apresenta um exemplo visual de foco.