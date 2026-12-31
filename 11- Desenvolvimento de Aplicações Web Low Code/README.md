# ReservaLab

**Revisão 2 publicada em Development.** O fluxo principal foi testado no navegador em 24/12/2026, com dados fictícios.

Aplicativo web em português do Brasil para centralizar reservas, retiradas e devoluções de equipamentos de laboratório. Projeto da disciplina Desenvolvimento de Aplicações Web Low Code.

## Problema

Reservas recebidas por mensagens e inventários mantidos em planilhas deixam a equipe sem um registro único. O ReservaLab organiza os pedidos por equipamento, período, solicitante e estado, com uma fila de decisão para a equipe do laboratório.

## Funcionalidades

- Consultar equipamentos ativos, solicitar um período e acompanhar os próprios pedidos.
- Registrar equipamentos, aprovar solicitações, registrar retirada, devolução e cancelamento.
- Detectar aprovações conflitantes e sinalizar automaticamente retiradas vencidas.
- Consultar os totais de operação e a distribuição por estado em um gráfico.

## Arquitetura e tecnologias

| Camada | Responsabilidade |
| --- | --- |
| Interface | Telas web, login, formulários, fila e painel |
| Core | Entidades privadas, validações, regras de autorização e ações do empréstimo |
| Foundation | Identidade e persistência do ODC, OutSystems UI e biblioteca OutSystems Charts do Forge |

O aplicativo usa OutSystems Developer Cloud (ODC) Personal Edition, no estágio Development. O Mentor auxiliou a implementação. Em Gestão, `StatusDonut` usa o bloco `DonutChart` da biblioteca [OutSystems Charts para ODC](https://www.outsystems.com/forge/component-overview/15928/outsystems-charts-odc) e recebe os totais por estado consultados no servidor.

## Revisão em Development

- Aplicativo: [ReservaLab](https://personal-wim6g5z9-dev.outsystems.app/ReservaLab).
- Chave: `b1bb5512-533a-44c3-8aa1-ca2623d6c8a1`.
- Revisão ativa: **2**, com `Catálogo` como página inicial após a autenticação.
- O papel `LabOperator` foi concedido no ReservaLab, no estágio Development, à conta de teste autorizada. Para outro operador, o proprietário pode fazer a atribuição em **ODC Portal → Management → Govern → Users → End-user access → Manage roles**.
- Papéis do app: `ReservaLab` dá acesso às telas do solicitante. `LabOperator` também libera a área de gestão. O login aceita usuários com qualquer um desses dois papéis. As consultas e ações administrativas verificam o papel no servidor.

## Automação do processo

Ao aprovar uma solicitação, a ação de servidor verifica se já existe uma reserva aprovada ou retirada para o mesmo equipamento em intervalo sobreposto. O dia inicial e o final contam como dias reservados. A implementação bloqueia o registro do equipamento durante as transições para que duas aprovações concorrentes para o mesmo item não passem com uma leitura desatualizada. O painel identifica atrasos comparando a data atual com o prazo das reservas retiradas que ainda não foram devolvidas. O cálculo usa as datas e estados persistidos.

## Como testar

1. Abra o ReservaLab e use **Continuar com OutSystems Community** com uma conta que tenha o papel de aplicativo `LabOperator` em Development.
2. Em **Equipamentos**, cadastre um item ativo com código ainda não utilizado ou use o item de demonstração `DEMO-001`. No **Catálogo**, abra **Reservar** no card desse item.
3. Tente enviar uma data de devolução anterior à retirada. Corrija o período para incluir o dia do teste, preencha uma finalidade fictícia e envie a solicitação.
4. Em **Gestão**, aprove a solicitação. Envie outra para o mesmo item com período sobreposto e tente aprová-la enquanto a primeira estiver aprovada. O segundo pedido deve permanecer **Solicitada**.
5. Registre a retirada e a devolução do primeiro pedido. Confira o gráfico em **Gestão** e o estado **Devolvida** em **Minhas reservas**. Recarregue o histórico para conferir a persistência.

## Resultados verificados

| Cenário | Resultado na revisão 2 |
| --- | --- |
| Endereço principal e autenticação | Abriu a tela de entrada e, após autenticar, o catálogo. |
| Cadastro e catálogo | `DEMO-001`, Microscópio de demonstração, foi salvo e apareceu no catálogo. |
| Devolução anterior à retirada | O formulário exibiu a mensagem de validação e recusou o envio. |
| Solicitação válida | A reserva nº 1 apareceu como **Solicitada** no histórico. |
| Aprovação e sobreposição | A reserva nº 1 foi aprovada. A tentativa de aprovar a nº 2 no mesmo intervalo exibiu a mensagem de conflito e manteve o segundo pedido como **Solicitada**. |
| Retirada, devolução e persistência | A reserva nº 1 passou a **Retirada** e depois a **Devolvida**. O histórico ainda mostrou **Devolvida** após recarregar. |
| Indicadores e OutSystems Charts | Os totais se atualizaram e o gráfico exibiu os estados das reservas gravadas. O resultado final exibiu uma solicitação e uma devolução. |
| Aprovações quase simultâneas | Em uma segunda rodada, os comandos para as reservas nº 36 e nº 37 tiveram 89 ms de intervalo no navegador. A nº 36 passou para **Aprovada** e a nº 37 ficou **Solicitada**, com mensagem de conflito. |
| Acesso e isolamento do solicitante | A segunda conta acessou o catálogo e viu somente a própria reserva nº 38. **Gestão** e **Equipamentos** ficaram fora do menu, e o acesso direto às duas rotas retornou **Invalid permissions**. |
| Controle antes do vencimento | Em 25/12/2026, por volta de 00:19 UTC, a reserva nº 34 estava **Retirada**, com prazo no mesmo dia. O indicador **Atrasadas** estava em zero e o filtro não listou registros. |

A verificação da reserva nº 34 após o vencimento está pendente. Na largura usada nas capturas, os botões **Reservar** e **Nova reserva** tiveram texto de baixo contraste.

[Roteiro para repetir os testes de acesso, atraso e concorrência](Roteiro%20de%20testes%20-%20ReservaLab.md)

## Capturas da revisão publicada

**Tela de entrada**

![Tela de entrada do ReservaLab](evidencias/01-login.png)

**Catálogo com o equipamento DEMO-001**

![Catálogo exibindo o microscópio de demonstração](evidencias/02-catalogo.png)

**Validação de datas no formulário**

![Formulário com a mensagem de que a devolução não pode ser anterior à retirada](evidencias/03-datas-invalidas.png)

**Aprovação bloqueada por sobreposição**

![Fila de gestão com mensagem de conflito e segundo pedido ainda pendente](evidencias/04-conflito.png)

**Histórico do solicitante e devolução**

![Minhas reservas com os estados Solicitada e Devolvida](evidencias/05-historico.png)

**Indicadores e gráfico do Forge**

![Painel de gestão com o gráfico de reservas solicitadas e devolvidas](evidencias/06-painel.png)

O nome da conta de teste foi ocultado na captura da fila de gestão.

