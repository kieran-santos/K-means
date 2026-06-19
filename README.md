# K-Means

Trabalho desenvolvido para a disciplina de **Machine Learning**, com o objetivo de implementar o algoritmo **K-Means** do zero, sem o uso de bibliotecas de Machine Learning (como `scikit-learn`), utilizando apenas `numpy` e `matplotlib`.

O modelo realiza a segmentação de clientes com base em dois atributos: **frequência de compras por mês** e **ticket médio (R$)**. Ao final da execução, os clientes são agrupados em clusters e os centróides são exibidos graficamente.

## Estrutura do projeto

```text
.
├── Kmeans.ipynb                 # Implementação do algoritmo K-Means do zero
└── dataset_clientes_kmeans.csv  # Dataset utilizado para segmentação de clientes
```

## Notebook

### `Kmeans.ipynb`

Implementação completa do algoritmo **K-Means**, dividida nas seguintes etapas:

#### 1. Leitura do dataset

* Importação das bibliotecas necessárias (`numpy`, `matplotlib` e `csv`)
* Carregamento dos dados utilizando `np.genfromtxt`
* Leitura do arquivo `dataset_clientes_kmeans.csv`, contendo informações de clientes

#### 2. Cálculo da distância euclidiana

* Implementação da função `euclidean_distance`
* Responsável por calcular a distância entre os pontos do dataset e os centróides
* Utilizada para determinar qual centróide está mais próximo de cada observação

#### 3. Implementação do algoritmo K-Means

* Função `kmeans(X, k=3, max_iter=100)`
* Inicialização aleatória dos centróides a partir de pontos existentes no dataset
* Associação de cada ponto ao centróide mais próximo
* Formação dos clusters
* Recalculo dos centróides através da média dos pontos pertencentes a cada grupo
* Comparação entre os centróides antigos e os novos para verificar convergência
* Processo repetido até atingir convergência ou o número máximo de iterações

#### 4. Execução do algoritmo

* Treinamento do modelo utilizando:

  * `k = 3` clusters
  * `max_iter = 100`
* Retorno dos centróides finais e dos rótulos (labels) atribuídos a cada cliente

#### 5. Visualização dos resultados

* Plotagem dos clusters utilizando `matplotlib`
* Cada cluster é exibido com uma cor diferente
* Os centróides são destacados com o marcador `X`
* O gráfico apresenta:

  * Eixo X: Frequência de compras por mês
  * Eixo Y: Ticket médio (R$)
* Permite visualizar a segmentação dos clientes de forma intuitiva

## Tecnologias utilizadas

* Python 3
* [NumPy](https://numpy.org/)
* [Matplotlib](https://matplotlib.org/)
* `csv` (módulo padrão do Python)

## Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/seu-usuario/kmeans.git
   cd kmeans
   ```

2. Instale as dependências:

   ```bash
   pip install numpy matplotlib
   ```

3. Abra o notebook com Jupyter:

   ```bash
   jupyter notebook
   ```

4. Execute as células de `Kmeans.ipynb` em ordem.

> O arquivo `dataset_clientes_kmeans.csv` deve estar na mesma pasta do notebook para que a leitura dos dados funcione corretamente.

## Sobre o dataset

### `dataset_clientes_kmeans.csv`

Dataset sintético utilizado para simular um cenário de segmentação de clientes.

**Atributos:**

* `frequencia_compras` — quantidade média de compras realizadas por mês
* `ticket_medio` — valor médio gasto por compra (em reais)

**Características:**

* 240 registros de clientes
* 2 variáveis numéricas contínuas
* Sem rótulos pré-definidos, pois o problema é de aprendizado não supervisionado

O objetivo é identificar grupos de clientes com comportamentos semelhantes de consumo, permitindo análises de perfil e estratégias de segmentação.

## Observações

Este projeto possui fins didáticos e tem como principal objetivo demonstrar o funcionamento interno do algoritmo K-Means, implementando manualmente as etapas de inicialização dos centróides, cálculo de distâncias, associação aos clusters e atualização dos centróides.

A implementação evita o uso de bibliotecas prontas de Machine Learning para facilitar a compreensão do processo de agrupamento e dos conceitos fundamentais de aprendizado não supervisionado.
