* [Relação entre a 12207, MPS.br e CMMI](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Defini%C3%A7%C3%A3o-de-Processos#rela%C3%A7%C3%A3o-entre-a-12207-mpsbr-e-cmmi)
* [Avaliação dos sub-processos da ISO 12207 do projeto de MPS de acordo com o MPS.br e CMMI](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Defini%C3%A7%C3%A3o-de-Processos#avalia%C3%A7%C3%A3o-dos-sub-processos-da-iso-12207-do-projeto-de-mps-de-acordo-com-o-mpsbr)
* [Sub-processo de Garantia da Qualidade](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Defini%C3%A7%C3%A3o-de-Processos#subprocesso-de-garantia-da-qualidade)
* [Exercício - Aula 10 - Questão 1](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Defini%C3%A7%C3%A3o-de-Processos#exerc%C3%ADcio---aula-10---quest%C3%A3o-1)
* [Questão 2 - Identificação de problemas no projeto](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Defini%C3%A7%C3%A3o-de-Processos#identifica%C3%A7%C3%A3o-dos-problemas-do-projeto)

## Definição de Processos

### Relação entre a 12207, MPS.br e CMMI
 
A ISO 12207 é uma norma voltada para processos de desenvolvimento de software, definindo conjuntos de processos a fim de melhorar a comunicação entre os stakeholders. Os processos dela se dividem em duas categorias: processos contextuais do sistema e processos específicos de software. Os processos contextuais do sistema são aqueles utilizados na definição de um processo para um projeto geral, como a gestão do ciclo de vida ou de recursos humanos, por exemplo. Os processos específicos de software são focados em temas relevantes à construção de software, como a arquitetura e a gerência de configuração, por exemplo.
 
Na categoria de processos contextuais do sistema, há os seguintes grupos de processo: processos contratuais, processos de projeto, processos técnicos e processos organizacionais capacitadores de projeto. Na categoria de processos específicos de software, há os seguintes grupos de processo: processos de implementação de software, processos de apoio ao software e processos de reuso de software. De acordo com a ISO 12207, cada processo é definido pelo seu propósito, suas saídas e suas atividades, estas possuem tarefas.
 
Tendo a ISO 12207 como uma das bases, foi desenvolvido um programa brasileiro focado em melhoria de processo de software: o MPS.BR - Melhoria de Processo de Software Brasileiro. Esse programa é focado em pequenas e médias empresas e define um modelo de avaliação voltado para a realidade de desenvolvimento de software brasileira, mas consoante aos padrões e normas internacionais. Possui 7 níveis, de A a G, que definem a maturidade de um processo avaliado. 
 
O MPS.BR baseia-se na ISO 12207 para a definição de processos, propósitos e resultados, baseia-se na ISO 15504 para definição de capacidade de processo e requisitos de avaliação, além de se basear no CMMI-Dev para complementação de processo. De acordo com o MPS.BR, um processo deve possuir nome e sigla, nível MR-MPS.BR, propósito e resultados esperados.
 
O CMMI é um modelo internacional de maturidade focado em melhoria de processo. Está dividido em três grupos: CMMI-DEV, focado em processos de desenvolvimento, CMMI-SVC, focado em processos de serviço de TI e CMMI-ACQ, focado em processos de aquisição. Possui duas representações, a contínua e a por estágios, em ambas, há seis níveis, do 0 ao 5, que definem o grau de maturidade de um processo.  No CMMI, cada processo é definido pelo seu objetivo e pela relação de metas e práticas específicas.
 
Tendo em vista a realidade do projeto, que é produzido por uma equipe de pequeno porte e origem brasileira, foi escolhido o modelo MPS.BR para ser o guia da definição e avaliação dos processos aplicados. Além disso, os processos definidos para o contexto do projeto estão mapeados com processos definidos na ISO 12207, o que inclui processos das duas categorias. Cada processo escolhido foi definido com base no GQM definido para a melhoria do processo.

## **Avaliação dos sub-processos da ISO 12207 do projeto de MPS de acordo com o MPS.br**
 
### Processo de gerência de configuração de _software_
 
O fluxograma deste sub-processo encontra-se neste [link](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-ger%C3%AAncia-de-configura%C3%A7%C3%A3o-de-software).

#### **Nível:**
Nível F do Modelo de Referência MR-MPS-SV:2012.

#### **Propósito:**
O propósito do processo Gerência de Configuração é estabelecer e manter a integridade de todos os produtos de trabalho de um processo ou trabalho e disponibilizá-los a todos os envolvidos. 
 
#### **Resultados Esperados:**

* **GCO1 - Um Sistema de Gerência de Configuração é estabelecido e mantido**
No processo são definidos sistema de controle de versões, sistema de controle de modificações e sistema de gerenciamento de construção nas atividades de definição do ambiente de desenvolvimento, das políticas de controle de versão, de identificação de configuração, de controle de mudanças e de relato de _status_ da configuração.
 
* **GCO2 - Os itens de configuração são identificados com base em critérios estabelecidos** 
A identificação de itens de configuração está intimamente relacionada com a definição da arquitetura do sistema de serviço em questão. As atividades que definem essa arquitetura são a de definição do ambiente de desenvolvimento, de ferramentas e de infra-estrutura.
 
* **GCO3 - Os itens de configuração sujeitos a um controle formal são colocados sob _baseline_**
Na atividade de definição de política de identificação de configuração é estabelecido todas as políticas acerca das _baselines_. Em geral, para a criação e liberação da _baseline_, deve-se documentar os itens de configuração contidos e as mudanças realizadas e disponibilizá-las de acordo com o sistema de configuração padrão do sistema.
 
* **GCO4 - A situação dos itens de configuração e das baselines é registrada ao longo do tempo e disponibilizada** 
A definição de onde os itens de configuração serão disponibilizados é realizado na atividade de definir política de relato do _status_ da configuração. No projeto, será disponibilizado no [repositório do GitHub](https://github.com/simuladores-ea-ga/macauba-litio/).
 
* **GCO5 - Modificações em itens de configuração são controladas**
O processo definido mantém um controle do andamento de todas as solicitações de mudança que são constantemente gerenciadas.
 
* **GCO6 - O armazenamento, o manuseio e a liberação de itens de configuração e _baselines_ são controlados.**
O processo definido mantém um controle sobre as _baselines_ do projeto e os documentos que gerados a partir das mesmas e são constantemente gerenciadas.
 
* **GCO7 - Auditorias de configuração são realizadas objetivamente para assegurar que as baselines e os itens de configuração estejam íntegros, completos e consistentes.**
Uma das políticas definidas é a aprovação de uma _baseline_ antes de ser disponibilizada através de uma reunião dos desenvolvedores com a gerente sênior. Caso seja aprovado nessa reunião, a _baseline_ pode ser disponibilizada.
 
* **GCO 8 - As informações de itens de configuração são comunicadas às partes interessadas**
Todas as decisões acerca da gerência de configuração do _software_ são comunicadas aos desenvolvedores e à gerente sênior e disponibilizadas no [repositório do GitHub](https://github.com/simuladores-ea-ga/macauba-litio/) para acesso contínuo.
 
### Processo de gerenciamento de riscos
 
O fluxograma deste sub-processo encontra-se neste [link](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-gest%C3%A3o-de-riscos).

#### **Nível:**

Nível C do Modelo de Referência MR-MPSSW:2012.

#### **Propósito:**

O propósito do processo Gerência de Riscos é identificar, analisar, tratar, monitorar e reduzir continuamente os riscos em nível organizacional e de projeto. 
 
#### **Resultados Esperados:**

* **GRI1 - O escopo da gerência de riscos é determinado.**
O escopo da gerência de riscos é o escopo da melhoria de processos de _software_, portanto é definido anteriormente.
 
* **GRI2 - As origens e as categorias de riscos são determinadas e os parâmetros usados para analisar riscos, categorizá-los e controlar o esforço da gerência de riscos são definidos.**
No [documento de riscos])(https://github.com/simuladores-ea-ga/macauba-litio/wiki/Documento-de-Riscos) há uma classificação de acordo com o impacto e a probilidade dos riscos para determinar a severidade dos riscos. A análise destas características é realizada nas atividade de análise quantitativa e análise qualitativa dos riscos. 
 
* **GRI3 - As estratégias apropriadas para a gerência de riscos são definidas e implementadas**
Os riscos são sempre monitorados, gerenciados e ajustados. São disponibilizados à todos os integrantes do projeto através do [repositório do _GitHub_] e mitigados para melhor entendimento.
 
* **GRI4 - Os riscos do projeto são identificados e documentados, incluindo seu contexto, condições e possíveis consequências para o projeto e as partes interessadas** 
Todos os riscos são documentados no Documento de Riscos (produto gerado pelo processo) com possíveis ações, suas consequências, sua probabilidade e possível impacto.
 
* **GRI5 - Os riscos são priorizados, estimados e classificados de acordo com as categorias e os parâmetros definidos **
Os riscos são priorizados, estimados e classificados de acordo com a matriz de probabilidade e impacto.
 
* **GRI6 - Planos para a mitigação de riscos são desenvolvidos**
Todas as possíveis ações preventivas ou corretivas são planejadas e documentadas na atividade de planejar respostas.
 
* **GRI7 - Os riscos são analisados e a prioridade de aplicação dos recursos para o monitoramento desses riscos é determinada**
Os riscos são constantemente analisados de acordo com a matriz de probabilidade e risco e monitorados constantemente pela atividade de monitoramento.
 
* **GRI8 - Os riscos são avaliados e monitorados para determinar mudanças em sua situação e no progresso das atividades para seu tratamento**
 Os riscos são constantemente analisados de acordo com a matriz de probabilidade e risco e monitorados constantemente pela atividade de monitoramento.
 
* **GRI9 - Ações apropriadas são executadas para corrigir ou evitar o impacto do risco, baseadas na sua prioridade, probabilidade, consequência ou outros parâmetros definidos **
Todas as ações preventivas definidas na atividade de planejar resposta são executadas a fim de evitar a ocorrência dos riscos relacionados à elas.
 
### Processo de definição de requisitos dos _stakeholders_

O fluxograma deste sub-processo encontra-se neste [link](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-defini%C3%A7%C3%A3o-dos-requisitos-dos-stakeholders)
 
#### **Nível:**

Nível G do Modelo de Referência MR-MPS-SV:2012

#### **Propósito:**
O propósito do processo Gerência de Requisitos é gerenciar os requisitos do trabalho e dos componentes do trabalho e identificar inconsistências entre os requisitos, os planos do trabalho e os produtos do trabalho.
 
#### **Resultados Esperados**

* **GRE1 - O entendimento dos requisitos é obtido junto aos fornecedores de requisitos.**
A Elicitação de requisitos é realizada em uma reunião com a gerente sênior do projeto que é também a cliente final.
 
* **GRE2 - Os requisitos são avaliados com base em critérios objetivos e um comprometimento da equipe técnica com estes requisitos é obtido**
O comprometimento da equipe técnica em relação aos requisitos é obtido através das ações da melhoria de processos e esses requisitos são avaliados de acordo com sua consistência, aplicabilidade e se é possível ser entregue no prazo.
 
* **GRE3 - A rastreabilidade bidirecional entre os requisitos e os produtos de trabalho é estabelecida e mantida**
A dependência entre os requisitos e os produtos de trabalho é mapeada nos documentos gerados no processo.
 
* **GRE4 - Revisões em planos e produtos derivados do trabalho são realizadas visando a identificar e corrigir inconsistências em relação aos requisitos**
Os documentos do processo de definição dos requisitos são revisados também pela equipe de melhoria de processos, quanto pela gerente sênior e pelos desenvolvedores a fim de obter o melhor resultado possível.
 
* **GRE5 - Mudanças nos requisitos são gerenciadas ao longo do trabalho**
As mudanças solicitadas pela Gerente Sênior é avaliada pelos desenvolvedores para verificar se é possível incorporá-la no prazo determinado ou se é realmente necessária para o projeto.
 
### **Processo de gestão de recursos humanos**

O fluxograma deste sub-processo encontra-se neste [link](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-gest%C3%A3o-de-recursos-humanos)

#### **Nível:**
Nível G do MR-MPS-RH.

#### **Propósito:**
O propósito do processo Gerência de Pessoas é estabelecer a comunicação e coordenação das pessoas para executarem os trabalhos necessários e garantir que essas pessoas tenham as informações e habilidades necessárias para tal e sejam adequadamente gerenciadas em relação ao desempenho percebido
 
#### **Resultados Esperados:**
* **GPE 1. As necessidades de educação, treinamento, habilidades e experiência das pessoas que executam as atividades designadas nos processos são identificadas, documentadas e mantidas.**
Os desenvolvedores já possuem os treinamentos e habilidades necessárias, porém haverá treinamentos acerca do processo.
 
* **GPE 2. Os treinamentos necessários para cada pessoa ou grupo de pessoas são identificados, planejados, executados e monitorados.**
O treinamento organização planejado será executado e monitoria pela equipe de gerência de melhoria de processos.
 
* **GPE 3. Os treinamentos internos ou externos são avaliados e registros são mantidos incluindo ações corretivas quando necessário.**
Não há treinamentos externos no projeto, visto que é responsabilidade da Universidade. Os treinamentos internos são avaliados pela equipe de melhoria de processos.

*  **GPE 4. Os registros apropriados da educação, treinamento, habilidades e experiência das pessoas são estabelecidos e mantidos.**
As habilidades de cada integrante do projeto é mapeada e registrada.
 
* **GPE 5. Os mecanismos ou métodos para comunicação interna da organização são estabelecidos e mantidos, incluem a comunicação de políticas, valores, práticas e eventos relacionados com a força de trabalho.**
Todas as políticas acerca dos recursos humanos são definidas no processo de gerenciamento dos recursos humanos.
 
* **GPE 6. As informações necessárias para a realização do trabalho são comunicadas prontamente e aos níveis hierárquicos adequados.**  
No processo de gerência dos recurso humanos é mapeada a hierarquia e suas respectivas funções no projeto.
 
* **GPE 7. Os objetivos de desempenho mensuráveis das unidades de negócios e para cada pessoa são definidos, comunicados e documentados baseado no trabalho a ser realizado e/ou produtos de trabalho ou serviços a serem produzidos.**
A equipe de desenvolvimento é responsável por entregar as versões do _software_ mapeadas no processo de melhoria de processos.
 
* **GPE 8. Os objetivos de desempenho são monitorados e revisados periodicamente ou por eventos.**
O desempenho dos integrantes do projeto é monitorado pela gerência de melhoria de processos.
 
* **GPE 9. Os problemas de desempenho são discutidos adequadamente e registros são mantidos.**
Uma comunicação entre a equipe de melhoria de processos e a equipe de desenvolvimento é estabelecida para que facilite o monitoramento do desempenho.

### Processo de avaliação

O fluxograma deste sub-processo encontra-se neste [link](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-avalia%C3%A7%C3%A3o)
 
#### **Nível:**
Nível E do MR-MPS-SW. 
 
#### **Propósito:**
O propósito desse processo é definir o quanto os processos de melhoria afetam positivamente o desenvolvimento do produto e como eles são aplicados, ajudando a equipe a entender os objetivos de melhorias, planejar melhor e identificar pontos fortes e fracos.
 
#### **Resultados Esperados:**
* **AMP 1. A descrição das necessidades e os objetivos dos processos da organização são estabelecidos e mantidos** A wiki do repositório da equipe de desenvolvimento contém as definições dos processos organizacionais mantidos nesse [link](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS).
 
* **AMP 2. As informações e os dados relacionados ao uso dos processos padrão para projetos específicos existem e são mantidos** O processo de requisitos foi aplicado e documentado na [wiki](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Portfolio-Backlog), bem como os processos de [riscos](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Documento-de-Riscos) e [recursos humanos](https://github.com/simuladores-ea-ga/macauba-litio/wiki/plano-de-recursos-humanos).
 
* **AMP 3. Avaliações dos processos padrão da organização são realizadas para identificar seus pontos fortes, pontos fracos e oportunidades de melhoria** O processo de avaliação e melhoria está definido nos [processos de MPS](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS).
 
* **AMP 4. Registros das avaliações realizadas são mantidos acessíveis** Ainda não foram realizadas avaliações.
 
* **AMP 5. Os objetivos de melhoria dos processos são identificados e priorizados** Os objetivos de melhoria foram identificados e priorizados pela equipe de melhoria e mantidos [aqui](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Objetivos-de-melhoria).
 
* **AMP 6. Um plano de implementação de melhorias nos processos é definido e executado, e os efeitos desta implementação são monitorados e confirmados com base nos objetivos de melhoria** Ainda não foi definido um plano de implementação de melhorias pois não houve nenhuma avaliação finalizada.
 
* **AMP 7. Ativos de processo organizacional são implantados na organização** O processo e o cronograma construídos pela equipe de melhoria serão utilizados pela equipe de desenvolvimento.
 
* **AMP 8. Os processos padrão da organização são utilizados em projetos a serem iniciados e, se pertinente, em projetos em andamento** Os processos padrão estão sendo definidos e ainda serão utilizados no projeto em andamento.
 
* **AMP 9. A implementação dos processos padrão da organização e o uso dos ativos de processo organizacional nos projetos são monitorados** Há monitoramentos e avaliações planejados no processo de melhoria, os processos de [requisitos](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-defini%C3%A7%C3%A3o-dos-requisitos-dos-stakeholders), [riscos](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-gest%C3%A3o-de-riscos), [recursos humanos](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-gest%C3%A3o-de-recursos-humanos) e de [configuração de software](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-ger%C3%AAncia-de-configura%C3%A7%C3%A3o-de-software) estão sendo aplicados.
 
* **AMP 10. Experiências relacionadas aos processos são incorporadas aos ativos de processo organizacional** As experiências relacionadas ao cronograma, requisitos, riscos, recursos humanos e [processo de desenvolvimento](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-Desenvolvimento-Simuladores-EA-GA) foram incorporadas aos ativos do processo organizacional.


 
## Subprocesso de Garantia da Qualidade
 
Para a garantia de qualidade, será utilizado o GQM (Goal-Question-Metric), uma abordagem de definição de métricas. Nela, há uma hierarquia que define objetivos de medição que geram questões, que devem ser respondidas através de métricas.

![processo-qualidade](https://github.com/simuladores-ea-ga/macauba-litio/wiki/img/processo-qualidade.jpg)
 
### Definir Plano de Projeto
 
Nesta atividade, são coletadas as informações necessárias para a coleta de métricas, além de serem alocados esforços para a organização e motivação do time.
 
### Definir Objetivo
 
Consiste na definição do objetivo do programa de medição, a nível conceitual, por meio de templates.
 
### Definir Questões
 
Nesta atividade, são descritas as questões geradas pelo objetivo de medição. As questões são documentadas em uma Abstraction Sheet.
 
**Artefato produzido**: Abstraction Sheet
 
### Definir Métricas
 
Consiste na definição das métricas relevantes ao plano de medição, isto é, as métricas capazes de responder às questões levantadas na etapa anterior.
 
### Coletar Dados
 
Nesta atividade, é executado tudo o que foi definido no plano de projeto, coletando as métricas propostas e arquivando os resultados.
 
**Artefato produzido**: Relatório de Métricas
 
### Interpretar Medições
 
Nesta atividade, cada questão do objetivo deve ser analisada com os resultados produzidos na fase anterior. Todos os envolvidos do projeto analisam e interpretam as medições.
 
### Definir Resposta
 
A partir da análise feita na atividade anterior, deverão ser definidas respostas aos resultados encontrados, de forma a estabelecer uma melhoria contínua no processo.

### Avaliar Objetivos Alcançados
 
Nesta atividade, são mapeados todos os objetivos que foram alcançados a partir da interpretação dos resultados das métricas.
 
**Artefato produzido**: Relatório de Avaliação

## Exercício - Aula 10 - Questão 1

![exercicio-10](https://github.com/simuladores-ea-ga/macauba-litio/wiki/img/exercicio-10.png)
 
## **Identificação dos problemas do projeto**

Os problemas identificados estão descritos nos [objetivos de melhoria](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Objetivos-de-melhoria).

Os fluxogramas dos processos/atividades para solução dos problemas encontrados estão nos links disponíveis abaixo:

* [Processo de Gestão de Recursos Humanos](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-gest%C3%A3o-de-recursos-humanos)
* [Processo de Definição dos Requisitos dos _Stakeholders_](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-defini%C3%A7%C3%A3o-dos-requisitos-dos-stakeholders)
* [Processo de Gestão de Riscos](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-gest%C3%A3o-de-riscos)
* [Processo de Gerência de Configuração de _Software_](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-ger%C3%AAncia-de-configura%C3%A7%C3%A3o-de-software)
* [Atividade de definição do processo de desenvolvimento do projeto](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#definir-processo-de-desenvolvimento-do-projeto)
* [Atividade de definição do cronograma do projeto](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#definir-cronograma-de-desenvolvimento)
