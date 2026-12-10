---
title: Provisionar Adobe GenStudio for Performance Marketing
description: Saiba mais sobre o provisionamento do produto GenStudio for Performance Marketing.
level: Beginner
feature: Generative AI
role: Admin
exl-id: 7a9f8de1-79e7-455c-ae0f-e7646febc483
TQID: https://experienceleague.adobe.com/cAOdJx0J4GtlITBp0dd-gJqDwM55ynoZNfN2eYWd5SI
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '595'
ht-degree: 1%
---
# Provisionar Adobe GenStudio for Performance Marketing

Um administrador de sistema do Adobe executa tarefas de provisionamento iniciais no [Adobe Admin Console](https://helpx.adobe.com/br/enterprise/using/admin-console.html#Overview). No Admin Console, um administrador de sistema do Adobe pode acessar o perfil de produto do GenStudio e atribuir licenças de produto disponíveis aos usuários.

>[!NOTE]
>
>Somente os administradores de sistema do Adobe podem implementar tarefas de ativação que exigem acesso ao Adobe Admin Console.

>[!IMPORTANT]
>
>Não adicione novos perfis de produto, nem edite ou exclua perfis de produto existentes. Alterar os perfis de produto padrão pode interromper seriamente a implantação do GenStudio for Performance Marketing.

## Etapa 1: acessar o perfil de produto no Adobe Admin Console

Na Admin Console, o perfil de produto define regras e perfis de usuário exclusivos para a criação e o gerenciamento de marcas e campanhas no GenStudio for Performance Marketing.

**Para acessar o perfil de produto do GenStudio**

1. Clique no link **Introdução** no email de boas-vindas para navegar até a [Adobe Admin Console](https://helpx.adobe.com/br/enterprise/using/admin-console.html#Overview).

1. Faça logon na Admin Console usando sua Adobe ID.

   Depois de fazer logon, você verá a guia _Visão geral_ do Adobe Admin Console.

1. Navegue até a guia _Produtos_. Essa guia exibe todos os produtos da Adobe que sua organização adquiriu.

1. Select **[!UICONTROL GenStudio]** da lista de produtos. O Console do exibe o perfil de produto do GenStudio, que exibe informações importantes sobre as licenças de produto que sua organização adquiriu. Também fornece opções para gerenciar essas licenças.

Agora você está pronto para atribuir licenças a usuários (provisionar) do GenStudio for Performance Marketing. Se você fez logon na organização errada, alterne para a organização correta antes de tentar atribuir direitos aos usuários. Para alterar a organização, clique no nome dela no canto superior direito e escolha a organização **GenStudio**.

## Etapa 2: Provisionar usuários

O provisionamento de usuários no Admin Console é o processo de atribuição de licenças de produto a usuários. Esses usuários devem pertencer à organização IMS especificada no perfil do produto. Você pode provisionar usuários para sua organização da GenStudio for Performance Marketing da mesma maneira que provisiona usuários para outros produtos da Adobe. Você pode adicionar usuários manualmente ou importar usuários em massa.

>[!TIP]
>
>Atribua a si mesmo os direitos de gerente de sistema da GenStudio para executar tarefas de gerenciamento de sistema na GenStudio for Performance Marketing.

**Pré-requisitos**:

Prepare-se para o provisionamento identificando primeiro as informações básicas:

* Nome e sobrenome
* Endereço de email corporativo
* Tipo de direitos para atribuir usuários

Consulte [Funções e permissões de usuário](user-roles.md) para obter orientação sobre como atribuir funções de usuário do GenStudio for Performance Marketing.

Você pode adicionar usuários individualmente ou importar informações de conta de vários usuários:

* [Gerenciar usuário individualmente](https://helpx.adobe.com/br/enterprise/using/manage-users-individually.html#add-users)

* [Gerenciar o upload de vários usuários/CSV em massa](https://helpx.adobe.com/br/enterprise/using/bulk-upload-users.html)

Depois de integrar os usuários à GenStudio for Performance Marketing da sua organização, um gerente de sistema da GenStudio poderá [configurar as diretrizes de marca e mídia da sua organização](get-started.md).

## Controle de acesso baseado em projeto

Para organizações em transição para o controle de acesso baseado em projetos, coordene a configuração do projeto e as verificações de acesso com a equipe de conta da Adobe. O provisionamento de produtos é apenas uma parte da preparação de sua organização para o trabalho baseado em projetos.

Consulte [Migrar para o controle de acesso baseado em projeto](migrate-project-access-control.md) para preparação de administrador e [Trabalhar com projetos](work-with-projects.md) para seleção diária de projetos. Continue a usar os perfis de produto padrão descritos acima.

Ao revisar um grupo de usuários na Admin Console, use os **[!UICONTROL Perfis de produto atribuídos]** para verificar sua atribuição de perfil. Este exemplo mostra um perfil de produto de Colaboradores atribuído ao grupo de Colaboradores do Projeto A. Um nome de grupo não substitui a verificação de suas atribuições reais.

![Guia Perfis de produto atribuídos para Colaboradores do Projeto A mostrando o perfil de colaboradores da Adobe GenStudio](/help/assets/project-access-group-product-profile.png){width="700" zoomable="yes"}
