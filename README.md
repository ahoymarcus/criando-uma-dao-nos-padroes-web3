# Criando uma Organização Autônoma Descentralizada nos Padrões Web3 - desafio 4
 
Olá, este é o meu repositório para o quarto desafio do bootcamp "Binance - Blockchain Developer with Solidity 2025" da Dio.me! 

<br>

## Entendendo o Problema

Neste último laboratório do professor Ricardo Zago para este bootcamp de desenvolvimento com Solidity para Blockchain, é proposto o objetivo de se preparar um projeto de criação para uma **DAO**, que é uma organização autônoma descentralizada característica do modelo da Web3. 


Assim, no sentido de se alcançar um resultado mais concreto, o professor Ricardo pede que se siga todos os passo a passo importantes para permitir materializar um verdadeira organização autônoma descentralizada, como, por exemplo, definir:

- **Nome da organização**
- **Missão da organização**
- **Objetivo da organização**
- **Valores a serem entregues**
- **Criação de um servidor no Discord** 
- **Criação de uma conta no Twitter**
- **Convidar as pessoas à participar**
- **Lançar um token de governança**
- **Criar um mecanismo de financiamento para captar os recursos da DAO**
- **Configurar o Snapshot ou outras ferramentas para votar e registrar as contribuições dos membros**
- **Criar uma LLC**


Mas o professor Ricardo também explica que não se trataria de produzir um documento real e completo contendo tudo o que seria bom e indicado para estar presente numa DAO, senão tudo aquilo que é essencial, ou, nas palavras do próprio professor, **"a DAO mínimo viável**, que seria justamente essa ideia de apresentar neste projeto apenas os passos mais importantes e essenciais para a que uma organização descentralizada pudesse ser pensada!

![esquema-apresentando-todos-os-requisitos-e-recursos-presentes-numa-dao](./public/esquema-apresentando-todos-os-requisitos-e-recursos-presentes-numa-dao.png)


<br>

> [!TIP]
> "O desafio sempre será conseguir que as pessoas se juntem e trabalhem em harmonia e mantê-las engajadas na equipe.[...] Aqui você vai precisar colocar em prática tudo que aprendeu com governança, filosofia, política e aprender com o passado. Por mais que não tenha uma hierarquia, no final do dia estamos lidando com pessoas" 


<br>

## Projeto de Criação de uma DAO 

Para este projeto da criação de uma **DAO** será proposta, então, a criação de uma organização autônoma descentralizada, com o nome de **D.DAO**, e que teria como missão de trabalhar para tornar a **Web3** mais reconhecida e mais presente no dia a dia das pessoas em geral.


Já como **Objetivos** ou **Metas** capazes de nos permitir chegar à realização daquela importante missão, propomos a criação e gestão dos mais diversos recursos e ecossistemas comuns da Web3 capazes de atrair e de permitir a interação e a participação concreta das pessoas.


Assim, entre os muitos objetivos e metas, podemos falar da criação de uma Criptomoeda, a cripto **D.dao**, capaz de servir como ponto de partida para que as possoas possam se engajar diretamente com a DAO e possam participar diretamente nas decisões de gestão, financiamento e de captação de recursos para a organização descentralizada.


<br>

### Construindo uma Governança Descentralizada e Transparente

Um outro recurso digital a ser implantado seria um **Token de Governança**, o **$DDAO**, que poderia ser distribuído inicialmente aos participantes contribuidores que chegassem mais cedo, que além de poder o seu próprio valor intrínseco financeiro na economia descentralizada, poderia ser adotado também como forma de definir uma atribuição de **pesos** no processo de votação e nas decisões da própria comunidade.


Ademais, buscando aumentar ainda mais a transparência da gestão e de melhorar o uso e a economia de recursos, este projeto propõe a aplicação do recurso de **Snapshot** ou **Governança Off-chain**, que permitiria transferir todas as transações relacionadas às votações e às decisões da DAO para uma **"chain"** paralela, à parte do blockchain principal ao qual a DAO está ligada, buscando com isso manter o processo de votação descentralizado, mas evitando os gastos extras relacionados ao pagamento das taxas de **"Gas"** para as transações específicas de votação e de decisão da DAO.

