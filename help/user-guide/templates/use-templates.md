---
title: Trabalhar com modelos
description: Descubra como usar modelos de maneira eficaz para simplificar seu processo criativo no Adobe GenStudio for Performance Marketing.
level: Intermediate
role: Developer
feature: Media Templates
exl-id: 7705bb79-19ca-4c16-8f8b-95bf8687e96d
TQID: 'https://experienceleague.adobe.com/kXXSni5VZMFH615A-Re1-QjLooEyfXcMwVBwXnxp58s'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: e65b668e-f73f-400b-be97-cb6a0ed5e208
    internal-label: Media templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1696'
ht-degree: 1%
---
# Trabalhar com modelos

Se o controle de acesso baseado em projeto estiver habilitado, [selecione seu projeto](/help/user-guide/work-with-projects.md) e verifique se o modelo necessário está disponível antes de criar uma experiência. Não presuma que um modelo compartilhado é de propriedade do projeto ativo ou que a alternância de projetos altera seu compartilhamento.

O GenStudio for Performance Marketing permite que os criadores de conteúdo produzam conteúdo de marketing consistente na marca rapidamente usando _modelos_. Um modelo reduz significativamente o tempo e o esforço necessários para gerar novo conteúdo, fornecendo um ponto de partida que inclui layouts pré-configurados e elementos de design. Para começar, carregue um modelo personalizado em [!DNL Content] ou use um modelo inicial em [!DNL Create]. Os [modelos iniciais](/help/user-guide/templates/starter-templates.md) fornecem uma maneira rápida de começar com um design padrão, enquanto um modelo personalizado permite que você use seus designs e seu layout exclusivos.

Embora o GenStudio for Performance Marketing não ofereça suporte à criação direta de modelos no aplicativo, você pode facilmente projetar e preparar modelos usando ferramentas de design populares, como o Adobe InDesign, o Illustrator ou o Express. Depois que o design for concluído, você poderá adaptá-lo para uso no GenStudio for Performance Marketing. Comece a usar modelos seguindo estas etapas:

