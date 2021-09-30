Cadastro de um investimento

 -- Aba Dados do Cadastro -- 
Codigo - id, preenchido pelo sistema
Transacao - para cada transação financeira lançado pelo sistema, existe um código de transação, preenchido pelo sistema
Cap Social (combo box) - capital social, escolher o tipo de investimento
Consorcio (combo box) - tipo inv
Titulo Capitalizacao (combo box) -tipo inv
Status (check box) - sem função aparente
Nome - Nome do investimento (aconselhavel uma descrição dele como nome da instituição, grupo, cota, etc)
Numero - numero do documento no contrato
Data - Data do inicio do investimento
Prazo (meses) - Prazo do investimento (em Meses)
Data fim - data do fim do investimento
Empresa - empresa que esta fazendo o investimento (precisa estar cadastrada em cadastro de empresa (linkar))
Plano de contas (-) - plano de contas do investimento (precisar estar cadastrado no cadastro de plano de contas (likar))
plano de contas (+) - para investimentos que possuem rendimentos, é possível selecionar nesse campo o que estiver selecionado em Setup -> Configurações do Sistema -> Campo "Plano de Contas Rendimento Investimento) (linkar pagina)
valor capital - Quantia bruta investida
encargos - Encargos do investimento
valor investimento - Valor total do investimento
carta credito - Campo a ser editado para quando se é contemplado pelo consórcio, preenchendo com o valor da carta de credito (liberado quando é consorcio_
cap social conta -Conta bacaria ligada a capitalizacao (campo liberado quando é cap Social)
rendimento prev - rendimento previsto no caso do investimento ser um Titulo de capitalização (liberado quando é titulo cap.)
valor pago - preenchido pelo sistema quando paga as parcelas no contas a pagar (linkar pagina)
saldo -
rendimento -
multa -
data -
valor -

botoes:
localizar - por numero 
alterar - 
incluir - 
anterior - 
proximo - 
exluir - (so eh possivel se nao tiver parcelas lancadas)
listar 
imprimir - nao funciona 
desfazer
salvar
sair

 -- Aba Parcelas -- 
Facilitador de lancamento de parcelas. Depois de lancadas as parcelas (atraves do botaos incluir), eh possivel editar cada parcela individualmente (botao editar)
So eh possivel incluir parcelas se for consorcio

Botao Incluir -> Abre a janela "Investimento - Lancamento de Parcelas"

  ** Janela Investimento - Lancamento de Parcela **
Codigo\numero-data\data Credito\Valor Total\Juros/Encargos\Valor\Parcelas\Credor\Tipo\Empresa\Conta -> Informacoes

Numero de Parcelas - Quantidade de parcelas que o investimento vai ser pago
Periocidade Mes(es) - Numero de meses entre as parcelas (habilitado se numero de parcelas for maior que 1)
Data 1 pagamento - data do primeiro pagamento
Vr Juros/Encargos - Valor dos juros/encargos
Vr Capital (Parcelas) - 
Vr Parcela - 
Valor Total Pago - 



Multiplas Contas - Abre Janela para inserir multiplas contas de banco que vao receber -> Abre Janela Multiplas Contas.