> [!TIP]
> O **Snapshot** funciona pela conexção ao site [Snapshot.org](http://snapshot.org) e pela definição dos direitos de votos e pela configuração das estratégias de pesos em relação aos tokens administrativos (ex: 1 token = 1 voto, etc.).


<br>

![imagem-do-site-snapshot.org-relacionado-a-gestao-de-uma-dao](./public/imagem-do-site-snapshot.org-relacionado-a-gestao-de-uma-dao.png)


<br>

Assim, ainda pensando em relação a todo o processo de uma **gestão transparente** para a DAO, será constituído um **Governor Contract**, seguindo o padrão **OpenZeppelin**, que trabalharia na forma de uma conjunto de smart contracts capazes de automatizar a governança da nossa DAO dentro da rede principal da blockchain (**On-chain**), porque este smart contract de gestão funcionaria conectando os tokens de governança criados àquela carteira digital **Safe** ou **Multisig**, criada especialmente para guardar e gerir os fundos específicos da nossa DAO. 


De forma geral, podemos dizer que o **Governor Contract** funcionaria fazendo a gestão inteligente e automatizada para as decisões, verificando junto com as conexões possuidoras de tokens de governança e controlando o período de votação, de forma que quando aprovada uma decisão, ele realiza automaticamente a execução do contrato, fazendo a transferência dos recursos digitais sem precisar da interferência de pessoas no processo.


<br>
 
Finalmente, a decisão de se buscar registrar a nossa DAO junto ao Estado de Wyoming, na forma de uma **LLC**, capaz de prover à nossa organização a capacidade de assinar contratos e de participar do sistema financeiro tradicional, bem como de permitir proteger a participação dos membros da organização, na medida em que a LLC, ao atribuir **Responsabilidade Limitada**, permitiria separar os bens dos seus membros, daqueles da organização propriamente dita.


<br>

### Construindo uma Tesouraria Descentralizada e Transparente 

Ainda outro objetivo ou meta seria a criação de tokens **NFT** e de colecionáveis em geral, como sendo um recurso digital específico da DAO voltado para aumentar a participação e trocas de seus membros, bem como das pessoas em geral, de forma que juntamente com esses NFTs e colecionáveis, podessem sugir mais oportunidades de encontro e de troca de experiência entre as pessoas, sejam encontros realizados virtualmente através de clubes e cafés digigtais, sejam encontros marcados em locais e em cidades específicas também.


Considera-se, também, que dentro do processo da criação e da gestão daqueles tokens, seriam criados recursos digitais de NFTs para financiar a **Tesouraria** da DAO, de forma que **100%** dos fundos angariados com as vendas fossem depositados em carteiras **Safe** ou **Multisig**, de forma a aumentar a segurança e a transparência na gestão dos fundos específicos da DAO.

> [!TIP]
> As carteiras **Safe** ou **Multisig** funcionam como carteiras digitais especiais, criadas na forma de **Smart Contracts** capazes de agruparem um grupo de pessoas e de agruparem dentro da sua administração a gestão e o controle dos ativos dessa carteira especial através da figura daqueles vários responsáveis, na forma de decisões por maioria.
> Lembramos que em carteiras digitais comuns, estas seriam vinculadas a apenas uma chave privada e, portanto, podendo ser controladas por apenas uma única pessoa. 

<br>

### Expandindo a Partipação da DAO e Criando um Ecossistema Colaborativo

Nesse sentido, pensando especificamente na criação de recursos capazes de aumentar as possibilidades de expressão e de engajamento para esta **DAO**, propomos à prática de uma série de **Valores**, que seriam importantes e necessários, no sentido melhorar a conexão dos membros entre si e com a comunidade em geral, ao favorecerem a realização da missão e das metas de nossa organização autônoma, os quais seriam, em últimas instâncias, os valores capazes de tornar a **Web3** ou a **Internet Descentralizada** mais próxima de todas as pessoas.


Nesse sentido, são importantes valores para a nossa DAO:

- **Open source**
- **Economia de recursos**
- **Liberdade de expressão**
- **Participação individual**
- **Decisões coletivas**


Na sequência, com o intuito de se aproximar das pessoas e de buscar a sua participação e engajamento, será criado um **Servidor no Discord**, como forma de criar um canal de conversa entre todos e de levar também às pessoas de fora da organização, e que ainda não estariam formalmente engajada, as conversas e as discussões importantes para a evolução e o crescimento desta DAO.


E, ainda trabalhando nesse mesmo objetivo e meta de alcançar ainda mais pessoas, será criada e mantida uma conta no Twitter para a **D.DAO**, permitindo chegarmos até mesmo ao público menos engajado em tecnologia, de forma que também para o público em geral possam ser apresentados os projetos criados e mantidos pela organização, a sua criptomoeda, o desenvolvimento e a interatividade dos seus membros nos seus clubes e através de seus colecionáveis de **NFT**, etc.


<br>

## Resumo do Projeto de Criação da DAO

Entre os muitos passos necessários para a criação de uma organização autônoma descentralizada capaz de vingar e de evoluir, foram tratados os seguintes passos neste projeto:

- [x] **Nome da organização**
- [x] **Missão da organização**
- [x] **Objetivo da organização**
- [x] **Valores a serem entregues**
- [x] **Criação de um servidor no Discord** 
- [x] **Criação de uma conta no Twitter**
- [x] **Convidar as pessoas à participar**
- [x] **Lançar um token de governança**
- [x] **Criar um mecanismo de financiamento para captar os recursos da DAO**
- [x] **Configurar o Snapshot ou outras ferramentas para votar e registrar as contribuições dos membros**
- [x] **Criar uma LLC**


> [!NOTE]
> **LLC** ou **Limited Liability Company**, que segundo o Gemini da Google, seria uma estrutura ou modelo empresarial dos Estados Unidos que permite aos seus membros a definição de **responsabilidade limitada**, no sentido de dar à organização descentralizada digital uma formatação jurídica que concretamente a capacidade de separar os seus bens, dos bens de seus membros, bem como de flexibilizar a forma de lidar com os tributos, com obrigações fiscais e até para permitir a sua integração ao ecossistema tradicionais existentes nos países, como, por exemplo, investimento, comprar e abertura de contas no sistema financeiro internacional. 


<br>

## Outros links:

 - [linkedin:] https://www.linkedin.com/in/marcus-vinicius-richa-183104199/
 - [Github:] https://github.com/ahoymarcus/
 - [My Old Web Portfolio:] https://redux-reactjs-personal-portfolio-webpage-version-2.netlify.app/



