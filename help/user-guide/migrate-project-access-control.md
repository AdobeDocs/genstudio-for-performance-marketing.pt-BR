---
title: Migrar para o Controle de Acesso Baseado em Projeto
description: Saiba como os administradores preparam o acesso ao projeto, coordenam a transição com o Adobe, analisam as dependências de recursos e validam o acesso após a migração.
level: Intermediate
role: Admin
feature: Content Management
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '1512'
ht-degree: 0%
---
# Migrar para controle de acesso baseado em projeto

O controle de acesso baseado em projetos organiza o trabalho em [!DNL GenStudio for Performance Marketing] em torno dos projetos que os usuários podem acessar. Para uma organização existente, planeje a transição inicial e qualquer reorganização posterior do conteúdo.

>[!NOTE]
>
>Coordene a ativação e a abordagem de migração com a equipe de conta da Adobe. Este guia se aplica às organizações existentes que estão fazendo a transição para o controle de acesso baseado em projetos, não a todas as novas implantações.

Para seleção diária de projetos, atribuição de rascunho e orientação do [!DNL Insights], consulte [Trabalhar com projetos](work-with-projects.md). Para obter acesso ao produto em uma nova implantação, comece com [Provisionamento de produto](product-provisioning.md).

## Responsabilidades de configuração e migração iniciais {#bootstrap-and-migration-responsibilities}

A transição tem duas partes com proprietários diferentes:

| Fase | Proprietário | Finalidade |
| --- | --- | --- |
| Configuração inicial | Adobe, em coordenação com seus administradores | Estabeleça o Projeto padrão e o acesso inicial para uma organização existente antes de ativar o controle de acesso baseado em projeto. |
| Reorganização | Seus administradores e proprietários de recursos, com a orientação da Adobe conforme necessário | Estabeleça a estrutura do projeto pretendido, conceda acesso e reorganize os recursos compatíveis após verificar as dependências. |

O projeto padrão é um contexto de trabalho inicial, não um requisito para mover todos os objetos imediatamente. Não há prazo para esvaziá-lo. Você pode manter o trabalho lá e renomeá-lo para atender às necessidades da sua organização.

Não presuma que todos os tipos de objetos são movidos fisicamente durante a configuração inicial. Confirme o tratamento dos recursos de sua organização com o Adobe e valide o acesso após a ativação.

A lista de projetos do Admin Console ajuda a revisar projetos existentes junto com a estrutura de destino. Este exemplo inclui um projeto padrão e projetos de equipe separados. Os nomes mostrados são exemplos, não nomes obrigatórios; o projeto de Marcas herdadas não é um requisito de configuração.

![Lista de projetos do Admin Console mostrando o Padrão do GenStudio, Projeto A e Projeto B](/help/assets/project-access-admin-console-projects.png){width="700" zoomable="yes"}

## Preparar sua organização

Antes da ativação, identifique as pessoas, os recursos e os limites de acesso envolvidos.

Escolha projetos em torno das equipes e trabalhos que precisam de acesso separado. Um projeto pode conter trabalho para um cliente, unidade de negócios, marca ou região. Planeje a associação ao projeto separadamente das marcas e outros recursos que as pessoas usam.

1. Confirme os identificadores de organização da Adobe no escopo com a equipe de conta da Adobe.
1. Nomeie o administrador do sistema da Adobe e o Gerenciador do Sistema do [!DNL GenStudio for Performance Marketing] que coordenará a transição.
1. Defina a estrutura do projeto de destino, como projetos por marca, cliente ou região.
1. Liste os usuários e grupos que precisam de cada projeto, incluindo parceiros externos.
1. Faça o inventário de marcas, produtos, perfis, campanhas, ativos, experiências, modelos, rascunhos e conexões de mídia paga existentes.
1. Identifique dependências entre esses recursos e atribua proprietários para verificá-las.
1. Concordar com a janela de ativação e a abordagem de validação com a Adobe.

Inclua um administrador do Workfront quando sua organização usar o Workfront Planning. Caso contrário, peça à sua equipe de conta da Adobe para confirmar a configuração aplicável e a abordagem de migração antes de reestruturar os recursos de planejamento.

## Planejar o acesso ao produto e a associação ao projeto

Revise o provisionamento de produtos e a associação a projetos ao planejar o trabalho baseado em projetos. Registre a função do produto e o acesso ao projeto destinados a cada usuário.

