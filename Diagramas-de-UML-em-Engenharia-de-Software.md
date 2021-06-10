# O que é UML?

Basicamente, **UML (Unified Modeling Language)** é uma linguagem de notação (um jeito de escrever, ilustrar, comunicar) para uso em projetos de sistemas. Esta linguagem é expressa através de diagramas. Cada diagrama é composto por elementos (formas gráficas usadas para os desenhos) que possuem relação entre si.
Os diagramas da UML se dividem em dois grandes grupos: **diagramas estruturais** e **diagramas comportamentais**.

1. **Diagramas estruturais** devem ser utilizados para especificar **detalhes da estrutura do sistema** (parte estática), por exemplo: classes, métodos, interfaces, namespaces, serviços, como componentes devem ser instalados, como deve ser a arquitetura do sistema etc.

1. **Diagramas comportamentais** devem ser utilizados para especificar** detalhes do comportamento do sistema** (parte dinâmica), por exemplo: como as funcionalidades devem funcionar, como um processo de negócio deve ser tratado pelo sistema, como componentes estruturais trocam mensagens e como respondem às chamadas etc.

UML ajuda muito a deixar o escopo claro, pois centraliza numa única visão (o diagrama) um determinado conceito, utilizando uma linguagem que todos os envolvidos no projeto podem facilmente entender. Mas ajuda desde que utilizada na medida certa, ou seja, apenas quando realmente é necessário. O maior problema na produção de software, a maior dor, em qualquer país do mundo, chama-se **comunicação ruim**.

