ADME
PDV app
Aplicativo de Controle de Venda, Caixa e Estoque.

App de ponto de venda feito em Python com Kivy, pensado para bares e restaurantes que trabalham com mesas e contas por pessoa. Funciona offline e guarda tudo no próprio aparelho.

Funcionalidades
Vendas por mesa
Grade de mesas com cores por estado: livre, aberta e fechada. O número de mesas pode ser aumentado ou diminuído (botões + e -).
Várias pessoas (nomes) na mesma conta, cada uma com seus itens e seu subtotal.
Conta sem nome: ao tocar na mesa, o app abre um pop-up para dar nome à conta.
Lista de produtos com busca e filtro por categoria.
Serviço de 10% opcional, com opção de travar.
Pagamento por forma, com cálculo do total e do serviço.
Caixa
Total do dia, quantidade de itens vendidos e serviço de 10% do dia, sempre na mesma tela.
Fechamento de caixa com resumo por forma de pagamento. O fechamento só é feito com todas as mesas pagas.
O caixa fecha na data em que foi aberto, mesmo se passar da meia-noite. As contas só somem depois do fechamento.
Modo teste: com CAIXA_VARIAS_VEZES = True no começo do main.py, dá para fechar e abrir o caixa várias vezes no mesmo dia. Com False, o caixa fecha uma vez só por dia.
Estoque (área do administrador)
Cadastro de produtos com nome, preço, quantidade e categoria.
Toque no produto para ajustar a quantidade em um pop-up. O formulário de escrever serve para produto novo ou para mudar o preço.
Porções personalizadas com custo e preço de venda, com lucro calculado.
Botão X em cada produto para removê-lo.
Limpar estoque (vermelho, canto esquerdo): apaga todos os produtos.
Zerar estoque (laranja, canto direito): zera só as quantidades e mantém produtos e preços.
As duas ações pedem confirmação e ficam bloqueadas se houver mesa com conta aberta.
Segurança
Área do administrador protegida por senha, que se cria e se muda pelo botão Criar / mudar senha.
Data e hora vêm de um relógio confiável. Com a data e hora automáticas desligadas no aparelho, as vendas ficam bloqueadas.
Tecnologias
Python 3
Kivy
Dados em arquivos JSON locais: estoque.json, caixa.json, mesas.json, senha.json, config.json e relogio.json.
Como executar
pip install kivy
python main.py
Para instalar no celular Android, gere o APK com o Buildozer ou use o seu editor Python para Android.

Configuração rápida
Opção	Onde fica	Efeito
CAIXA_VARIAS_VEZES	começo do main.py	True = modo teste, vários caixas por dia. False = definitivo, um caixa por dia.
Versão
1.6
