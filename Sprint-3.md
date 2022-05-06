# Sprint 3 - Grupo 3

## Integrantes
- Ana Paula Oliveira da Nóbrega Costa - 190142120
- Luiz Carlos Schonarth Junior - 190055171
- Pedro Fernandes - 180108069
- Plínio Candide Rios Mayer - 180129562
- Atila Araujo Lobo - 190103035

## ABC Score

Foi utilizada a gema `rubycritic` para analisar estaticamente o código e gerar relatórios a respeita da qualidade do _software_ desenvolvido.

Para essa Sprint, foi definido um `ABC Score < 20` como objetivo de refatoração do código desenvolvido.

Usando a ferramenta, é possível gerar um relatório a respeito do código prévio à refatoração, onde podemos observar que alguns arquivos ultrapassam os limites definidos de complexidade: 

![rubycritic-before](https://user-images.githubusercontent.com/67851507/167054993-24bc9144-0c17-434d-b3c8-5d04dccfbf99.png)
  
Após a refatoração do código removendo métodos inutilizados e removendo duplicação de código nos arquivos `surveys_controller.rb` e `survey_answers_controller.rb`, o resultado final possui complexidade abaixo de 20 pontos em todos os arquivos: 

![rubycritic](https://user-images.githubusercontent.com/67851507/167055193-20bec11b-e3b9-4247-aaff-c0acb12f0edb.png)

Para gerar esses relatórios dentro do repositório, basta usar o comando:
```
$ cd backend && rubycritic app
```

## Cobertura de testes

Para testar as _models_ e _requests_ no framework do Rails, foi usanda a gema `rspec`. Ao final da implementação de testes para as _models_ e _requests_ criadas para a implementação das features, a estrutura de pasta dos testes foi a seguinte:

![tests](https://user-images.githubusercontent.com/67851507/167055685-7cecc0ff-0ea3-4224-b4c2-832d053484df.png)

O teste de cobertura, por sua vez, foi feito com a gema `simplecov`. O resultado final dos testes `rspec` usando a gema `simplecov` foi o seguinte:

![coverage](https://user-images.githubusercontent.com/67851507/167055795-b8efcdb8-051c-4e8b-96a9-d7500292d618.png)

## Happy Path e Sad Path nas features do Cucumber

Devido à incovenientes durante o desenvolvimento do projeto final da disciplina, os testes de integração não foram implementados no _frontend_ da aplicação.

## Documentação do código

A documentação do código em HTML foi gerada pela gema `rdoc`. O arquivo `Rakefile` foi modificado para tornar o uso dessa ferramenta mains simples, sendo necessário usar apenas o comando `rake rdoc` para gerar o HTML contendo a documentação. 

No repositório onde o projeto foi desenvolvido, a documentação pode ser encontrado no caminho `/backend/html/index.html`.