![Imagem](https://st2.depositphotos.com/4352269/8679/v/600/depositphotos_86793450-stock-illustration-sequence-diagram-uml-unified-modeling.jpg)

# Porque usar?

<p>Você já parou para pensar em como seria difícil desenvolver um sistema complexo, com dezenas de funcionalidades e requisitos, sem o apoio de uma documentação para guiar todo esse processo? Certamente, seria uma tarefa problemática e as chances de obter um resultado de baixa qualidade seriam altíssimas. </p>
<p>Por isso, os diagramas UML são essenciais para evitar dois problemas comuns no desenvolvimento de software: os erros das fases de especificação do projeto e a comunicação entre as diferentes partes envolvidas, como gerentes, pessoas desenvolvedoras, analistas, Scrum Master e Product Owner, por exemplo. Com o uso desses diagramas, é possível obter uma visão clara e única do sistema, deixando todas as entidades envolvidas no projeto a par do que será desenvolvido e evitando erros de implementação. Afinal, trata-se de uma linguagem padrão, objetiva e eficiente que facilmente será entendida por toda a equipe.</p>




![](https://arquivo.devmedia.com.br/marketing/img/artigo-o-que-e-uml-e-diagramas-de-caso-de-uso-introducao-pratica-a-uml-23408.png)

<a href="https://github.com/p3drodeveloper">Pedro Jardel</a>

# Exemplos Gerais

Temos vários UML (Unified Modeling Language) e iremos mostrar alguns Exemplos.

<h1>Diagrama de Atividades</h1>

![](https://www.ateomomento.com.br/wp-content/uploads/2016/10/uml-diagrama-atividades-exemplo.png)

<h1>Diagrama de Sequência</h1>

![](https://www.ateomomento.com.br/wp-content/uploads/2018/09/diagrama-sequencia-uml-design.png)

<h1>Diagrama de Instalação/h1>

![](https://www.ateomomento.com.br/wp-content/uploads/2018/10/diagrama-instalacao-uml-design.png)

<a href="https://github.com/ricarrdoo">Ricardo Santos</a>

<h1>Diagrama de casos de uso</h1>

<h2>Definição:</h2>

<p>Esse diagrama documenta a funções do sistema para o lado do usuário, ou seja, ele descreve as principais funcionalidades do sistema e a interação dessas funcionalidades com os usuários do mesmo sistema. Nesse diagrama não nos aprofundamos em detalhes técnicos que dizem como o sistema faz. Este artefato é comumente derivado da especificação de requisitos, que por sua vez não faz parte da UML. Pode ser utilizado também para criar o documento de requisitos.</p>
<p>O bendito é composto por 4 partes. Veja:</p>
<p>1- Cenário: Sequência de eventos que acontecem quando um usuário interage com o sistema.</p>
<p>2- Ator: Usuário do sistema, ou melhor, um tipo de usuário.</p>
<p>3- Use Case: É uma tarefa ou uma funcionalidade realizada pelo ator (usuário)</p>
<p>4- Comunicação: é o que liga um ator com um caso de uso<p>

<p>Agora vamos ver um exemplo desse diagrama. Veja:</p>
<p>“A clínica médica Saúde Perfeita precisa de um sistema de agendamento de consultas e exames. Um paciente entra em contato com a clínica para marcar consultas visando realizar um check-up anual com seu médico de preferência. A recepcionista procura data e hora disponível mais próxima na agenda do médico e marca as consultas. Posteriormente o paciente realiza a consulta, e nela o médico pode prescrever medicações e exames, caso necessário”.</p>

<img src="https://www.devmedia.com.br/imagens/articles/188247/UC1.png">

<p>Podemos ver cada detalhe do diagrama. Para início, temos esses bonecos chamados de atores, eles representam alguém no sistema. Em seguida, há as setas, elas indicam a comunicação no sistema. E por fim, temos os casos de uso que são essas elipses com ações dentro.</p>

<p>Além disso, vale ressaltar outros elementos, como o include, extends e generalização</p>

<p>1- include: Quando o caso de uso A “inclui” o caso de uso B, significa que sempre que o caso de uso A for executado o caso de uso B também será executado. A direção do relacionamento é do caso de uso que está incluindo para o caso de uso incluído.</p>
<p>2- extends: Quando o caso de uso B estende o caso de uso A, significa que quando o caso de uso A for executado o caso de uso B poderá (poderá – talvez não seja) ser executado também. A direção do relacionamento é do caso de uso extensor (aqui o caso de uso B) para o caso de uso estendido (aqui o caso de uso A).</p>
<p>3- generalização: Quando o caso de uso B generaliza o caso de uso C isso significa que, além de fazer tudo que nele está especificado (ele = B), ele também executará tudo que está especificado no caso de uso C. Muitos profissionais falam que isso não deve ser compreendido como a herança da orientação a objetos, mas na minha opinião deve ser sim, apenas (em tempo de modelagem de caso de uso) estamos num nível de abstração diferente, mas o produto final desta modelagem será software codificado. A direção do relacionamento é sempre do generalizador (aqui o caso de uso B) para o generalizado (caso de uso C).</p>

<img src="https://www.ateomomento.com.br/wp-content/uploads/2014/12/post-caso-de-uso-include-extend-generalization.png">

<a href="https://github.com/LF21-O-souza">Luis Felipe Souza</a>

<h1>Diagrama de Classes</h1>
<p>Diagramas de classes estão entre os tipos mais úteis de diagramas UML pois mapeiam de forma clara a estrutura de um determinado sistema ao modelar suas classes, seus atributos, operações e relações entre objetos. Por meio do nosso software de criação de diagramas UML, criar estes tipos de diagramas não é tão assustador como pode parecer. Este guia lhe mostrará como entender, planejar e criar seus próprios diagramas de classes.</p>
<h1>O que é um diagrama de classe em UML?</h1>
<p>A Linguagem de modelagem unificada (UML) ajuda você a modelar sistemas de diversas maneiras. Um dos tipos mais populares na UML é o diagrama de classes. Bastante usado por engenheiros de software para documentar arquiteturas de software, os diagramas de classes são um tipo de diagrama da estrutura porque descrevem o que deve estar presente no sistema a ser modelado. Não importa seu nível de familiaridade com diagramas UML ou de classe, nosso software de UML online foi concebido para ser simples e fácil de usar.<?p>
<h1>Os benefícios de diagramas de classes</h1>
<p>Diagramas de classes oferecem uma série de benefícios para qualquer organização.</p> 
<p>Use diagramas de classes UML para:</p>
<p>*Ilustrar modelos de dados para sistemas de informação, não importa quão simples ou complexo.</p>
<p>*Entender melhor a visão geral dos esquemas de uma aplicação.</p>
<p>*Expressar visualmente as necessidades específicas de um sistema e divulgar essas informações por toda a empresa.</p>
<p>*Criar gráficos detalhados que destacam qualquer código específico necessário para ser programado e implementado na estrutura descrita.</p>
<p>*Fornecer uma descrição independente de implementação de tipos utilizados em um sistema e passados posteriormente entre seus componentes.</p>
<h1>Exemplos de Diagramas de Classes</h1>
<p>Diagrama de classe para um sistema de gestão hoteleira</p>
<p>Um diagrama de classe pode mostrar os relacionamentos entre cada objeto em um sistema de gestão hoteleira, incluindo informações de hóspedes, as responsabilidades dos funcionários e a ocupação dos quartos. O exemplo abaixo oferece uma visão geral útil do sistema de gestão hoteleira.</p>
![iamgem](data:image/png;base64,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)

# Diagrama de objetos

## Definição: 
Um diagrama de objetos UML representa uma instância específica de um diagrama de classes em um determinado momento. Quando representado visualmente, você verá muitas semelhanças ao diagrama de classes.

Um diagrama de objetos incide sobre os atributos de um conjunto de objetos, e como eles se relacionam entre si. Por exemplo, neste diagrama de objetos abaixo, as três contas bancárias estão relacionadas ao próprio banco. Os nomes da classe mostram os tipos de contas (poupança, corrente e de cartão de crédito) que um determinado cliente poderia ter neste banco. Os atributos de classe são diferentes para cada tipo de conta. Por exemplo, o objeto do cartão de crédito possui um limite de crédito, enquanto a poupança e a conta corrente possuem taxas de juros.

Diagramas de objetos não são usados apenas em casos de uso bancário. Você pode criar um diagrama de objetos para árvores genealógicas, departamentos corporativos ou qualquer outro sistema com partes inter-relacionadas.

![](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/what-is-an-object-diagram-in-UML/Object-Diagram-Example-4-750x400@2x.png)

## Elementos de diagrama de objetos:
Diagramas de objetos são fáceis de criar: são feitos de objetos, representados por retângulos e ligados entre si por linhas. Confira os principais elementos de um diagrama de objetos.

* Objetos:
Objetos são instâncias de uma classe. Por exemplo, se um “carro” for uma classe, um modelo Nissan Altima de 2007 é um objeto de uma classe.

* Títulos de classe:
Títulos de classe são os atributos específicos de uma determinada classe. No diagrama de objetos de árvores genealógicas, títulos de classe incluem o nome, sexo e idade dos membros da família. Você pode listar títulos de classe como itens no objeto ou até mesmo nas propriedades do próprio objeto (tal como a cor).

![](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/UML-object-diagram-tutorial/Object_Diagram.PNG)

* Atributos de classe:
Atributos de classe são representados por um retângulo com duas abas que indicam um elemento de software.

* Links:
Ligações são as linhas que conectam duas formas de um diagrama de objetos, uma a outra. O diagrama de objetos corporativo abaixo mostra como departamentos são ligados no organograma tradicional.

![](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/what-is-an-object-diagram-in-UML/Object-Diagram-Example-3-700x350@2x.png)

<a href="https://github.com/ThalissonDias">Thalisson Dias</a>



