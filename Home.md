**Notas sobre o código:**
Os dados trabalhados pertencem a uma série de dados de vazão disponibilizada pela Agência Nacional das Águas. Escolheu-se utilizar os dados referentes ao reservatório de Camargos, situado no Rio Grande, Minas Gerais/Brasil.

Estou usando MLP - Multilayer Perceptron com diferentes otimizadores e diferentes número de neurônios para prever a vazão.
Para escolher as melhores combinações, utilizou-se o gridsearch da biblioteca sklearn.

Os primeiros resultados podem ser observados nos gráficos. Não foram implementadas técnicas avançadas, como regularização, ainda.
