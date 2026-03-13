## 📊 Projeto: Análise de Cancelamento de Clientes (Churn)
### 📝 Descrição do Projeto
- #### Este projeto foi desenvolvido para analisar uma base de dados de mais de 800 mil clientes de uma empresa de serviços. O objetivo principal foi identificar os motivos da alta taxa de cancelamento (Churn) e propor soluções estratégicas para aumentar a retenção de clientes.

## 🛠️ Tecnologias Utilizadas
- Python (Linguagem principal)

- Pandas (Tratamento e manipulação de dados)

- Plotly (Criação de gráficos interativos)

- Jupyter Notebook (Ambiente de desenvolvimento)

## 🔍 Etapas do Processo
- #### Importação e Limpeza: Tratamento de dados ausentes e remoção de colunas irrelevantes para a análise.

- #### Análise Inicial: Identificação da percentagem de clientes que já cancelaram o serviço.

- #### Análise Exploratória (EDA): Criação de gráficos para entender o comportamento dos clientes e como cada variável (idade, contrato, atrasos, etc.) influencia o cancelamento.

- #### Relatório de Insights: Compilação das descobertas mais relevantes para o negócio.

## 💡 Principais Insights
### Após a análise, as principais causas identificadas para o cancelamento foram:

- #### Tipo de Contrato: Clientes no plano mensal têm uma taxa de cancelamento de quase 100%.

- #### Call Center: Clientes que ligam mais de 4 vezes para o suporte cancelam obrigatoriamente.

- #### Atrasos no Pagamento: Clientes com mais de 20 dias de atraso raramente permanecem no serviço.

- #### Idade: Clientes acima de 60 anos apresentam uma taxa de churn significativamente maior.

## 🚀 Como Executar
- #### Instale as bibliotecas necessárias: pip install pandas plotly openpyxl

- #### Certifique-se de que a base de dados está na mesma pasta do notebook.

- #### Execute as células do ficheiro inicial.ipynb.

## 🚀 Próximos Passos & Evolução
### Embora este projeto tenha trazido insights valiosos, vejo oportunidades para aprofundar ainda mais a análise técnica:

- #### Aprofundamento em Pandas: Explorar funções mais avançadas de agrupamento (groupby), tabelas dinâmicas (pivot_table) e tratamento de séries temporais para entender a evolução do cancelamento mês a mês.

- #### Feature Engineering: Criar novas variáveis a partir dos dados existentes para tentar encontrar padrões ocultos (ex: calcular a média de gastos por ligação feita ao call center).

- #### Machine Learning: O próximo grande passo será aplicar modelos de classificação (como Regressão Logística ou Random Forest) para prever quais clientes têm maior probabilidade de cancelar antes mesmo que o façam.