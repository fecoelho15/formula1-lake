# F1 Lake

Projeto que tem o objetivo de coletar, armazenar, processar dados de Fórmula 1 para construção de análises e modelos preditivos.

### Conceitos praticados:

**Construção de scripts em Python:** reforçando desde a base (definição de funções, declaração de classes, limpeza e transformação de dados) até processos mais complexos, como a realização de toda a orquestração de dados dentro do próprio Python.  

**Conceitos de Cloud:** aplicação prática utilizando AWS e NEKT. Implementação da arquitetura de medalhão com as camadas Raw, Bronze, Silver e Gold, além da construção de um Data Lake estruturado em buckets AWS S3, realizando a conexão e a integração através da biblioteca boto3.  

**Prática em SQL e Engenharia de Features:** construção de diversas queries em SQL para criação de features.  

**Práticas de Machine Learning:** aplicação do algoritmo Random Forest para modelagem preditiva. Utilização do MLflow em um servidor local para o acompanhamento do projeto e gestão do modelo de predição.  

**Interface e Entrega:** por fim, utilização do Streamlit rodando em um servidor local para hospedar e disponibilizar a aplicação de forma interativa.  

### Idealizador: Téo Calvo
O 'Mago dos Dados'. Um dos melhores criadores de conteúdo de dados do mundo. Sim, não é apenas do Brasil. Ele é responsável por compartilhar conteúdo de qualidade de forma gratuita. Diferentes dos cursos tradicionais, seus projetos envolvem uma complexidade que simula desafios do dia a dia profissional. Tudo isso aliado a uma didática incrível.  

Redes:  
[Github](github.com/TeoCalvo)   
[Twitch](twitch.tv/teomewhy)   
[YouTube](youtube.com/@teomewhy)  
[Instagram](instagram.com/teomewhy/)  




## Etapas do projeto
- [Coleta](#coleta)
- [Envio dos Dados](#envio-dos-dados)
- [Camada Bronze](#camada-bronze)
- [Camada Silver](#camada-silver)
- [Camada Gold](#camada-gold)
- [Treinamento do Modelo](#treinamento-do-modelo)
- [Aplicação para usuário](#aplicação-para-usuário)

<img src="./img/f1-lake.png">

### Coleta

Utilizaremos a biblioteca [FastF1](https://docs.fastf1.dev/) como fonte de dados, a partir de scripts em Python para realizar a coleta das informações históricas.

Esta etapa será executada em um servidor próprio de maneira agendada.

### Envio dos dados

Ainda que a coleta seja feita em um servidor próprio, enviaremos esses dados para um Bucket S3 na AWS. Assim, a Nekt poderá acessar os dados brutos para realizar a ingestão em nosso Lakehouse.

Em termos de camada de dados, ela nos servirá de camada `raw`, ou camada de dados brutos.

### Camada Bronze

Na camada bronze, nossos dados estarão consolidados em formato `Delta` com histórico de modificações, facilitando suas consultas. Além disso, teremos uma representação fiel de como este dado poderia ser encontrado em sua origem.

### Camada Silver

A partir dos dados na camada anterior, já dentro de nosso Lakehouse, podemos realizar novas modelagens de dados e também criação de Feature Stores com o histórico de cada entidade de nosso interesse.

### Camada Gold

Aqui, deixamos apenas tabelas em formatos de relatórios e dados sumarizados para que sejam facilmente analisados e conectados em ferramentas de BI/dashboards.

### Treinamento do Modelo

Utilizando dados das Feature Store e eventos de interesse, podemos gerar uma Analytical Base Table (ABT) para treinar nossos algoritmos de Machine Learning.

Os modelos serão treinados e comparados localmente, fazendo uso do MLFlow hospedado em nosso servidor próprio.

### Aplicação para usuário

Com nosso modelo treinado, podemos criar uma aplicação onde entusiastas de Fórmula 1 poderão acompanhar as predições do modelo.
