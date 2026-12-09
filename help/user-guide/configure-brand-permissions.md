---
title: Configurar permissões de marca
description: Saiba mais sobre a atribuição de direitos para criadores e editores do GenStudio for Performance Marketing [!DNL Brand].
level: Intermediate
feature: Brand Personalization, Generative AI
exl-id: fc33ecd3-4403-4045-87af-012a0377226c
TQID: 'https://experienceleague.adobe.com/13RaDoLWSm8KjpzgsMkxAUOULez15KTUj6xF3QSb3vE'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: fee2c7a9-112e-463c-b451-44aaecaa6966
    internal-label: Brand personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 4%
---
# Atribuir [!DNL Brand] permissões

>[!IMPORTANT]
>
>Este procedimento e seu vídeo estão obsoletos para organizações com controle de acesso baseado em projeto. As etapas de configuração de permissões de marca separadas abaixo não são mais necessárias para esse modelo.

Com o controle de acesso baseado em projetos no [!DNL GenStudio for Performance Marketing], os Gerentes de Sistema podem criar e publicar diretrizes de marca em qualquer projeto que possam acessar. Os usuários podem ver marcas publicadas nos projetos para os quais são convidados.

Use [Funções e permissões de usuário](user-roles.md#project-access), [Trabalhar com projetos](work-with-projects.md) e [Marcas](guidelines/brands.md) para obter orientação baseada em projetos. Para obter a transição de uma organização existente, consulte [Migrar para o controle de acesso baseado em projeto](migrate-project-access-control.md).

As etapas restantes descrevem a configuração herdada antes do controle de acesso baseado em projeto. Não os use para uma organização ativada. Se sua organização não fez a transição, confirme a configuração aplicável com a equipe de conta da Adobe.

Adicionar usuários e grupos de usuários é uma tarefa básica comum a todos os produtos da Adobe com direitos gerenciados pela Admin Console. Consulte [Usuários do Adobe Admin Console](https://helpx.adobe.com/br/enterprise/using/users.html) no _Guia de administração de empresas e equipes_ para obter uma visão geral do gerenciamento de usuários e dos procedimentos para adicionar usuários e grupos de usuários.

O vídeo obsoleto não está mais incorporado aqui. Em vez disso, use a orientação vinculada baseada em projeto.

## Etapa 1: Criar um grupo de usuários

**Para criar um grupo de usuários**:

1. Faça logon na Admin Console e navegue até **[!UICONTROL Usuários]** > **[!UICONTROL Grupos de Usuários]**.

1. Clique em **[!UICONTROL Novo Grupo de Usuários]**. O pop-up _Criar um novo grupo de usuários_ é aberto.

1. Adicione um nome informativo do grupo de usuários ao campo **[!UICONTROL Nome do grupo de usuários]** para identificar a finalidade do novo grupo. Por exemplo, &quot;Gerentes de marca&quot;.

1. Opcionalmente, adicione uma descrição do grupo e sua finalidade.

1. Clique em **[!UICONTROL Salvar]**. O Admin Console abre o pop-up _Novo grupo_, com o nome do grupo recém-criado.

Consulte [Gerenciar grupos de usuários](https://helpx.adobe.com/br/enterprise/using/user-groups.html) no _Guia de administração de empresas e equipes_.

## Etapa 2: atribuir um perfil do GenStudio System Manager ao grupo de usuários

Depois de criar um novo grupo de usuários e adicionar usuários, você pode atribuir o perfil do **Adobe GenStudio system manager** a esse grupo. O direito associado ao perfil atribuído fornece a todos os usuários neste grupo permissões do GenStudio [!DNL Brands] (criar, atualizar e excluir marcas).

**Para atribuir um perfil ao grupo de usuários**:

1. Navegue até o grupo de usuários recém-criado e clique na guia _Perfis de produto atribuídos_.

1. Na guia _Perfis de produto atribuídos_, clique em **[!UICONTROL Atribuir perfil]**. A janela pop-up _Atribuir produtos e perfis_ é aberta.

1. Select `Adobe GenStudio` da lista _produtos Select_.

1. Clique em **[!UICONTROL Aplicar]**. O pop-up _perfis de produto do Select_ é aberto, exibindo os perfis de produto associados ao Adobe GenStudio.

1. Selecione `Adobe GenStudio system manager`.

1. Clique em **[!UICONTROL Aplicar]**. O pop-up _Atribuir produtos e perfis_ é aberto, exibindo o perfil de produto do grupo de usuários recém-criado.

1. Clique em **[!UICONTROL Salvar]**.

Consulte [Atribuir perfis de produto a grupos de usuários](https://helpx.adobe.com/br/enterprise/using/user-groups.html) no _Guia de administração de empresas e equipes_.

## Etapa 3: adicionar usuários ao grupo de usuários

Para atribuir aos usuários a permissão para criar, editar e publicar [!DNL Brands], adicione-os ao grupo de usuários recém-criado.

>[!NOTE]
>
>Você deve adicionar pelo menos um usuário a este grupo de usuários antes de adicionar o grupo ao seu projeto.

**Para adicionar usuários ao grupo de usuários**:

1. No _Admin Console_, navegue até **[!UICONTROL Usuários]** > **[!UICONTROL Grupos de Usuários]**.

1. Select o nome do grupo de usuários criado anteriormente. A janela pop-up _Adicionar usuários a este grupo de usuários_ é aberta.

1. Adicione um usuário novo ou existente por nome de usuário ou endereço de email. Ao inserir um nome ou endereço de email para um usuário existente, esse campo é preenchido automaticamente com nomes correspondentes para usuários conhecidos que pertencem a esta Organização IMS. Saiba mais sobre como gerenciar grupos de usuários em [Gerenciar grupos de usuários](https://helpx.adobe.com/br/enterprise/using/user-groups.html) no _Guia de administração de empresas e equipes_.

Os usuários recebem as permissões de criação, edição e publicação do [!DNL Brand] dos gerenciadores de sistema do Adobe GenStudio quando adicionados ao grupo. Os usuários também recebem um convite automatizado por email para editar o projeto [!DNL Brands] do Adobe GenStudio for Performance Marketing.

## Etapa 4: Criar um projeto [!DNL Brands]

Um _projeto_ fornece um local de armazenamento onde usuários selecionados podem salvar ativos — neste caso, [!DNL Brands] ativos.

**Para criar um projeto [!DNL Brands] a partir da _guia Armazenamento_**:

1. Navegue até a guia _Armazenamento_ na Admin Console.

1. Clique em **[!UICONTROL Projetos]** na navegação lateral. A guia _Projetos_ é aberta.

1. Clique em **[!UICONTROL Criar projeto]**. O pop-up _Novo projeto_ é aberto.

1. Digite `Adobe GenStudio Brands` no campo de nome do projeto. Digite este nome de projeto exatamente como exibido aqui. Não inclua espaços extras nem altere a caixa da letra.

1. Clique em **[!UICONTROL Create]**. A janela pop-up _Convidar para projeto_ é aberta.

Consulte [Gerenciar projetos](https://helpx.adobe.com/br/enterprise/using/projects-in-business-storage.html) no _Guia de administração de empresas e equipes_.

## Etapa 5: Convidar grupo de usuários para projeto

Agora você está pronto para adicionar o grupo de usuários que acabou de criar ao projeto `Adobe GenStudio [!DNL Brands]`.

**Para convidar o grupo de usuários para o projeto recém-criado**:

1. No pop-up _Convidar para projeto_, adicione o grupo de usuários que você acabou de criar a este projeto.

1. Escolha a opção de permissões **Pode editar**.

1. Clique em **[!UICONTROL Convidar]**.