Planejar grupos de usuários para pessoas com as mesmas necessidades de acesso. Analise os perfis de produtos e projetos pretendidos com o administrador, incluindo atribuições diretas de usuários e associações de grupo. Confirme a configuração com suporte para a implantação antes de alterar o acesso.

Prepare um mapeamento de grupos de usuários, perfis de produtos, projetos e tarefas pretendidas. Inclua um usuário representativo para cada padrão de acesso. Não deduza que uma função de projeto sozinha habilita cada recurso de produto.

Os gerentes de sistema podem criar e publicar diretrizes de marca em qualquer projeto que possam acessar. Os usuários podem navegar pelas marcas publicadas nos projetos para os quais são convidados. A navegação entre projetos não adiciona automaticamente uma referência de marca ao projeto atual.

Consulte [Provisionamento de produto](product-provisioning.md), [Funções e permissões de usuário](user-roles.md) e [Gerenciar projetos no armazenamento comercial](https://helpx.adobe.com/br/enterprise/using/projects-in-business-storage.html) para as tarefas de administração correspondentes.

Na caixa de diálogo **[!UICONTROL Convidar pessoas]**, verifique o grupo selecionado e a função do projeto antes de enviar um convite. Os exemplos a seguir mostram um convite do Editor e um convite do Comentarista.

![Caixa de diálogo Convidar pessoas com os Editores do Projeto A selecionados e o botão Convidar como editor](/help/assets/project-access-invite-editor-group.png){width="600" zoomable="yes"}

![Caixa de diálogo Convidar pessoas com Colaboradores do Projeto A selecionados e o botão Convidar como comentarista](/help/assets/project-access-invite-commenter-group.png){width="600" zoomable="yes"}

Estes exemplos ilustram os convites para projetos, não uma matriz completa de permissão de produto. Confirme o perfil de produto pretendido e o acesso ao projeto separadamente com o administrador.

## Ativação de coordenadas

Concorde com o escopo de configuração inicial liderado pela Adobe antes de alterar a organização existente.

1. Revise os usuários, grupos, perfis de produtos e inventário de recursos existentes com o Adobe.
1. Confirme o acesso e a propriedade planejados do Projeto padrão.
1. Breve usuários sobre a seleção de projetos e o tratamento de rascunhos existentes: os rascunhos na tela do Adobe Express são mantidos, mas os rascunhos de experiências criadas com modelos do HTML não são.
1. Depois que a Adobe confirmar a ativação, verifique os usuários representativos e os workflows antes de iniciar uma reorganização mais ampla.

Não trate o acesso bem-sucedido do administrador como uma prova de que os usuários comuns têm as permissões corretas. Teste com usuários representativos que não têm funções administrativas.

## Revisar recursos antes de reorganizar

Recursos diferentes têm requisitos diferentes de armazenamento e dependência. Confirme a operação com suporte e as permissões necessárias para cada tipo de objeto antes de movê-lo.

| Recurso | Preparação e controlos |
| --- | --- |
| Usuários e grupos | Estabeleça acesso ao projeto de destino antes de reorganizar os recursos. Revise quem deve manter o acesso ao projeto padrão. |
| Marcas | Identifique os projetos e usuários que precisam de cada marca publicada. Use [Adicionar referência](work-with-projects.md#share-a-brand-with-the-current-project) do projeto de destino para compartilhar uma marca acessível sem movê-la. Verifique os rascunhos e as experiências dependentes antes de alterar o local ou as referências da marca. |
| Produtos, perfis, campanhas e esquemas | Para implantações do Workfront Planning, coordene o espaço de trabalho e registre a reestruturação com o administrador do Workfront e o Adobe. Não suponha que uma movimentação de conteúdo também migre registros de planejamento vinculados. |
| Assets e experiências | Verifique o acesso ao projeto de destino e os recursos de marca e planejamento necessários. Verifique o conteúdo e seus metadados após qualquer movimentação suportada. |
| Modelos | Verifique a disponibilidade no fluxo de trabalho de criação desejado. Não presuma que mover uma experiência também move seu modelo ou altera o compartilhamento de modelo. |
| Rascunhos | Os rascunhos existentes na tela do Adobe Express são mantidos por meio da migração de armazenamento e podem exigir a atribuição de projetos. Rascunhos existentes de experiências criadas com modelos do HTML não são mantidos e não estão mais disponíveis após a migração do armazenamento. |
| Contas conectadas | Verifique as contas conectadas atribuídas ao projeto ou disponíveis em [!DNL GenStudio for Performance Marketing]. [As atribuições de conta conectadas](work-with-projects.md#connected-accounts-across-projects) se aplicam ao Insights e ao Ativate. Não presuma que a movimentação de conteúdo transfere o acesso à conta conectada ou o histórico de relatórios. |

### Verificar uma movimentação proposta

Antes de mover uma marca ou conteúdo, registre o local atual e o destino pretendido. Confirme o método compatível com seu administrador ou equipe de conta da Adobe.

Verifique se:

* O projeto de destino existe e os usuários e grupos desejados podem acessá-lo.
* A pessoa que executa a operação tem as permissões necessárias para esse tipo de objeto.
* As marcas, os modelos, os produtos, os perfis e os registros de campanha necessários estão disponíveis para os usuários pretendidos.
* Os proprietários identificaram rascunhos e experiências dependentes.
* Os efeitos da operação compatível no compartilhamento, referências, metadados e carimbos de data e hora são entendidos.
* Você concordou com uma abordagem de recuperação antes de alterar recursos importantes.

Comece com um conjunto pequeno e representativo e valide-o antes de continuar. Não suponha que uma movimentação em massa seja compatível com todos os tipos de objeto, preserve todas as dependências ou sempre possa ser revertida. Uma campanha e seus recursos relacionados não são necessariamente uma única unidade móvel.

### Ajudar os usuários com os rascunhos existentes

Informe aos proprietários dos rascunhos retidos na tela do Adobe Express qual projeto escolher para cada equipe ou campanha. Se um rascunho retido aparecer como **[!UICONTROL Não atribuído]** em **[!UICONTROL Recentes]**, seu proprietário deverá seguir [Atribuir um rascunho existente a um projeto](work-with-projects.md#assign-an-existing-draft-to-a-project).

Rascunhos existentes de experiências criadas com modelos do HTML não são mantidos e não estão mais disponíveis após a migração do armazenamento. O procedimento de afetação não se aplica a esses projetos.

Peça aos proprietários que verifiquem o projeto chamado na caixa de diálogo de atribuição antes de confirmar. Coordenar quaisquer alterações na disponibilidade da marca com os proprietários dos rascunhos em andamento.

## Validar o acesso e os workflows

Valide a configuração inicial liderada pela Adobe e cada reorganização posterior liderada pelo cliente em relação ao design de acesso desejado.

1. Confirme se os usuários representativos podem fazer logon e ver os projetos necessários.
1. Verifique se os usuários não podem acessar projetos fora do escopo desejado.
1. Verifique se os usuários podem navegar pelas marcas publicadas nos projetos para os quais são convidados, sem expor marcas de projetos inacessíveis.
1. Verifique se as referências de marca necessárias foram adicionadas aos projetos de destino pretendidos.
1. Confirme se os usuários podem encontrar o conteúdo, os modelos e os recursos de planejamento esperados.
1. Teste a criação do conteúdo, abertura de um rascunho retido na tela do Adobe Express, solicitação de revisão e salvamento do conteúdo aprovado.
1. Teste uma ativação representativa e as exibições [!DNL Insights] de escopo de projeto disponíveis com contas conectadas atribuídas ao projeto ou disponíveis em [!DNL GenStudio for Performance Marketing].
1. Compare as contagens de recursos, os metadados, os links e o acesso ao inventário, quando aplicável.
1. Confirme se os recursos e usuários restantes no Projeto padrão são intencionais.

Marque as tarefas que os usuários devem ser capazes de executar e as tarefas que não devem ser capazes de executar. Registre problemas de acesso antes de estender a migração para mais equipes.

## Obter ajuda

Entre em contato com a equipe de conta da Adobe para esclarecer dúvidas sobre a configuração inicial, operações não suportadas ou recursos ausentes após a transição. Inclua o projeto, o tipo de recurso e o fluxo de trabalho afetados.

Os usuários que não puderem acessar um projeto necessário devem entrar em contato com o administrador da organização. Um administrador deve verificar o provisionamento do produto e a associação ao projeto antes de alterar ou recriar o conteúdo.
