#  Análise de Evasão de Clientes – Telecom X

Este projeto tem como objetivo analisar os dados de clientes da Telecom X para identificar padrões relacionados à evasão (churn) e propor estratégias de retenção com base em insights extraídos dos dados.

##  Objetivo

- Entender os fatores que influenciam o cancelamento de clientes.
- Realizar uma análise exploratória dos dados.
- Gerar insights acionáveis para reduzir o churn.
- Propor recomendações estratégicas com base nos achados.

##  Estrutura do Projeto
├── data/ │   └── TelecomX_Data.json ├── notebooks/ │   └── churn_analysis.ipynb ├── reports/ │   └── relatorio_final.pdf ├── README.md

## 🧹 Etapas Realizadas

### 1. Importação e Limpeza de Dados
- Remoção de duplicatas
- Tratamento de valores ausentes
- Padronização da variável alvo (`churn`)
- Conversão de tipos e criação de novas variáveis

### 2. Análise Exploratória
- Visualizações com Seaborn e Matplotlib
- Identificação de padrões por tipo de contrato, método de pagamento e tempo de vínculo
- Correlações entre variáveis numéricas e churn

### 3. Conclusões
- Contratos mensais e boletos bancários estão associados a maior evasão
- Clientes com menor tempo de contrato e menor gasto total são mais propensos a cancelar

### 4. Recomendações
- Incentivar contratos de longo prazo
- Migrar clientes para métodos de pagamento automáticos
- Oferecer benefícios para clientes novos e de baixo engajamento

## 🛠️ Tecnologias Utilizadas

- Python 3.10+
- Pandas
- Seaborn
- Matplotlib
- Jupyter Notebook

## 📌 Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/telecom-churn-analysis.git


- Instale as dependências:
pip install -r requirements.txt
- Execute o notebook:
jupyter notebook notebooks/churn_analysis.ipynb
   ContatoPara dúvidas ou sugestões, entre em contato:
Nome: Seu Nome
Email: seuemail@exemplo.com
Se quiser, posso adaptar esse README para um projeto com modelo preditivo, dashboard interativo ou publicação em plataforma como o Kaggle ou GitHub. É só me dizer o que você precisa!

