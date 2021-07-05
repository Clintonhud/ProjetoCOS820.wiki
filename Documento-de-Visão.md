# 1 INTRODUÇÃO

## 1.1 Objetivo
Desenvolvimento de sistema para acompanhar a inscrição dos candidatos para o processo de seleção dos cursos oferecidos pela instituição de ensino.

## 1.2 Escopo
O sistema de cadastro de candidatos auxiliará a equipe de seleção na organização do envio de documentos que serão necessários para o processo de inscrição nos cursos. Após o envio, os dados serão checados e validados pelo sistema.

Lista de documentos/dados que serão aceitos:
- Dados Pessoais
- Formação Superior 
- Experiência profissional
- Docência e outros documentos

O projeto deverá implementar um “Process Aware Information System” seguindo a metodologia SCRUB e o desenvolvimento do sistema será no ambiente do Camunda com JHipster

Marcos do projeto:<br>
21/06 Entrega - Iteração 1 (Requisitos)<br>
05/07 Entrega - Iteração 2 (Implementação)<br>
19/07 Entrega - Iteração 3 (Introdução de Conceitos de KIP)

# 2 CONTEXTO DO NEGÓCIO

## 2.1 Relato do Problema
A solução proposta está ligada ao processo de inscrição para o ingresso em um dos cursos fornecidos pela PESC-UFRJ.

A cada trimestre, a Universidade Federal do Rio de Janeiro, juntamente com os grupos e áreas de pesquisa que a compõem, formalizam a chamada para novos alunos ingressantes para as áreas de mestrado e doutorado. As vagas para cada área variam de  acordo com a necessidade e disponibilidade de cada corpo docente responsável por uma determinada área de pesquisa.

O processo para a seleção inicia com a inscrição do candidato a vaga desejada, onde são solicitados uma grande quantidade de informações sobre o candidato, onde, com base nessas informações são avaliados se a inscrição pode ser efetivamente validada e confirmada.

Buscando tornar o processo simples e normativo, este projeto se direciona a modelar e construir um sistema base para a formalização desse processo, atuando com ferramentas específicas para a modelagem de processos, assim como a utilização do _Business Process Model and Notation_ (BPMN), fornecendo o fluxo de ações necessárias para construção do mesmo.

## 2.2 Processo de Negócio
As etapas para conclusão deste tipo de processo de seleção estão descritas na Figura 1 e na Figura 2, apresentando as etapas que compõem o fluxo de execução do processo de inscrição de novos alunos. Ressalta-se que as etapas descritas inicialmente na Figura 1, estão associadas a um fluxo normativo simples, onde estão descritas apenas as Tasks básicas, para que haja o entendimento e implementação básica do processo descrito.

