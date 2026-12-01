# GestTI

Sistema de gestão da TI: os equipamentos, o trabalho da equipe e os pedidos que chegam dos contratos, tudo no mesmo lugar. Desenvolvido desde setembro de 2025.

**Stack:** React 18, Material UI, Vite · Node.js, Express, Mongoose, JWT · MongoDB Atlas · VPS com backup diário

## O problema

O controle dos equipamentos ficava em planilhas separadas: uma para computadores, outra para celulares, outra para chips, outra para impressoras. As tarefas da TI e os pedidos dos gestores chegavam por conversa e se perdiam no meio do caminho. Saber com quem estava cada aparelho, o que estava pendente e quem tinha pedido o quê dava trabalho.

## O que eu fiz

**Ativos**
- Computadores, celulares, chips, impressoras e colaboradores, cada um com a sua ficha e o histórico de eventos (entrega, devolução, troca, manutenção).
- Um agente instalado nos computadores faz check-in sozinho e mantém os dados de cada máquina atualizados.
- Dashboard, estatísticas, busca geral e lixeira para desfazer exclusões.

**Missões**
- Tarefas e projetos da TI num kanban (aberta, em andamento, concluída, cancelada) e numa visão por semana.
- Prioridade, prazo, responsável, tags, subtarefas, comentários e modelos para as tarefas que se repetem. Tarefas recorrentes (diária, semanal, mensal) voltam sozinhas.
- Cada missão pode ser ligada a um equipamento ou colaborador e aparece na ficha dele. Toda mudança de campo fica no histórico, com quem mudou e quando.

**Notas**
- Anotações pessoais ou da equipe, com cor, ligadas a um equipamento ou colaborador quando faz sentido.

**Solicitações**
- O gestor pede um equipamento, uma transferência ou um aumento de quadro pelo sistema, com o motivo.
- O pedido guarda uma foto de como as coisas estavam no momento em que foi feito. O gestor do contrato aprova ou recusa, e a TI registra o atendimento com um checklist.
- Cada perfil vê só o que lhe cabe: quem pede acompanha as próprias solicitações, o gestor vê as do seu contrato e a TI vê todas.

## Decisões que valeram a pena

- **API em camadas** (rotas, controllers, services, repositórios e DTOs). Dá para mexer numa regra de negócio sem encostar em rota nem em banco.
- **Limite de requisições por máquina, não por IP.** O parque inteiro sai para a internet pelo mesmo IP, então às 8h umas 200 máquinas fazendo check-in pareciam um cliente só e levavam bloqueio. O limite passou a contar pelo token de cada agente.
- **Missões e notas ligadas aos ativos.** Abrindo a ficha de um computador, aparece o que já foi feito nele e o que está pendente, sem procurar em outro lugar.
- **Backup próprio.** O plano gratuito do Atlas não tem backup automático, então um cron na VPS faz o backup diário, com o passo a passo de restauração documentado.
- **Migração:** um script importou a planilha de celulares para o banco, sem recadastro manual.
