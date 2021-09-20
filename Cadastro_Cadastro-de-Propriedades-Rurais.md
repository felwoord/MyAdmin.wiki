Obs: todas as abas exibem informacoes do Fundo Agricola selecionada na Aba Geral.

-- Aba Geral --

-Codigo
id
-Numero
Codigo da propriedade dado pela empresa
-Proprietario
Nome do proprietario
-CPF (se tiver)
-CNPJ (se tiver)
-Empresa (previamente cadastrada)(linkar)
-Tipo 
Tipo da terra (Arrendada ou propria)
-Distancia da sede (km)
-Distancia Usina (km)
-Bloco
-Telefone
-Telefone
-Telefone
-Ativo (check box)
Se terra ainda esta sendo usada
-CNPJ para nota fiscal
CNPJ para usar na nota fiscal
-Municipio 



Botoes:
Localizar (Busca pelo numero da propriedade) (botao x nao funciona)
Editar 
Incluir
ANterior
Proximo
Excluir
Listar
Imprimir (nao funciona)
Desfazer
Salvar
Sair


-- Aba Contratos -- 
Lista dos contratos de arrendamentos da area selecionada

Em Vigencia (option group) - contratos em vigencia
Vencidos (option Group) - contratos vencidos

Campo Valor -> descobri finalidade

botao Enviar Contrato -> Fazer upload do arquivo digital do contrato(local) para nuvem.
botao Ver -> Visualiza o arquivo do contrato na nuvem

=>Duplo click no contrato abre a tela Conta Bancaria do Contrato XXXX

 ** Tela Conta Bancaria do Contrato XXXX**
obs: essa mesma tela aparece em Contas Pagar/Receber -> Contas a Pagar -> Baixar Debitos -> Botao Mostrar Contas Fundo Agricola

Contas cadastradas -> lista das contas cadastradas para fazer o pagamento do contrato (essas contas aparecem em contas a pagar para facilitar o pagamento do contrato)

Botao Deltar Conta -> deleta conta selecionada
Botao Alterar -> altera conta selecionada

Campos:
Banco -> Banco da conta (Cadastrado diretamente do banco de dados)
Agencia -> numero da agencia
Conta -> numero da conta
Tp -> Tipo da conta (Preencher com "C" ou "P" ) (Conta corrente ou Conta Poupanca) 
CPF -> CPF do titular
Nome -> Nome do Titular
Campo sem label -> ID
Valor -> valor pra ser transferido pra essa conta
 ** Fim Tela Conta Bancaria do Contrato XXXX**


Botao Incluir -> Adiciona um novo contrato de arrendamento (abre tela Cadastro de Contrato de Arrendamento)

 **Tela Cadastro de contrato de Arrendamento**
BR - Codigo da propriedade dado pela empresa
Tipo - Arrendada ou Arrendada PU (Pagamento Usina) (a usina que faz o pagamento da Usina)
Aditivo - Marcar se estiver cadastrando um contrato em cima de um contrato ja existente
Data Inicial - 
Data Final -
Pagamento (Ton/Aql)
Pagamento (Valor/Aql)
Valor total - 
Safra Inicial - ano da safra
Anos - total de anos que vai fazer o pagamentos

Selecao do Ciclo -  Precisa Estar previamente cadastro (Aba Ciclos -> Botao Incluir) ou voltar aqui e editar depois de cadastrar o ciclo

Depreciacao do contrato -> depreciacao do custo do arrendamento em cima dos cortes que vao acontecer durante o periodo do contrato 
Safra inicial - Ano da safra
Anos -> em quantos vai ser depreciado
Botao Depreciar o valor do contrato -> Realiza a acao da depreciacao e eh desabilitado em seguida!

Botao Salvar
Botao Cancela
 **FIM Tela Cadastro de contrato de Arrendamento**

Botao Excluir -> Exclui o contrato


-- Aba Propriedades --
Lista da propridades inclusas na propriedade selecionada

Botao Incluir/Editar abre a janela pra adicionar/Editar um CCIR

 ** Janela de Adicionar/Editar CCIR **
BR - Codinome do Fundo Agricola
Contrato - Contrato vinculado ao CCIR
CCIR - Certificado de Cadastro do Imóvel Rural
NIRF - Número do Imóvel na Receita Federal
Area Total (ha) - Area Total da propriedade em hectare
Area Plantada (ha) - Area utilizada na propriedade em hectare
% - porcentagem utilizada da area total, preenchido automaticamente pelo sistema
Latitude - Coordenada Geografica da propriedade
Longitude - Coordenada Geografica da propriedade
Propriedade - Nome da propriedade
Municipio -
Matriculas -Numero da(s) matricula(s)
N CAR - Numero do Cadastro de Ambiental Rural
Contrato esta registrado - Sim (contrato esta registrado), Nao (contrato existe mas nao esta registrado no cartorio), Sem registro (contrato nao foi feito ainda)

  ** Fim janela Adicionar/Editar CCIR **

Botoes Excluir - Exlcui CCIR selecionado
Botao Sair -

 -- Aba Parcelas -- 
Lista das parcelas de pagamentos referentes ao(s) contrato(s) do fundo agricola. As parcelas sao geradas a partir dos contratos cadastrados na Aba Contratos 

Botao editar - Abre uma janela para editar a parcela 
botao excluir - Exclui parcela selecionada

 -- Aba Comentarios --
Nao esta funcionando 

 -- Aba Foto Satelite --
Nao esta funcionando

 -- Aba PDF --
sera removida

 -- Aba Quadra -- 
Lista das Quadras cadastradas. No inicio de um novo ciclo eh necessario deletar as quadras e re-cadastrar as quadras.
Ativas/Inativas (Option Group) - mostra as quadras ativas ou inativas

botao incluir/editar - abre janela ˜Incluir/Editar Quadra˜

 ** Janela Incluir/Editar Quadra **
Area - Codinome do Fundo Agricola (BRXXXX)
Quadra - codigo da quadra
Cultura - Cultura que sera plantada na quadra
Cana Plantada - Tipo de cana a ser plantada (sera mudado para Tipo da Cultura)
Estagio - Estagio da safra
Safra - Ano da safra
Hectares - Area da quadra em hectares
Setor - Qual o setor que a quadra esta
Varidade - Variedade da Cultura
Solo - Tipo do solo 
Tipo da colheita - Manual ou Mecanizada
Obs - Campo para observacao sobre a quadra
Ciclo - Ciclo atual do plantio. Eh preciso ter cadastrado o ciclo previamente na Aba Ciclos. Para realizar edicao nesse campo, eh necessario fazer uma atualizacao manual (direto no banco de dados)
Ativo (check box) - Se a quadra esta ativa (uma quadra nao esta ativa se ainda nao ocorreu o fechamento nela)
Safra Inicial - Ano do primeiro corte
Qtd Anos -  Qtd de anos de corte
 ** Fim Janela **

 -- Aba Custo-Area --
Aba aparentemente nao funcional

 -- Aba Custos - Quadra -- 
Lista dos custos lancados nas quadras do Fundo Agricola

Periodo - Filtro dos custo por periodo
Total - Valor total dos custos lancados

 -- Aba Ciclo --
BR - Codinome do Fundo Agricola associado ao Ciclo
Descricao - Descricao do Ciclo
Tipo - Cultura plantada
Data Inicial -
Data Final -
Ativo (Check Box) - Mostra/Esconde o Ciclo durante o o campo Ciclo em Cadastro de Quadras na aba Quadras
Safra Inicial - Ano do primeiro corte
Qtd Anos -  Qtd de anos de corte