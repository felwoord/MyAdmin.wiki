Tela de cadastro de novo funcionario
Obs: eh necessario ter previamente cadastrado um cargo (linkar pagina cadastro -> cadastro de cargos)
Obs: mesma coisa pra empresa (cadastro -> cadastro de empresas e pessoas)
Obs: possivelmente eh preciso ter cadastro um setor previamente (cadastro -> Cadastro de Setor)
Obs: Valor Hora nao deve ser preenchido (linkar da onde vem o valor )

-Codigo
Id automatico
-Nome
-Empresa (linkar)
-Matricula
Numero da Matricula
-Cargo (linkar)
-Ativo (check box)
Marcar a check box se for um funcionario ainda ativo
-Socio (check box)
Marcar check box se for Socio
-Centro (nao esta sendo utilizado)
-Setor
Soh eh preenchido se o funcionario for exclusivo do setor a ser selecionado  (precisa cadastrar o Setor previamente)(linkar)
-Valor Hora
Campo nao deve ser preenchido, o salario do funcionario eh calculado pelo sistema mes a mes a partir do lancamentos na folha de pagamento (lancamentos -> Folha de Pagamento -> Funcionario -> Folha de Pagamento) (precisa ver se eh atualizado pelo sistema automaticamente no final do mes)


Botoes: 
Localizar (obs: botao de X da janela Localizar nao esta funcionando)
Alterar
Inserir
Anterior
proximo
excluir
listar 
imprimir - nao funciona
desfazer
salvar
sair


"Cadastro -> Cadastro de Funcionarios"

Para cadastrar um novo funcionario por completo, é necessario ter previamente cadastrado o seu respectivo cargo em [Cadastro de Cargos](https://github.com/felwoord/MyAdmin/wiki/Cadastro-de-Cargos), a empresa na qual ele trabalha em  [Cadastro de Empresa e Pessoas](https://github.com/felwoord/MyAdmin/wiki/Cadastro-de-Empresa-Pessoa), e, caso o funcionario tenha um Setor fixo, é necessario ter previamente cadastrado o mesmo em [Cadastro de Setor](https://github.com/felwoord/MyAdmin/wiki/Cadastro-de-Setor)

***
<div align="center">

   ![CadastroDeCargos](https://user-images.githubusercontent.com/23349197/131847152-32355937-67f4-4735-92bf-8941595c8f97.jpeg)
</div>

***

## A. ID
* ID do cargo. Preenchido automaticamente pelo sistema
## B. Nome
* Nome do Funcionario
## C. Empresa
* Funcoes exercida pelo cargo. [Cadastro de Empresa](https://github.com/felwoord/MyAdmin/wiki/Cadastro-de-Empresa)
## D. Matricula
* Numero da Matricula
## E. Cargo
* Cargo do Funcionario. [Cadastro de Cargos](https://github.com/felwoord/MyAdmin/wiki/Cadastro-de-Cargos)
## F. Ativo 
* Marcar essa opcao caso o funcionario esteja atualmente em contrato com a empresa
## G. Socio
* Marcar esssa opcao caso o funcionario cadastrado seja socio
## H. Centro
* -Esse campo nao esta mais sendo utilizado-
## I. Setor
* Selecionar setor para o funcionario caso ele seja exclusivo do setor. [Cadastro de Setor](https://github.com/felwoord/MyAdmin/wiki/Cadastro-de-Setor)
## J. Valor Hora
* Custo da hora do funcionario. Esse campo é calculado automaticamente pelo sistema no final do mes a partir dos lancamentos na folha de pagamento 

***

## 1. Localizar 
* Localizar funcionario pelo nome
## 2. Alterar
* Habilita os para alterar o funcionario selecionado.
## 3. Incluir
* Habilita os para adicionar um novo funcionario.
## 4. Anterior
* Seleciona o funcionario anterior
## 5. Proximo
* Seleciona o proximo funcionario
## 6. Excluir
* Exclui o funcionario selecionado
## 7. Listar
* Lista todos os funcionarios cadastrados
## 8. Imprimir
* -Funcao Indisponivel-
## 9. Desfazer
* Sai da funcao atual. Habilitado quando dentro da funcao "Alterar" e "Incluir"
## 10. Sair
* Fecha a janela atual
