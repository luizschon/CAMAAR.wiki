# Sprint 1 - Grupo 3
## CAMAAR
### Integrantes
- Ana Paula Oliveira da Nóbrega Costa - 190142120
- Luiz Carlos Schonarth Junior - 190055171
- Pedro Fernandes  - 180108069
- Plínio Candide Rios Mayer - 180129562
- Atila Araujo Lobo - 190103035

### Escopo:
Sistema para avaliação de atividades acadêmicas remotas do CIC.
O objetivo é a criação de um formulário interativo que possibilite aos alunos a avaliação de sua turma
#### Scrum Master:
Pedro Fernandes
#### Product Owner:
Luiz Carlos Schonarth Junior

### Stackholders do projeto:
- Patrocinadora - Genaina
- Cliente - Marcus Vinícius Lamar
- Equipe do projeto - Mateus Luis Oliveira, Gabriel ligoski, Gustavo Rodrigues Gualberto, Thiago Elias dos Reis, Felipe Farias da Costa

### Gitflow
#### Politica de branching:
Uma branch é criada a partir da branch original seguindo o padrão `feature/<identificaçãoFeature>` para novas features e `bugfix/<identificaçãoBug>` para correção de erros. 
![](https://cdn.discordapp.com/attachments/954452929102876695/954518222936342588/unknown.png)

### Features:
1. Lista de questionários disponíveis para serem respondidos:
	 - Eu como aluno quero entrar na tela de questionários a fim de acessar os questioários disponíveis (3 pontos)
		- Ana Paula Costa
		- Pedro Fernandes
2. Questionário com listas de perguntas separados por disciplina:
	- Eu como aluno quero clicar em um questionário a fim de responder às perguntas desse questionário (5 pontos)
		- Plínio Candide Rios Mayer
		- Atila Araujo Lobo
3. Edição de questionário ja preenchido:
	- Eu como aluno quero clicar em um questionário que já respondi a fim de editar minhas respostas (5 pontos)
		- Atila Araujo Lobo
		- Ana Paula Costa
4. Adição de disciplina ao questionário durante a resposta:
	- Eu como aluno quero adicionar mais uma turma ao meu questionário a fim de responder perguntas sobre ela (3 pontos)
		- Pedro Fernandes
		- Luiz Carlos Schonarth Junior
5. Submissão de questionário:
	- Eu como aluno quero enviar as respostas do meu questionario a fim de finalizar minha avaliação (3 pontos)
	  - Plínio Candide Rios Mayer
		- Luiz Carlos Schonarth Junior

### Regras de Negócio:
1. Lista de questionários disponíveis para serem respondidos:
	- Se trata de uma tela onde estão listadas todos o questionários disponíveis para serem respondidos pelos alunos;
	- O aluno pode clicar em algum questionário para começar a respondê-lo caso seja a primeira vez, ou editar caso já o tenha respondido.
2. Questionário com listas de perguntas separados por disciplina:  
	- O aluno deve aceitar um termo de consentimento e inserir sua matrcula antes de iniciar o questionário;
	- O aluno escolhe uma disciplina e é apresentado para ele uma lista de perguntar para serem respondidas.
3. Edição de questionário ja preenchido:
	- O aluno deve clicar em "editar" no página que lista os questionários disponíveis e lhe é mostrado as disciplinas que ele avaliou anteriormente no questionário
	- O aluno escolhe uma disciplina e é apresentado para ele a lista de perguntas com as respostas previamente enviadas e pode edita-las;
4. Adição de disciplina ao questionário durante a resposta:
	- Ao clicar em "Adicionar uma disciplina", é apresentado ao aluno uma nova lista de perguntar à serem respondidas para a disciplina adicionada.
5. Submissão de questionário:
	- Ao clicar em enviar, as respostas ao questionário são salvas e o aluno é redirecionado para a tela com a lista de quiestionários
