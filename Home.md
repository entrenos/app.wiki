# 1 INTRODUÇÃO
Esta seção tem por objetivo documentar o projeto referente ao trabalho de conclusão da disciplina de Engenharia de Software do curso de Análise e Desenvolvimento de Sistemas da Faculdade Cesusc. Nas próximas seções, serão apresentados os principais problemas que motivaram a realização desse trabalho, a ferramenta de planejamento estratégico (Business Model Canvas), a visão geral da solução, e a descrição dos principais usuários da ferramenta.



## 1.1  MOTIVAÇÃO
Esta seção descreve a situação atual do negócio a ser explorado pelo projeto e o impacto que a nova solução irá prover.


| O problema é...      | Falta ou má comunicação entre responsáveis com relação aos dependentes. Pretende-se diminuir ou acabar com equívocos, brigas, falta de participação dos responsáveis na vida dos dependentes, mesmo que separados. |
| ---------------      | -------------------------------------------------------------------------------------------------- |
| Que afeta...         | Responsáveis (pais) pela falta de participação e informações dos dependentes. Dependentes (filhos) pela distância e não convivência diárias com um ou ambos os responsáveis, se sente abandonado com a falta de presença dos responsáveis.|                                           
|                      |                                                                                                    |
| O impacto disto é... | Ausência, discussões e distanciamento.                                                    |
|                      |                                                                                                    |
| A solução seria...   | Agenda dos dependentes compartilhada, documentação dos dependentes compartilhada, financeiro relacionado exclusivamente ao dependente compartilhada e acordos entre os responsáveis dos dependentes. Aplicativo mobile com agenda, bloco de notas e um repositório de documentos compartilháveis de fácil acesso.                                                                                             |


## 1.2  BUSINESS MODEL CANVAS
Esta seção apresenta o Business Model Canvas, mais conhecido como Canvas, uma ferramenta de planejamento estratégico formatada em nove blocos, que permite desenvolver, discutir e visualizar o modelo de negócio relacionado ao projeto proposto. Neste sentido, são apresentadas algumas sugestões de operação e geração de valor do negócio ao mercado, e de mapeamento de possíveis fluxos e processos.

![Modelo de Negócio Canvas Entre Nós](https://user-images.githubusercontent.com/105894262/175191454-eba4d511-dfe2-4c77-bfcd-7a90c38c5c44.jpg)


## 1.3 VISÃO GERAL DA SOLUÇÃO
Esta seção apresenta de maneira detalhada as principais ideias do projeto a ser desenvolvido, destacando as principais funcionalidades que caracterizam o sistema.
* É proposto o desenvolvimento de um aplicativo mobile que vai unificar em uma só ferramenta a agenda do dependente (aulas extras, consultas, aniversários,..), arquivo em nuvem dos seus documentos (RG, CPF, carteira do convênio médico, carteira estudantil,...), Bloco de notas (acordos entre os responsáveis), gastos que cada responsável teve com o dependente em comum e Bibliografia médica do dependente. Todos estas ferramentas em um único aplicativo que separa a responsabilidade, melhora a comunicação e a visualização das responsabilidade de cada responsável.

# 2 DETALHAMENTO DO PROCESSO DE DESENVOLVIMENTO DE SOFTWARE
Esta seção descreve as diversas fases, tarefas e atividades que compreendem o desenvolvimento do produto de software. Um processo é um conjunto estruturado de atividades necessárias para desenvolver um sistema de software.
![10x10](https://user-images.githubusercontent.com/105894262/175450517-4972dc78-f71c-4b0a-b304-3ad45f7cb81a.jpg)

# 3 ESTRUTURA ANALÍTICA DO PROJETO
Esta seção descreve a EAP (Estrutura Analítica do Projeto), uma subdivisão hierárquica do trabalho do projeto em partes menores, mais facilmente gerenciáveis. Nela, está organizado o que deve ser feito para produzir as entregas do projeto.

![EAP_EntreNos](https://user-images.githubusercontent.com/105894262/175172539-de85a81a-d9d7-48c2-9654-9ea83def3d18.jpg)



# 4 CRONOGRAMA INICIAL
Esta seção apresenta um cronograma inicial para o projeto, destacando quais serão os principais marcos do projeto, o que conterão e quando eles ocorrerão.

| **Fases/Marcos do Projeto** | **Entregáveis** | **Data de Início Prevista** | **Data de Término Prevista** |
| --------------------------- | --------------- | --------------------------- | ---------------------------- |
| Comunicação/Iniciação do Projeto              | Ideia, HTML     | Início 1º Semestre (Ago/21) | Final 1º Semestre (Dez/21)   |
| Planejamento                | Canvas/Esp. de Req. de Negócio | Início 2º Semestre (Mar/22) | Final 1º Semestre (Jul/22)|
| Modelagem                   | Prototipo Figma | Início 3º Semestre (Ago/22) | Final 3º Semestre (Dez/22)|
| Construção/Codificação      | Início App      | Início 4º Semestre (Mar/23) | Final 4º Semestre (Jul/22)|
| Codificação/Teste           | App      | Início 5º Semestre (Ago/23) | Final 5º Semestre (Dez/23)|
| Implantação                 | App             | Início 6º Semestre (Mar/24) | Final 6º Semestre (Jul/24)|

 

# 5 ESPECIFICAÇÕES DE REQUISITOS
Esta seção descreve, de forma organizada os itens que caracterizam a finalidade de uso do sistema como, por exemplo, os atores, os requisitos funcionais (RFs), os requisitos não funcionais (RNFs), as regras de negócio (RNs), as mensagens do sistema (MSGs), os requisitos adiados e o diagrama de casos de uso. O objetivo do documento é fornecer aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação da aplicação.
A prioridade de cada RF e RNF pode ser classificada como “essencial”, “importante” e “desejável”, de acordo com a descrição abaixo:
•	Essencial: Um RF ou RNF essencial, se não for atendido, impede que a aplicação entre em funcionamento. RFs ou RNFs essenciais são imprescindíveis, isto é, têm de ser implementados impreterivelmente.
•	Importante: Se um RF ou RNF importante não for atendido, a aplicação pode até entrar em funcionamento, mas de forma não satisfatória. RFs ou RNFs importantes deveriam ser implementados, mas, se não forem, não impedirão a implantação e utilização da aplicação.
•	Desejável: Um RF ou RNF desejável, por fim, é aquele cuja ausência de implementação não compromete a operacionalização da aplicação, isto é, a aplicação pode funcionar de forma satisfatória mesmo sem sua implementação. Esses RFs ou RNFs podem ser deixados para versões posteriores da solução, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

## 5.1 ATORES
Esta seção apresenta cada ator que desempenha um papel particular de usuário da aplicação.


Ator | Descrição
-- | --
Adrian | adulto, trabalha no serviço público e divorciado. Teve x filho(s) com Jeniffer.
Jeniffer | adulta, advogada, e divorciada. Responsável de x filho(s) com Adrian.


## 5.2 REQUISITOS FUNCIONAIS
Esta seção apresenta as necessidades, características ou funcionalidades esperadas nos processos que são atendidos pelo software proposto.


 * [RF001] Inserir dados em um formulário
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável

Ator(es): | Adrian e Jeniffer.


 * [RF002] Comunicar-se com o outro responsável
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável

Ator(es): | Adrian e Jeniffer.



 * [RF003] Elaborar relatórios
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável

Ator(es): | Adrian e Jeniffer.


 * [RF004] Alterar informação de um registro
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável

Ator(es): | Adrian e Jeniffer.

 * [RF005] Consultar registros e documentos
--
Prioridade: | ☐ | Essencial | X | Importante | ☐ | Desejável
Ator(es): | Adrian e Jeniffer.


## 5.3 REQUISITOS NÃO FUNCIONAIS
Nesta seção, estão especificados os requisitos não funcionais ou atributos de qualidade que não estão diretamente relacionados à funcionalidade de um sistema.


 * [RNF001] Desempenho
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF002] Disponibilidade
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF003] Segurança
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF004] Usabilidade
--
Prioridade: | ☐ | Essencial | X | Importante | ☐ | Desejável


 * [RNF005] Compatibilidade
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF006] Padrão
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF007] Legal
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF008] Confiabilidade
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF009] Interface de comunicação
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


 * [RNF010] Documentação
