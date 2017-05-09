### 1. Introdução

<p align="justify">Este documento tem por objetivo elucidar a gerência de configuração de software no contexto do desenvolvimento do simulador dos ciclos de vida da macaúba e do lítio, apresentando ferramentas, responsabilidades e políticas de uso de repositório.<p>

### 2. Objetivos

* __Manual de Configuração:__ Definir os requisitos de ambiente para executar o projeto, tanto para objetivos de desenvolvimento quanto para objetivos de utilização pelo usuário final.
* __Política de Uso do Repositório:__ Definir o fluxo de trabalho acerca do versionamento de código para os desenvolvedores dos simuladores.

### 3. Papéis e Responsabilidades

| Papel | Responsabilidade | Responsáveis |
| :-: | :-: | :-: |
| Desenvolvedor | Desenvolvedor os simuladores | João Vitor Araujo Moura, Igor Ribeiro Barbosa Duarte, Vítor Barbosa de Araujo |
| Gerentes de Configuração de Software | Gerenciar os processos relativos ao versionamento dos simuladores | João Vitor Araujo Moura, Renata Soares dos Santos, Victor Matias Navarro e Vítor Barbosa de Araujo |

### 4. Ferramentas

As ferramentas a serem utilizadas para gerir a configuração do software a ser desenvolvido estão listadas abaixo:
	
| Ferramenta | Descrição |
| :-: | :-: |
| Git | Sistema de controle de versão dos itens de configuração do simulador |
| Github | Plataforma responsável por hospedar o código do simulador |

<p align="justify">Ao longo do processo de desenvolvimento podem ser adicionadas novas ferramentas para incrementar a gestão da configuração do software desenvolvido, como ferramentas para realizar a integração contínua do jogo e outras ferramentas para realizar a automação da configuração do simulador.<p>

### 5. Políticas de uso do repositório

#### 5.1. Política de *branches*

Esta política é centrada no uso de três branches descritas abaixo:
* __*Master:*__ Responsável por conter o trabalho desenvolvido para grandes entregas e que já foi validado pela gerente sênior de projeto.
* __*Devel:*__ Responsável por conter cada nova funcionalidade desenvolvida assim que a mesma estiver completa.
* __*Issues:*__ Branch na qual ocorrerá o desenvolvimento das funcionalidades. Para cada história de usuário haverá uma branch correspondente.

#### 5.2. Política de *commits*
	
Os *commits* seguirão as seguintes recomendações:
* Um *commit* deve ser feito para cada componente funcional da funcionalidade descrita no nome da branch
* O título do *commit* deve começar com um verbo no imperativo indicando o escopo dele
* O título do *commit* não deve terminar com ponto final
* O título deve começar com letra maiúscula
* O título deve ter 50 caracteres ou menos. Caso seja necessário mais de 50 caracteres para expressar o que foi feito no *commit*, deve-se pular uma linha e escrever um pequeno resumo do que foi realizado

#### 5.3. Política de *issues*

As features do projeto serão agrupamento de *issues* que serão descritas por histórias de usuário. Essas histórias serão descritas no repositório do projeto pelo cadastro de *issues* que atendam à seguinte estrutura:

`Eu, como <papel>, desejo <issue> para que <benefício>.`

#### 5.4. Política de revisão de código

A aprovação e integração do código será feita a cada *pull request* da equipe de desenvolvimento para a *branch devel*. Os *pull requests* serão analisados pela equipe de desenvolvimento e o código será integrado à *branch devel* caso as seguintes condições forem satisfeitas:

* Não houver conflito com a *devel* atual
* A funcionalidade estiver completa ou o *bug* resolvido
* Nenhum novo *bug* aparente foi introduzido


