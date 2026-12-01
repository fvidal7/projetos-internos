# Agente MDM

App Android que executa nos celulares corporativos as tarefas que o IBM MaaS360 não tem de forma nativa. O MaaS360 agenda e dispara, o app faz o trabalho no aparelho e devolve o resultado. Versão atual: 1.2.10.

**Stack:** Kotlin, sem bibliotecas externas (Android 11+) · Knox Service Plugin · Google Apps Script (receptor, planilha e painel web)

## O problema

Os celulares de campo enchiam de fotos, downloads e arquivos do WhatsApp até atrapalhar o trabalho, e resolver dependia de pegar o aparelho na mão. A TI também não tinha como saber, sem perguntar para cada pessoa, quais aparelhos estavam sem espaço, com bateria ruim, sem chip ou gastando dados demais.

## O que eu fiz

- **Tarefas disparadas pelo MaaS360:** o app abre sem tela, agenda a tarefa num job do sistema e fecha na hora.
- **Limpeza:** apaga arquivos antigos de pastas definidas (Download, WhatsApp e capturas de tela), sempre respeitando um prazo mínimo.
- **Relatórios:** saúde do aparelho (permissões, versões, chip, trocas e retiradas de chip, opções de desenvolvedor), armazenamento, bateria e consumo de dados móveis por app.
- **Painel da frota:** os relatórios chegam numa planilha via Apps Script, com fila local e reenvio automático no app. Em cima deles fiz um painel web com a frota em números, alertas por tipo e por contrato, a ficha de cada aparelho com histórico de 30 dias e exportação para CSV.

## Decisões que valeram a pena

Apagar arquivo no celular dos outros, à distância, precisa de muita trava:

- Nenhuma tarefa aceita caminho livre. As pastas são uma lista fechada no código.
- Toda tarefa que apaga tem modo de simulação, teto por execução e aborta sozinha quando o volume foge do normal. Um aparelho com a data errada acharia que todas as fotos são antigas.
- Só roda com bateria acima do mínimo, dentro da janela de horário e com o kill switch ligado. Tudo isso muda em campo por comando, sem gerar APK novo.
- Tarefas sensíveis exigem token.
- **Batimento:** se o aparelho passa uma semana sem mandar nada, ele manda um relatório por conta própria. Assim um aparelho que parou de reportar aparece no painel em vez de sumir em silêncio.
- A permissão de "acesso a todos os arquivos" é concedida pelo Knox Service Plugin, sem ninguém tocar no aparelho.