--
Prioridade: | X | Essencial | ☐ | Importante | ☐ | Desejável


## 5.4 REGRAS DO NEGÓCIO
Esta seção apresenta as regras de negócio, que são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional.


 * [RN001] Benefícios oferecidos
--
Prioridade: | ☐ | Essencial | ☐ | Importante | X | Desejável


 * [RN002] Estabelecimento de prioridades
--
Prioridade: | ☐ | Essencial | X | Importante | ☐ | Desejável


# 6 DIAGRAMA DE CASOS DE USO
Essa seção apresenta todos os requisitos funcionais da aplicação, especificados como casos de uso.

![Diagrama de Classe Entre Nós](https://user-images.githubusercontent.com/105894262/175443390-e357d79d-946e-487d-97ab-5cac522b0cb3.jpg)


# 7 REFERÊNCIAS
* https://www.google.com/search?q=processo+de+desenvolvimento+de+software+exemplo&hl=pt-BR&sxsrf=ALiCzsajxDG5qUz8aBd3xJSkRcbReMu9wg:1656036193503&source=lnms&tbm=isch&sa=X&ved=2ahUKEwiu0LHI_8T4AhUOuZUCHcVxCLAQ_AUoAXoECAEQAw&biw=1920&bih=912&dpr=1&safe=active&ssui=on#imgrc=4h_pk5PhcSToSM
* https://classroom.google.com/u/1/c/NDY3NTExMjgzNDE1
* https://astahblog.com/category/diagram/
*https://sebraecanvas.com/#/
* https://www.google.com/search?q=persona+software&bih=912&biw=1920&hl=pt-BR&sxsrf=ALiCzsYhDJDMolHdJ0KPt70eH_2lxgtGqQ%3A1656038340352&ei=xCO1YriEFZyr1sQPjPyV0AQ&oq=persona+soft&gs_lcp=Cgdnd3Mtd2l6EAEYADIFCAAQgAQyBQgAEMsBMgUIABDLATIFCAAQywEyBggAEB4QFjIGCAAQHhAWMgYIABAeEBYyBggAEB4QFjIGCAAQHhAWMgYIABAeEBY6BAgjECc6CwgAEIAEELEDEIMBOgsILhCABBCxAxCDAToICAAQsQMQgwE6BAgAEAM6BAguEEM6CggAELEDEIMBEEM6BAgAEEM6CgguEMcBENEDEEM6DgguEIAEELEDEIMBENQCOgcILhCxAxBDOggIABCABBCxAzoLCC4QgAQQsQMQ1AI6BwgAELEDEEM6CAguEIAEELEDOg0IABCABBCxAxBGEPkBOggILhCABBDUAjoFCC4QgAQ6BwgAEAoQywFKBAhBGABKBAhGGABQAFiLJWDMOGgAcAB4AIABxgGIAbUOkgEEMC4xMpgBAKABAcABAQ&sclient=gws-wiz&safe=active&ssui=on