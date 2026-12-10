---
title: Funções e permissões de usuário do Adobe GenStudio for Performance Marketing
description: Saiba mais sobre as funções e permissões de usuário do GenStudio for Performance Marketing.
level: Beginner
feature: Generative AI, Guidelines
role: Admin
exl-id: 33ebcf9c-e5f8-4011-b449-5f73d151f221
TQID: https://experienceleague.adobe.com/H1MbYm5RniRbZBous-F4nBi-2h5RD1AG4IgydlP22-c
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: e3878dde-4b87-4290-9e81-ed7ee6eb83fe
    internal-label: Experiences
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 8%
---
# Funções e permissões do usuário

A criação e a implantação de campanhas de marketing modernas exigem a colaboração entre as partes interessadas com diferentes responsabilidades e conjuntos de habilidades. _Funções do usuário_ controlam o acesso das partes interessadas aos vários recursos da GenStudio for Performance Marketing. Sua função de usuário atribuída determina as tarefas que você pode executar usando essa plataforma. Um administrador de sistema do Adobe atribui você a uma função no perfil de produto do GenStudio no Adobe Admin Console. O email de boas-vindas identifica a função atribuída.

>[!NOTE]
>
>As descrições administrativas e as tabelas de permissões padrão nesta página descrevem as organizações sem controle de acesso baseado em projeto. Para organizações habilitadas, revise também o [Contexto e acesso do projeto](#project-access). Não use as descrições herdadas como um modelo de autorização completo com escopo de projeto.

>[!NOTE]
>
>Antes de qualquer usuário ser provisionado nessas funções, um administrador de sistema do Adobe deve ser designado no Adobe Admin Console para executar tarefas de configuração únicas. Essa função de administrador do Adobe opera somente no contexto do Adobe Admin Console. Ele não tem nenhuma função na interface da plataforma do GenStudio for Performance Marketing. Um administrador de sistema do Adobe que precise de direitos de gerente de sistema deve provisionar-se como um gerente de sistema do GenStudio no Adobe Admin Console. Consulte [Provisionar GenStudio for Performance Marketing](product-provisioning.md).

## Administrador de sistema da Adobe versus gerente de sistema da GenStudio

Esses títulos de função de usuário podem parecer semelhantes, mas identificam funções exclusivas que fornecem direitos em ambientes diferentes.

**Os administradores do sistema do Adobe** têm privilégios de usuário avançado no Adobe Admin Console e executam todas as tarefas de gerenciamento de usuários, como adicionar ou excluir usuários. Essa função de administrador do sistema não fornece privilégios no aplicativo do GenStudio for Performance Marketing, o que explica por que os administradores de sistema do Adobe não exigem uma licença para o GenStudio. Os administradores de sistema do Adobe geralmente usam o Admin Console para adicionar e excluir contas de usuário de implantações do GenStudio e atribuir ou remover direitos ou permissões de usuários individuais ou grupos de usuários.

Os **gerentes de sistema do GenStudio** são usuários avançados do GenStudio for Performance Marketing, mas não têm permissão para executar tarefas no Adobe Admin Console. Esta função de gerente de sistema requer uma licença de produto do GenStudio e corresponde a um Usuário Avançado na [Descrição do produto Adobe GenStudio for Performance Marketing](https://helpx.adobe.com/br/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html). Os gerentes de sistema da GenStudio têm direito total aos recursos do GenStudio for Performance Marketing, incluindo criação, exclusão, atualização e publicação do [!DNL Brands], [!DNL Persona] e [!DNL Product]. A [Descrição de Produto do Adobe GenStudio for Performance Marketing](https://helpx.adobe.com/br/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html) explica como as funções de usuário do GenStudio estão relacionadas às licenças de produto.

Consulte [Funções administrativas](https://helpx.adobe.com/br/enterprise/using/admin-roles.html#enterprise) no _Guia de administração de empresas e equipes_.

## Direitos

_Os direitos_ concedem permissão para executar tarefas específicas e acessar recursos protegidos. Os direitos, ou permissões, são definidos na função de usuário no perfil do produto e os usuários recebem esses direitos quando atribuídos a essa função.

>[!IMPORTANT]
>
>Não adicione novos perfis de produto, nem edite ou exclua perfis de produto existentes. Alterar os perfis de produto padrão pode interromper seriamente a implantação do GenStudio for Performance Marketing.

## Funções do usuário

Três tipos de funções de usuário do GenStudio for Performance Marketing oferecem suporte a essa diversidade de funções organizacionais. Os direitos são personalizados para cada um desses tipos de usuários e oferecem suporte às responsabilidades de cada usuário na organização de marketing. Esses três tipos de função de usuário são:

* **os editores do GenStudio** usam o [!DNL GenStudio for Performance Marketing] para criar ativos de campanha de marketing, solicitar revisão e aprovação de conteúdo e publicar rascunhos aprovados desse conteúdo. Em organizações com controle de acesso baseado em projeto, salvar um ativo em [!DNL Content] não o torna disponível para todos os usuários na organização. Editores são usuários avançados no [!DNL GenStudio for Performance Marketing].

* **Os colaboradores do GenStudio** são o maior número de usuários do GenStudio for Performance Marketing. Os colaboradores podem visualizar e aprovar o conteúdo e são uma parte essencial do fluxo de trabalho, garantindo que o conteúdo gerado corresponda às necessidades e padrões da sua organização. Os colaboradores do GenStudio são _usuários colaboradores_ no GenStudio for Performance Marketing.

* **os gerenciadores de sistemas do GenStudio** têm o mais amplo conjunto de direitos, ou permissões, da GenStudio for Performance Marketing. Os gerentes de sistema executam a tarefa essencial de integração de estabelecer as medidas de proteção fundamentais para a criação e implantação de ativos de campanha. Os gerentes de sistema implementam essas medidas de proteção fazendo upload das informações específicas da marca e da organização, como as [diretrizes da marca](./guidelines/overview.md). Os gerentes de sistema têm permissão para criar e publicar [!DNL Brands], mas não têm privilégios de administração de usuário. Os gerentes de sistema da GenStudio são usuários avançados no GenStudio for Performance Marketing.

### editores do GenStudio

_Editores_ ou criadores de conteúdo, usam as diretrizes da marca e os recursos de campanha para criar ativos e experiências de marketing. A função do produto não concede permissões de criação ou publicação de marca. O [!DNL GenStudio for Performance Marketing] oferece suporte à criação rápida de centenas de conteúdo. Esses usuários podem gerar fragmentos de conteúdo ou experiências inteiras que orquestram conteúdo aprovado para campanhas de marketing específicas.

Os editores interagem com as tecnologias de IA gerativa da GenStudio for Performance Marketing por meio de _prompts_. A gaveta de prompts na Tela fornece ferramentas para colocar prompts no contexto das diretrizes de uma campanha específica. Como resultado, a qualidade e o sucesso do conteúdo gerado dependem parcialmente da qualidade das diretrizes de marca que sua organização carregou e da especificidade do seu prompt. Consulte [Gravar prompts efetivos](effective-prompts.md).

A tabela a seguir exibe as permissões padrão do editor:

| Recurso | Criar | Atualização | Excluir | Exibir |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | não | não | não | sim |
| [!DNL Campaigns] | sim | sim | sim | sim |
| [!DNL Content] | sim | sim | sim | sim |
| [!DNL Create] | sim | sim | sim | sim |
| [!DNL Insights] | pode configurar apenas conectores |    |     | sim |
| [!DNL Personas] | sim | sim | sim | sim |
| [!DNL Products] | sim | sim | sim | sim |
| [!DNL Reviews and approvals] | sim | sim | sim | sim |
| [!DNL Templates] | não | não | não | sim |

Em organizações sem controle de acesso baseado em projeto, os gerentes de sistema da GenStudio podem dar permissão aos editores para editar e excluir um [!DNL Brand].

### Colaboradores da GenStudio

_Os colaboradores_ podem exibir ativos na GenStudio for Performance Marketing, mas não podem criar, editar nem excluir esses ativos. Por exemplo, os colaboradores veem uma mensagem &quot;*Você não tem acesso a este conteúdo*&quot; quando tentam acessar [[!DNL Create]](/help/user-guide/create/overview.md).

Os colaboradores incluem participantes essenciais para o sucesso do processo de revisão e aprovação do conteúdo, mas que não precisam criar ou editar diretamente o conteúdo. Juristas e gerentes de criativos são exemplos de colaboradores potenciais. Os colaboradores da GenStudio for Performance Marketing podem ter permissão para criar e exibir ativos em outros produtos da Creative Cloud.

A tabela a seguir exibe as permissões padrão do colaborador:

| Recurso | Criar | Atualização | Excluir | Exibir |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | não | não | não | sim |
| [!DNL Campaigns] | sim | sim | sim | sim |
| [!DNL Content] | não | não | não | sim |
| [!DNL Create] | não | não | não | sim |
| [!DNL Insights] | não | não | não | sim |
| [!DNL Personas] | sim | sim | sim | sim |
| [!DNL Products] | sim | sim | sim | sim |
| [!DNL Reviews and approvals] | não | não | não | sim |
| [!DNL Templates] | não | não | não | sim |

### Gerenciadores de sistema da GenStudio

_os gerenciadores de sistemas do GenStudio_ têm o conjunto de permissões mais avançado da GenStudio for Performance Marketing. Esses usuários avançados executam a tarefa essencial de integração, que é estabelecer as medidas de proteção fundamentais para a criação e a implantação dos ativos de campanha. Os gerentes de sistema implementam essas medidas de proteção fazendo upload das informações específicas da marca e da organização, como as [diretrizes da marca](./guidelines/overview.md). Os gerentes de sistema têm permissão para criar e publicar [!DNL Brands], mas não têm privilégios de administração de usuário.

A tabela a seguir exibe as permissões padrão do gerenciador de sistemas:

| Recurso | Criar | Atualização | Excluir | Exibir |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | sim | sim | sim | sim |
| [!DNL Campaigns] | sim | sim | sim | sim |
| [!DNL Content] | sim | sim | sim | sim |
| [!DNL Insights] | sim | sim | sim | sim |
| [!DNL Personas] | sim | sim | sim | sim |
| [!DNL Products] | sim | sim | sim | sim |
| [!DNL Reviews and approvals] | sim | sim | sim | sim |
| [!DNL Templates] | sim | sim | sim | sim |

Os gerentes de sistema também podem fazer upload de modelos.

Consulte [Introdução ao Adobe GenStudio for Performance Marketing](get-started.md) para obter uma visão geral das tarefas de configuração preliminares.

## Contexto e acesso do projeto {#project-access}

Para organizações com controle de acesso baseado em projeto ativado, diferencie a função do produto do acesso a um projeto ou a um item específico. A função do produto descreve os recursos do produto; o acesso ao projeto e ao item fornece o contexto para o trabalho que você pode executar. Não use as tabelas padrão acima como uma descrição completa das permissões no escopo do projeto.

Analise esses conceitos de acesso distintos com o administrador:

| Conceito | O que verificar |
| --- | --- |
| Direitos do produto | Se o usuário tem acesso a [!DNL GenStudio for Performance Marketing]. |
| Função do produto | A função de Gerente de Sistema, Editor ou Colaborador do usuário. |
| Acesso e função do projeto | Os projetos que o usuário pode acessar e as permissões desejadas em cada projeto. |
| Acesso ao item | Acesso ao recurso específico necessário para a tarefa. |

Os gerentes de sistema podem criar e publicar diretrizes de marca em qualquer projeto que possam acessar. Os usuários podem ver marcas publicadas nos projetos para os quais são convidados. Isso não torna as marcas disponíveis para usuários fora desses projetos.

Se um projeto, item ou tarefa não estiver disponível, peça ao administrador para verificar o acesso aplicável. Consulte [Trabalhar com projetos](work-with-projects.md) para obter orientação diária e [Migrar para o controle de acesso baseado em projeto](migrate-project-access-control.md) para preparação de administrador.
