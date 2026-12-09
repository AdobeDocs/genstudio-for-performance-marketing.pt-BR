---
title: Conectar uma conta de mídia paga
description: Conecte uma conta de mídia paga para ativar e monitorar seus anúncios e mídia com o Adobe GenStudio for Performance Marketing.
level: Intermediate
role: Admin, Developer
feature: Reporting and Insights, Delivery and Activation
exl-id: e699041e-b462-45b3-8c4c-4de0d52cf0e6
TQID: 'https://experienceleague.adobe.com/bRZULjpCSNLeF7gVMmP1Kzm2OiWhRZwQ-X-1Z-a7IpY'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: dd48f9df-f2e2-49fe-a918-332a8e240ffe
    internal-label: Channels
  - id: e61505eb-ae0c-4fa0-a6cc-9f95313d4431
    internal-label: Reporting and insights
  - id: ee346811-ac0a-4c8b-a4ad-0e52218e112c
    internal-label: Delivery and activation
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '333'
ht-degree: 0%
---
# Conectar uma conta de mídia paga

Uma _conta de mídia paga_ se refere a uma conta em uma plataforma de publicidade de terceiros, onde as empresas gerenciam e executam campanhas de publicidade pagas. Essas contas são usadas para promover produtos, serviços ou marcas por meio de canais pagos, como plataformas de mídia social e redes de exibição. Conectando uma conta de mídia paga à GenStudio for Performance Marketing, você pode simplificar a troca de dados, [monitorar o desempenho da campanha nos Insights](/help/user-guide/insights/overview.md) e [fornecer novos posicionamentos de anúncios com a opção Ativar](/help/user-guide/activation/overview.md).

Se o controle de acesso baseado em projeto estiver habilitado, verifique o [projeto ativo](/help/user-guide/work-with-projects.md) e a conta conectada pretendida. Contas conectadas podem ser atribuídas a um ou mais projetos ou disponibilizadas em [!DNL GenStudio for Performance Marketing]. Essas atribuições se aplicam ao Insights e à Ativação. Consulte [Atribuir uma conta conectada a projetos](/help/user-guide/work-with-projects.md#assign-a-connected-account-to-projects). Se a conta conectada esperada não estiver disponível, peça ao administrador para verificar o acesso.

## Assimilação de dados

Inicialmente, o GenStudio for Performance Marketing importa os seis meses mais recentes de dados históricos. Isso garante que você tenha insights relevantes para analisar tendências, avaliar o desempenho e tomar decisões informadas. O processo completo de assimilação de dados pode levar de um a cinco dias, dependendo do volume de dados na sua conta.

>[!BEGINSHADEBOX]

**Política de assimilação e retenção de dados**

O GenStudio for Performance Marketing retém os dados do canal por 13 meses. Essa política de retenção inclui os seis meses de dados assimilados durante a conexão inicial, garantindo análise e relatórios abrangentes de dados históricos.

>[!ENDSHADEBOX]


## Conexão com uma conta de mídia paga

1. Clique nas reticências **[!UICONTROL ... Mais]** na navegação inferior esquerda.

1. **[!UICONTROL Configurações]** do Select com o ícone de engrenagem.

1. Em _[!UICONTROL Configurações]_, escolha um tipo de conector na seção _[!UICONTROL Conectores de dados]_ e clique em **[!UICONTROL Conectar]**.

   Opcionalmente, se já existirem contas conectadas, você pode clicar em _contas conectadas_ para exibir uma lista de nomes, detalhes e status de contas.

1. Select o tipo de conector. Revise a página de orientação específica para o tipo de conector selecionado para pré-requisitos e para concluir as etapas de conexão:

   - [Google Campaign Manager 360](google-cm360.md)
   - [LinkedIn](linkedin-ads.md)
   - [Anúncios do Meta](meta-ads.md)
