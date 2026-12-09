---
title: Configurar permissões de marca
description: Saiba como configurar o acesso ao Editor do projeto e o perfil de produto do System Manager para que os usuários possam criar, editar e publicar marcas em seus projetos pretendidos.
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
source-git-commit: a0d4a8acdaa8d6af9530ef03e8121a92627ef831
workflow-type: tm+mt
source-wordcount: '776'
ht-degree: 3%
---
# Atribuir [!DNL Brand] permissões

Com o controle de acesso baseado em projeto no [!DNL GenStudio for Performance Marketing], um projeto pode conter uma ou mais marcas. Os usuários que atendem aos dois requisitos abaixo podem criar marcas em qualquer projeto para o qual são convidados como editores. Um projeto separado chamado `Adobe GenStudio Brands` não é necessário.

Para criar, editar e publicar marcas em um projeto, um usuário precisa de:

* Um convite para o projeto com a permissão de projeto **[!UICONTROL Editor]**.
* Associação a um grupo de usuários atribuída ao perfil de produto **[!UICONTROL Adobe GenStudio system manager]**.

O perfil do produto e a permissão do projeto atendem a diferentes objetivos. Atribuir o perfil de produto System Manager não substitui convidar o usuário ou seu grupo para o projeto pretendido como um Editor.

>[!NOTE]
>
>Esta orientação se aplica a organizações com controle de acesso baseado em projeto ativado. Se sua organização não fez a transição, confirme a configuração aplicável com a equipe de conta da Adobe.

Um administrador do sistema da Adobe gerencia grupos de usuários e perfis de produtos na [Adobe Admin Console](https://helpx.adobe.com/br/enterprise/using/admin-console.html#Overview). Use as etapas abaixo para preparar um grupo e conceder aos seus membros acesso ao projeto em que eles gerenciarão as marcas.

## Etapa 1: Criar um grupo de usuários

Use um grupo de usuários existente para os gerentes de marca ou crie um para as pessoas que precisam do mesmo perfil de produto e acesso ao projeto.

**Para criar um grupo de usuários**:

1. Faça logon na Admin Console e navegue até **[!UICONTROL Usuários]** > **[!UICONTROL Grupos de Usuários]**.

1. Clique em **[!UICONTROL Novo Grupo de Usuários]**. O pop-up _Criar um novo grupo de usuários_ é aberto.

1. Adicione um nome informativo do grupo de usuários ao campo **[!UICONTROL Nome do grupo de usuários]** para identificar a finalidade do novo grupo. Por exemplo, `Brand managers`.

1. Opcionalmente, adicione uma descrição do grupo e sua finalidade.

1. Clique em **[!UICONTROL Salvar]**. O Admin Console abre o pop-up _Novo grupo_, com o nome do grupo recém-criado.

Consulte [Gerenciar grupos de usuários](https://helpx.adobe.com/br/enterprise/using/user-groups.html) no _Guia de administração de empresas e equipes_.

## Etapa 2: atribuir o perfil de produto ao grupo de usuários {#step-2-assign-a-genstudio-system-manager-profile-to-the-user-group}

Atribua o perfil de produto **[!UICONTROL Adobe GenStudio system manager]** ao grupo de usuários. Os membros também precisam de acesso de Editor ao projeto pretendido antes de poderem criar, editar e publicar marcas no projeto.

**Para atribuir um perfil ao grupo de usuários**:

1. Navegue até o grupo de usuários e selecione a guia **[!UICONTROL Perfis de produto atribuídos]**.

1. Select **[!UICONTROL Atribuir perfil]**. A janela pop-up **[!UICONTROL Atribuir produtos e perfis]** é aberta.

1. Select **[!UICONTROL Adobe GenStudio]** da lista **[!UICONTROL produtos Select]**.

1. Selecione **[!UICONTROL Aplicar]**. O pop-up **[!UICONTROL perfis de produto do Select]** é aberto.

1. Select **[!UICONTROL gerenciador de sistemas Adobe GenStudio]**.

1. Selecione **[!UICONTROL Aplicar]**. O pop-up **[!UICONTROL Atribuir produtos e perfis]** mostra o perfil de produto selecionado.

1. Clique em **[!UICONTROL Salvar]**.

Consulte [Atribuir perfis de produto a grupos de usuários](https://helpx.adobe.com/br/enterprise/using/user-groups.html) no _Guia de administração de empresas e equipes_.

## Etapa 3: adicionar usuários ao grupo de usuários

Adicione os usuários que gerenciarão marcas ao grupo com o perfil de produto System Manager. A associação de grupo fornece o perfil do produto; o acesso ao projeto é configurado separadamente.

**Para adicionar usuários ao grupo de usuários**:

1. No _Admin Console_, navegue até **[!UICONTROL Usuários]** > **[!UICONTROL Grupos de Usuários]**.

1. Select o nome do grupo de usuários. A janela pop-up _Adicionar usuários a este grupo de usuários_ é aberta.

1. Adicione um usuário novo ou existente por nome de usuário ou endereço de email. Ao inserir um nome ou endereço de email para um usuário existente, esse campo é preenchido automaticamente com nomes correspondentes para usuários conhecidos que pertencem a essa organização da Adobe. Saiba mais sobre como gerenciar grupos de usuários em [Gerenciar grupos de usuários](https://helpx.adobe.com/br/enterprise/using/user-groups.html) no _Guia de administração de empresas e equipes_.

Adicionar usuários ao grupo não substitui o convite de projeto na etapa 5.

## Etapa 4: Escolher o projeto {#step-4-create-a-brands-project}

Escolha o projeto que conterá as marcas. Use um projeto existente ou crie um projeto para o trabalho da sua equipe, se necessário. Não é necessário um nome de projeto específico.

Consulte [Gerenciar projetos](https://helpx.adobe.com/br/enterprise/using/projects-in-business-storage.html) no _Guia de administração de empresas e equipes_.

## Etapa 5: Convidar grupo de usuários para projeto

Convide o grupo com o perfil de produto System Manager para o projeto no qual seus membros criarão, editarão e publicarão marcas. Você também pode convidar membros de grupo individuais para o projeto como Editores.

**Para convidar o grupo de usuários para o projeto**:

1. Abra a caixa de diálogo **[!UICONTROL Convidar pessoas]** do projeto pretendido.

1. Adicione o grupo de usuários com o perfil de produto System Manager.

1. Select **[!UICONTROL Editor]** como permissão do projeto.

1. Select **[!UICONTROL Convidar como editor]**.

Confirme se os usuários pretendidos pertencem ao grupo e têm acesso de Editor ao projeto correto. Em seguida, eles podem selecionar esse projeto no [!DNL GenStudio for Performance Marketing] para criar, editar e publicar marcas.

Consulte [Trabalhar com projetos](work-with-projects.md) para obter a seleção de projetos, [Marcas](guidelines/brands.md) para obter orientação sobre a marca e [Funções e permissões de usuário](user-roles.md#project-access) para obter a distinção entre funções de produto e acesso ao projeto.
