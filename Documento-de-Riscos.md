### 1. Introdução
Segundo o PMBOK, o Plano de Gerenciamento de Riscos descreve como as atividades de gerenciamento dos riscos serão estruturadas e executadas. Isso porque, em um projeto existem diversos riscos, podendo ser tanto riscos negativos quanto positivos, que afetam diretamente escopo, cronograma, custo e qualidade. Assim sendo, este documento tem como objetivo de definir como será mantido os riscos, para em sequência identificá-los e propor ações contra ou a favor.

### 2. Processo de gerenciamento dos riscos

O processo de gerenciamento dos riscos e a descrição das atividades estão disponíveis neste [link](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#processo-de-gest%C3%A3o-de-riscos).

### 3. Metodologia

Os riscos são definidos com base no conhecimento prévio dos gerentes de projeto em relação aos problemas comuns a projetos de *software* e no conhecimento específico do projeto adquirido pelos desenvolvedores e pela gerente sênior. A partir das informações obtidas, foi feita uma análise SWOT, apresentando forças, fraquezas, oportunidades e ameaças para o projeto.

![simulador-swot](https://github.com/simuladores-ea-ga/macauba-litio/wiki/img/swot.png)

### 4. Papéis e responsabilidades

O monitoramento e controle dos riscos será feito pela equipe de melhoria, os responsáveis são:

| Integrante | Papel |
| --- | --- |
| João Vitor Araujo | Gerente e Desenvolvedor do Projeto |
| Renata Soares | Gerente de Projeto |
| Victor Matias | Gerente de Projeto |
| Vítor Barbosa | Gerente e Desenvolvedor do Projeto |

### 5. Frequência de avaliação

Os riscos serão avaliados durante as reuniões da equipe de Gerência de Projeto com a Gerente Sênior que ocorrerão na [Fase de Ação do processo de MPS](https://github.com/simuladores-ea-ga/macauba-litio/wiki/Processo-de-MPS#fase-de-a%C3%A7%C3%A3o).

### 6. Categoria dos riscos

* **Técnico:** Riscos relacionados ao desenvolvimento técnico do _software_.
* **Planejamento:** Riscos advindos da falha no planejamento da equipe gerência de projeto da melhoria de processos.
* **Comunicação:** Riscos que surgem devido à falha de comunicação entre todos os _stakeholders_ do projeto.
* **Gerência:**  Riscos relacionados à uma gerência ineficaz, ou seja, que não esteja realizando o controle, o monitoramento e o planejamento do projeto de forma satisfatória.

### 7. Definições de probabilidade e impacto dos riscos

Para que seja possível qualificar os riscos é necessário definir critérios de probabilidade e impacto em diferentes níveis. Os pesos estipulados em cada um auxiliam na confecção da matriz de probabilidade e impacto.

#### 7.1 Probabilidade

|Probabilidade (P)| Intervalo | Peso |
|-----------------|---------|----|
|Muito Baixa| 0 <= P <=20%|1|
|Baixa| 20% < P <= 40%|2|
|Moderada| 40% < P <= 60%|3|
|Alta| 60% < P <= 80%|4|
|Muito Alta| 80% < P <= 100%|5|

#### 7.2 Impacto

|Impacto (I)|Descrição|Peso|
|-----------|---------|----|
|Muito Baixo|Quase que imperceptível ao projeto|1|
|Baixo|Pouca influência no desenvolvimento do projeto|2|
|Moderado|Notável ao projeto, mas sem grandes consequências|3|
|Alto|Dificulta o desenvolvimento do projeto|4|
|Muito Alto|Impossibilita o prosseguimento do projeto|5|

### 8. Matriz de probabilidade e impacto 

Abaixo é apresentado o resultado da intersecção entre os pesos atribuídos para a probabilidade e o impacto.

<table class="tg">
  <tr>
    <th class="tg-031e">P\I<br></th>
    <th class="tg-031e">Muito Baixo<br></th>
    <th class="tg-031e">Baixo</th>
    <th class="tg-yw4l">Moderado</th>
    <th class="tg-yw4l">Alto</th>
    <th class="tg-yw4l">Muito Alto</th>
  </tr>
  <tr>
    <th class="tg-yw4l">Muito Baixa</td>
    <td class="tg-5ex6">1</td>
    <td class="tg-5ex6">2</td>
    <td class="tg-5ex6">3</td>
    <td class="tg-5ex6">4</td>
    <td class="tg-5ex6">5</td>
  </tr>
  <tr>
    <th class="tg-yw4l">Baixa</td>
    <td class="tg-5ex6">2</td>
    <td class="tg-5ex6">4</td>
    <td class="tg-3fqx">6</td>
    <td class="tg-3fqx">8</td>
    <td class="tg-3fqx">10</td>
  </tr>
  <tr>
    <th class="tg-yw4l">Moderada</td>
    <td class="tg-5ex6">3</td>
    <td class="tg-3fqx">6</td>
    <td class="tg-3fqx">9</td>
    <td class="tg-3fqx">12</td>
    <td class="tg-3fqx">15</td>
  </tr>
  <tr>
    <th class="tg-yw4l">Alta</td>
    <td class="tg-5ex6">4</td>
    <td class="tg-3fqx">8</td>
    <td class="tg-3fqx">12</td>
    <td class="tg-pfso">16</td>
    <td class="tg-pfso">20</td>
  </tr>
  <tr>
    <th class="tg-yw4l">Muito Alta</td>
    <td class="tg-5ex6">5</td>
    <td class="tg-3fqx">10</td>
    <td class="tg-3fqx">15</td>
    <td class="tg-pfso">20</td>
    <td class="tg-pfso">25<br></td>
  </tr>
</table>

### 9. Prioridade

Com base na matriz na seção 8 é possível determina o nível de prioridade de cada risco como consequência dos intervalos definidos.

| Prioridade | Intervalo  |
|------------|------------|
|Baixa|1-5|
|Média|6-15|
|Alta|16-25|

### 10. Registro dos Riscos

#### 10.1 Riscos Negativos

| Causa   | Risco | Descrição  |  Impacto |
| :-: | :-: | :-: | :-: |
| Falha no planejamento | RN01 | Necessidade de trabalhar mais do que o planejado|Aumento do custo planejado |
| Escopo mal definido |RN02 | Mudança no escopo | Replanejamento das atividades |
| Desmotivação dos integrantes | RN03 | Membros desistirem da disciplina | Sobrecarga de trabalho  |
| Baixa qualidade no desenvolvimento do produto | RN04  |  Projeto não ter um bom desempenho | Baixa usabilidade |
| Gerente Sênior insatisfeita com o produto  | RN05 | O produto não atender às expectativas da Gerente Sênior | Projeto pode ser inutilizado |
| Gerente Sênior insatisfeita com a equipe | RN06 | A Gerente Sênior não estar satisfeita com o desempenho dos integrantes da equipe| Desgaste na equipe de desenvolvimento e consequentemente resultar em um produto de baixa qualidade que não atende às necessidades da Gerente Sênior.|

#### 10.2 Riscos Positivos

| Causa   | Risco | Descrição  |  Impacto |
|--------|-------|------------|----------|
| Motivação com o projeto desenvolvido | RP01 | Interesse do cliente evoluir o projeto | Continuidade do projeto |
| Alta produtividade da equipe | RP02 | Entregas antes do previsto | Tempo extra para revisar artefatos, melhorar código |

### 11. Análise e resposta aos riscos
|Risco|Probab.|Impacto|Prior.|Ação|Responsável|
|-----|-------|-------|------|----|-----------|
| RN01 | Baixa | Muito Alta | Média | Prevenir - Desenvolver processo de desenvolvimento | Gerentes de Projeto |
|RN02 | Baixa | Alta | Média | Prevenir - Realizar as atividades do processo de definição de requisitos dos _stakeholders_  | Gerentes de Projeto |
| RN03 | Moderada | Alta | Média |  Mitigar - Redefinir escopo e atividades entre os membros | Gerentes de Projeto |
| RN04 | Baixa | Muito Alta | Média | Mitigar - Executar testes de desempenho | Gerentes de Projeto |
| RN05 | Baixa | Muito Alta | Média | Prevenir - Definição de requisitos por meio de um processo e comunicação constante | Gerentes de Projeto |
| RN06 | Baixa | Muito Alta | Média | Prevenir - Executar atividades do processo de gerência de recursos humanos a fim de aprimorar o relacionamento entre eles | Gerentes de Projeto |
| RP01 | Alta | Muito Alta | Alta | Explorar - Executar atividades de motivação definidas no processo de gerenciamento de recursos humanos| Gerentes de Projeto |
| RP02 | Alta | Muito Alta | Alta | Melhorar - Fazer um planejamento baseado no desempenho dos integrantes ao decorrer do projeto | Gerentes de Projeto |

### 11. Referências Bibliográficas
* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: _Project Management Institute_, 2013.