1. **Criar seu Modelo**: use sua ferramenta de design preferencial para criar o layout visual do seu [modelo com elementos](#template-elements), como um pré-cabeçalho, título, corpo, CTA, imagens e rodapé.

2. **Codifique seu modelo**: converta seu design em HTML e CSS em linha para garantir que ele seja limpo e responsivo em vários dispositivos. Considere as [diretrizes de acessibilidade](accessibility-for-templates.md) para ajudar a atingir o público-alvo máximo desejado.

3. **Preparar para o GenStudio for Performance Marketing**: adapte seu modelo do HTML usando a linguagem de modelo Handlebars. Insira espaços reservados para indicar onde o GenStudio for Performance Marketing deve gerar conteúdo dinamicamente. Veja como [Personalizar um modelo](customize-template.md) para o GenStudio for Performance Marketing.

Seguindo essas etapas, você pode criar modelos profissionais e eficazes que estejam prontos para uso no GenStudio for Performance Marketing, permitindo que você produza conteúdo sobre a marca de forma rápida e eficiente.

## Elementos do modelo

Um modelo é um conjunto de instruções definidas com o HTML e o CSS em linha que podem ser usadas para produzir uma experiência de email, anúncio social ou anúncio de exibição. Os elementos do modelo fornecem a estrutura para a criação de conteúdo.

Veja a seguir uma lista dos elementos usados em templates e alguns detalhes sobre suas características:

| **Elemento** | **Canal** | **Descrição** |
|----------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Pré-cabeçalho** | Email | Uma linha de assunto secundária em um email, normalmente entre 40 e 50 caracteres, que melhora a linha de assunto principal. Ele fica visível na caixa de entrada ao lado do assunto antes que o email seja aberto. |
| **Cabeçalho** | Email | A seção superior do email que o recipient vê ao abrir o email define o tom e fornece o contexto para o conteúdo incluído. |
| **Título** | Anúncio do Meta, Anúncios de banner e exibição, LinkedIn | O primeiro conteúdo que o recipient vê deve ser atraente para capturar interesse. |
| **Subtítulo** | Email, banner e anúncios gráficos | Um elemento de texto secundário compatível com o título. Normalmente, é conciso e projetado para complementar o título principal, chamando a atenção do leitor ainda mais para o conteúdo. |
| **Texto introdutório** | LinkedIn | A mensagem principal transmite a mensagem principal, semelhante à cópia do corpo. Pode usar até 150 caracteres, incluindo espaços, no máximo quatro emojis e pontuação. |
| **Corpo** | Email, anúncio do Meta, Banner e Anúncios de exibição | O texto principal do anúncio transmite a mensagem principal. Deve ser envolvente, informativo e persuasivo para incentivar a ação desejada do público. |
| **CTA** | Email, anúncio do Meta, Anúncios de banner e exibição, LinkedIn | Um botão do call-to-action usa uma frase e um link para incentivar o recipient a realizar uma ação específica, como clicar em um link ou fazer uma compra. |
| **Imagens** | Email, anúncio do Meta, Anúncios de banner e exibição, LinkedIn | Aprimorar o apelo visual, dividir o texto e dar suporte à mensagem. As imagens devem ser de alta qualidade e atraentes. |
| **Rodapé** | Email | A seção inferior do email contém conteúdo adicional, como detalhes de contato, links de redes sociais, avisos de isenção de responsabilidade e opções de cancelamento de inscrição. |
| **Sobreposição de Texto** | anúncio do Meta | Texto inserido em uma imagem para suportar e aprimorar o conteúdo do título e do corpo. |

>[!TIP]
>
>Consulte os [nomes de campo reconhecidos](customize-template.md#recognized-field-names) aceitos pelo GenStudio for Performance Marketing para modelos de cada tipo de Canal.

## Personalizar modelo

Você [personaliza seu modelo](customize-template.md) para uso no GenStudio for Performance Marketing inserindo espaços reservados para conteúdo, ou campos, que a IA geradora usa para inserir conteúdo. O GenStudio for Performance Marketing reconhece determinados campos, como o campo `body`, e segue as diretrizes de canal configuradas para a marca selecionada.

>[!TIP]
>
>Siga as [diretrizes de acessibilidade](accessibility-for-templates.md) e as [práticas recomendadas](/help/user-guide/templates/best-practices-for-templates.md) para que você possa alcançar mais de seu público-alvo e fornecer uma experiência ideal.

## Gerenciar modelos

A galeria _[!DNL Templates]_&#x200B;exibe seu inventário de modelos personalizados para gerar experiências no GenStudio for Performance Marketing.

### Pesquisar modelos

Cada exibição do [!DNL Content] fornece opções de filtro para restringir sua pesquisa pelo ativo, experiência ou modelo ideal. Há filtros baseados em [diretrizes](/help/user-guide/guidelines/overview.md), [palavras-chave](../content/asset-details.md#user-defined-metadata) e [categorias de atributo](/help/user-guide/insights/attributes.md#categories) para restringir os resultados da pesquisa.

Por exemplo, talvez você queira encontrar um modelo de um tipo de canal específico ou proporção criada por você:

- **[!UICONTROL Criado por]**: limita a lista _[!UICONTROL Modelos]_ para mostrar apenas os modelos criados por você ou por uma pessoa específica.
- **[!UICONTROL Taxa de Proporção]**: limita a lista _[!UICONTROL Modelos]_ para mostrar modelos criados para uma taxa de proporção específica.

Os programas a seguir filtram por tipo de canal, como email, Anúncios de exibição, Anúncios do Meta e Anúncios do LinkedIn.

![Lista de modelos de conteúdo](/help/assets/content-templates-filter.png "Pesquisar os modelos do LinkedIn"){width="650" zoomable="yes"}

O recurso de pesquisa de modelo está disponível durante [!UICONTROL Criar] ao selecionar um modelo para mídia própria ou paga. Se determinadas opções de filtro não estiverem visíveis, isso indicará que nenhum modelo no repositório corresponde aos critérios de metadados correspondentes. Verifique se os modelos estão marcados corretamente com metadados para torná-los detectáveis por meio desses filtros.

### Adicionar um modelo

Antes de carregar um modelo, verifique se ele está totalmente preparado e pronto para uso no GenStudio for Performance Marketing seguindo as orientações em [Personalizar modelos](customize-template.md).

**Para adicionar um modelo**:

1. Em _[!DNL Content]_, selecione a seção **[!UICONTROL Modelos do HTML]**&#x200B;na barra superior.

1. Clique em **[!UICONTROL + Adicionar modelo]**.

1. No painel _[!UICONTROL Adicionar modelo aprovado]_, escolha o tipo de modelo. Em seguida, procure o arquivo de modelo do HTML ou arraste o arquivo de modelo do HTML para o espaço. Clique em **[!UICONTROL Próximo]**.

   ![Tipos de modelo no painel](/help/assets/template-choose-type.png){width="500" zoomable="yes"}

1. No painel _[!UICONTROL Verificar campos detectados]_, examine os campos. Verifique se você está usando o modelo correto e se todos os detalhes estão conforme esperado.

   >[!TIP]
   >
   >Se os detalhes no modelo não estiverem corretos, clique em **[!UICONTROL Voltar]** e retorne à etapa anterior. Faça upload do arquivo de modelo corrigido. Ou use o [editor de código de modelo](/help/user-guide/templates/code-editor.md) para fazer correções simples.

1. Revise os campos detectados automaticamente. Na Visualização/Visualização de código em dois painéis, o painel esquerdo mostra uma visualização em tempo real do modelo com zonas detectadas destacadas por cores.A barra lateral direita mostra a lista de campos de todos os campos detectados com seu estado atual de slot. Os campos são marcados com a notação handlebars (por exemplo, `{{headline}}`, `{{body}}`, `{{image}}`) visível na guia Código.

   Exemplo de visualização para um modelo de email:

   ![Campos de visualização detectados](/help/assets/template-detected-fields.png){width="650" zoomable="yes"}

1. Se uma região não for detectada automaticamente, passe o mouse sobre ela no painel Visualização para ver o recurso **passar para a marca**. Clique em para atribuir uma tag handlebars e definir o estado correto do slot.

   ![Recurso de passar o mouse para a marca mostrando estados de slot para um campo de logotipo](/help/assets/template-slot-state.png){width="500" zoomable="yes"}

   >[!TIP]
   >
   > **Estados do slot**
   >
   > Para cada campo detectado, atribua o estado do slot apropriado:
   >
   > | **Estado do slot** | **Descrição** | **Usar para** |
   > |---|---|---|
   > | **Outros (editáveis)** | A IA gera conteúdo para este campo no tempo de execução ou permite a edição manual de um campo personalizado. | Manchetes, cópia do corpo, CTAs — em qualquer lugar que a variação de IA for desejada. Ou campos personalizados para edição manual ou trocas de fragmento de conteúdo. |
   > | **Fixo** | O campo não pode ser modificado pela IA ou por usuários. | Avisos de isenção de responsabilidade legais, notas de rodapé regulamentares e links para cancelamento de inscrição. |

1. Como alternativa, você pode editar manualmente o HTML na guia Código e clicar no botão **[!UICONTROL Detectar campos automaticamente]** para executar a detecção novamente e atualizar a lista de campos.

1. Clique em **[!UICONTROL Avançar]** quando estiver satisfeito com a visualização do modelo.

1. Em _[!UICONTROL Fornecer detalhes do modelo e carregar]_, nomeie o modelo e selecione um tipo de **[!UICONTROL Canal]**.

   O nome do modelo e o tipo de canal são obrigatórios. Os requisitos adicionais podem incluir:

   - **Meta**: requer taxa de proporção
   - **Banner e Anúncio de exibição**: dimensões obrigatórias

1. Adicione quantos detalhes forem possíveis para melhorar a identificação do modelo em pesquisas e filtragem.

1. Clique em **[!UICONTROL Concluído]**.

### Atualizar modelo

Os modelos podem incluir arquivos estáticos, como ícones ou logotipos. [O conteúdo estático](/help/user-guide/templates/customize-template.md#static-content) não é armazenado após a criação da visualização do modelo. O GenStudio for Performance Marketing continua fazendo referência ao link de origem fornecido no template. Use Atualizar para atualizar a visualização do modelo com as versões mais recentes desses ativos.

**Para atualizar o modelo**:

1. Em _[!DNL Content]_, selecione a seção **[!UICONTROL Modelos]**.

2. Clique em um modelo para obter uma exibição completa e uma lista de detalhes.

3. Clique em **[!UICONTROL Atualizar]** (setas circulares) no canto superior direito para atualizar todos os ativos usados no modelo.

### Criar uma experiência com um modelo

Encontre e use um modelo existente no GenStudio for Performance Marketing para criar mais experiências.

**Para criar uma experiência com um modelo**:

1. Em _[!DNL Content]_, selecione a seção **[!UICONTROL Modelos]**.

2. Clique em um modelo para obter uma exibição completa e uma lista de detalhes.

3. Clique em **[!UICONTROL Criar experiência]** (pincel) no canto superior direito para usar o modelo.

4. Continue para [Criar](/help/user-guide/create/overview.md#create-use-cases) uma experiência.

## Modelos do AJO e do Marketo

Você pode fazer upload de um modelo criado no Adobe Journey Optimizer (AJO) ou no Marketo. O GenStudio for Performance Marketing detecta padrões específicos do aplicativo e os ignora, preservando o formulário original para uso contínuo no AJO ou no Marketo. Não é necessário fazer alterações na sintaxe original do AJO ou Marketo.

Para usar os modelos do AJO da sua biblioteca do Journey Optimizer na GenStudio (incluindo a guia **[!UICONTROL Modelo do AJO]** ao criar experiências por email), sua organização deve instalar e configurar o aplicativo [Journey Optimizer para GenStudio](/help/extensibility/journey-optimizer-for-genstudio.md) da Adobe Exchange.

Para usar os modelos do Marketo da sua biblioteca do Marketo Engage no GenStudio (incluindo a guia **[!UICONTROL Modelos do Marketo]** ao criar experiências por email), sua organização deve instalar e configurar o [Marketo for GenStudio](/help/extensibility/marketo-for-genstudio.md) no Adobe Exchange.

Os padrões de aplicação reconhecidos incluem:

- **AJO**: `{{profile.*}}`, `{{context.*}}`
- **Marketo**: `{{my.*}}`, `{{lead.*}}`, `{{system.*}}`

>[!BEGINSHADEBOX]

**Pré-requisitos**

- O aplicativo (AJO, Marketo) e o GenStudio for Performance Marketing devem pertencer à mesma Organização IMS para integração
- Os usuários devem ter a função &quot;Colaborador&quot; (o nível mais baixo) ou superior

>[!ENDSHADEBOX]

Em seguida, [personalize seu modelo](/help/user-guide/templates/customize-template.md) com espaços reservados para indicar onde o GenStudio for Performance Marketing deve gerar conteúdo para você. [Adicione seu modelo](#add-a-template) ao repositório [!DNL Content] e valide o modelo. Faça pequenas correções usando o editor de código.