![Figura 1 -  Modelagem do Processo apenas com Tasks básicas](https://github.com/Clintonhud/ProjetoCOS820/blob/main/Processo%20SCRUB%20para%20Disciplina/SelecaoPesc_v2.9.png)
:---:
**Figura 1 -  Modelagem do Processo apenas com Tasks básicas**

Para a Figura 2, foram acrescidos componentes mais específicos, que detalham o processo como a tomada de decisão e tarefas realizadas pelo próprio sistema, ou seja, os gateways e services tasks respectivamente, que agregam eficiência no processo decisório do problema proposto.

![Figura 2 - Modelagem do Processo com gateways e Services Tasks](https://github.com/Clintonhud/ProjetoCOS820/blob/main/Processo%20SCRUB%20para%20Disciplina/SelecaoPesc_v3.png)
:---:
**Figura 2 - Modelagem do Processo com gateways e Services Tasks**

## 2.3 Riscos Identificados
A tabela a seguir apresenta os riscos identificados nessa etapa. Vale ressaltar que a relação de riscos do projeto deve ser revisitada durante todas as etapas do mesmo:

| Descrição do Risco | Possível Solução  | Probabilidade | Impacto |
| --- | --- | :---: | :---: |
| Atraso nas entregas | Reunião de acompanhamento do projeto diariamente. | baixa | grave |
| Criação do ambiente de desenvolvimento | Testar as configurações do camunda, jhipster e o docker.  Realizar suporte com o professor Toacy para configuração do ambiente.| baixa | grave |

# 3 STAKEHOLDERS DO PROJETO

## 3.1 Papéis e Responsabilidades
Neste tópico serão apresentados e descritos as partes envolvidas no projeto e suas respectivas responsabilidades.

| Papéis| Responsabilidades|
| --- | --- |
| Líder do Projeto | - Orientar a equipe do projeto na execução das atividades;<br> - Representar o cliente no desenvolvimento do projeto;<br> - Avaliar os avanços no projeto; |
| Analista de Requisito| - Definir o escopo do sistema;<br> - Definir e modelar o processo;<br> - Definir as características do sistema;<br> - Documentar e atualizar os artefatos do projeto; |
| Arquiteto de Software | - Definir a arquitetura a ser utilizada no desenvolvimento do projeto; |
| Desenvolvedor | - Desenvolver o sistema;<br> - Realizar o tratamento dos eventuais problemas de execução do sistema; |
| Testador | - Realizar os testes das funcionalidades do sistema;<br> - Apresentar relatórios dos erros ou falhas identificadas. |


## 3.2 Relação dos Stakeholders

| Profissional | Área da Pesquisa | Função |
| :---: | :---: | :---: |
| Toacy | Engenharia de Software | Líder de Projeto/Arquiteto de Software |
| Clinton | Engenharia de Software | Analista de Requisito |
| Mariano | Engenharia de Software | Analista de Requisito |
| Paulo | Análise de Redes Sociais | Desenvolvedor |
| Tales | Engenharia de Software | Testador |

# 4 VISÃO GERAL DO PRODUTO

## 4.1 Interfaces do Produto
O sistema que está sendo desenvolvido não fará interface com outros sistemas.

## 4.2 Resumo das Capacidades

| Benefícios para o Cliente | Característica(s) que suporta o benefício |
| --- | --- |
| Acompanhamento pelo site da situação dos candidatos cadastrados. | Conforme o candidato for realizando as etapas do cadastro, a situação será atualizada. |
| Banco de dados de documentos digitalizados dos candidatos. | No cadastro de documentação e formação o sistema salva as informações na base de dados podendo ser usado posteriormente em outros sistemas. |

# 5 CARACTERÍSTICAS DO PRODUTO

**<Funcionalidade 1>** Informar dados pessoais do candidato;
Descrição: A funcionalidade terá como objetivo o cadastro das informações pessoais dos candidatos.

**<Funcionalidade 2>** Informar Formação Superior do candidato;
Descrição: A funcionalidade terá como objetivo o cadastro das informações escolares dos candidatos necessários para serem admitidos na seleção.

**<Funcionalidade 3>** Informar Experiência Profissional do candidato;
Descrição: A funcionalidade terá como objetivo o cadastro das informações profissionais  dos candidatos necessários para serem admitidos na seleção.

**<Funcionalidade 4>** Informar Docência;
Descrição: A funcionalidade terá como objetivo o cadastro das informações docência  dos candidatos necessários para serem admitidos na seleção.

**<Funcionalidade 5>** Informar Outras Informações;
Descrição: Funcionalidade que terá como objetivo apresentar um texto livre para o candidato informar.

**<Funcionalidade 6>** Validar Informações;
Descrição: Funcionalidade responsável por validar todas as informações cadastradas anteriormente pelos candidatos: Dados Pessoais, Formação, Experiência profissional e Docência.

**<Funcionalidade 7>** Realizar Candidatura;
Descrição: A funcionalidade terá como objetivo o cadastro do candidato nos cursos oferecidos pela instituição:

**<Funcionalidade 8>** Informar homologação;
Descrição: Funcionalidade responsável por informar a homologação do candidato nos cursos oferecidos obedecendo todos os critérios para a seleção.

# 6 RESTRIÇÕES
Para se candidatar ao processo seletivo, o candidato deverá comprovar formação superior.
O sistema deverá rodar nos principais navegadores do mercado.

## 6.1 Linguagem de Programação
O projeto deverá implementar um “_Process Aware Information System_”, a linguagem de programação será no ambiente do Camunda com JHipster e JAVA.

# 7 PRECEDÊNCIA E PRIORIDADE
O sistema deverá seguir a seguinte ordem de precedência para cadastrar os candidatos nos sistema:
1. Cadastrar os Dados Pessoais
2. Informar a Formação Superior
3. Informar a Experiência Profissional
4. Informar a Docência
5. Outras informações

# 8 OUTROS REQUISITOS DO PRODUTO (REQUISITOS NÃO FUNCIONAIS)

## 8.1 Requisitos do Sistema
* O sistema deverá ser desenvolvido em plataforma web com acesso a qualquer tipo de dispositivo móvel.
* Disponibilidade de 24 horas por dia nos 07(sete) dias por semana.
* O sistema deverá ser capaz de executar pelo menos uma centena (100) de instâncias de processo por segundo;
* O projeto deverá ser acompanhado pelo GitHub.

## 8.2 Requisitos de Performance
Não existem requisitos de performance para o projeto.

# 9 APROVAÇÂO

Rio de Janeiro, 20 de Junho de 2021.




