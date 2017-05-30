### 1. Introdução

#### 1.1. Finalidade

Este documento tem como objetivo elucidar os aspectos relacionados aos requisitos não funcionais dos simuladores de ciclo de vida.

#### 1.2. Escopo

Os requisitos descritos neste documento referem-se aos simuladores de ciclo de vida desenvolvidos através da colaboração de estudantes de Engenharia de Software com a professora de energia Maria Vitória.
Esses simuladores tem por objetivo introduzir conceitos relacionados ao conteúdo das disciplinas de Engenharia e Ambiente e Gestão Ambiental de forma lúdica, para aumentar o aproveitamento das matérias por parte dos alunos.

#### 1.3. Referências

**Simuladores EA/GA**. Disponível em: <https://github.com/simuladores-ea-ga/macauba-litio>

#### 1.4. Visão Geral

O documento está dividido nos seguintes tópicos:
* Usabilidade: discorre sobre os aspectos relacionados à facilidade do uso e feedback do software para o usuário.
* Suportabilidade: discorre sobre as configurações de ambiente necessárias para executar o software.
* Restrições de Design: discorre acerca dos elementos visuais disponíveis no software.

### 2. Usabilidade

#### 2.1. Mensagens de Erro

Por se tratar de um jogo com intenção de introduzir conceitos acadêmicos, é necessário um feedback ao usuário caso o mesmo esteja optando por caminhos errados durante a execução do simulador.
Isso é, caso o jogador esteja tentando montar o ciclo de vida da macaúba e do lítio de forma errônea, aparecerá um feedback visual indicando o erro para que o mesmo possa refletir sobre o processo e melhorar suas escolhas.

### 3. Suportabilidade

#### 3.1. Suportabilidade para diferentes sistemas operacionais
 
O software poderá ser executado tanto no sistema operacional Windows quando no sistema operacional Linux e derivados, contanto que estes contenham as bibliotecas necessárias para a execução do mesmo.
 
#### 3.2. Suportabilidade para uso offline
 
Pelo fato de não haver nenhuma funcionalidade online até o presente momento, o software poderá ser executado unicamente no modo offline, isto é, não necessitando de uma conexão ativa com a internet durante sua execução.


### 4. Restrições de design

#### 4.1. Compatibilidade
 
O simulador deverá ser construído tendo como base a familiarização do usuário com os elementos que os softwares do gênero contém, isto é, a disposição dos elementos e ações que o usuário irá realizar não deverão se desviar do padrão definido para os softwares do gênero (no caso, o gênero deste software está relacionado a simuladores/jogos)
 
#### 4.2. Aparência Geral
 
O simulador deve manter uma consistência na sua interface entre as diversas telas que o compõem, de modo que a experiência do usuário se mantenha no mesmo nível durante toda a utilização do software.
