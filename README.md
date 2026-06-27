# Limpeza e Tratamento de Dados de Clientes - E-commerce

> Projeto de avaliação e limpeza de dados de clientes de uma loja virtual (Store 1), com foco em tratamento de strings, conversão de tipos, padronização de categorias e cálculos de métricas de consumo.

---

## 🎯 Objetivo do Projeto

Avaliar a qualidade de uma amostra de dados coletados sobre clientes de um e-commerce e prepará-los para análises futuras. O projeto envolveu a identificação e correção de problemas comuns em dados brutos, como:

- Espaçamento incorreto em nomes
- Tipos de dados inadequados (float para idade)
- Letras maiúsculas inconsistentes em categorias
- Valores não numéricos em campos que deveriam ser inteiros

---

## 📊 Resultados Obtidos

- Correção de 100% dos problemas identificados na amostra de dados
- Padronização de nomes, idades e categorias de produtos
- Identificação de clientes com alto potencial de consumo (> $1.000)
- Filtragem de clientes por categoria de produto (ex: roupas)
- Cálculo de métricas financeiras: total gasto, mínimo e máximo por usuário
- Simulação de programa de fidelidade com meta de $1.500 em compras

---

## 🛠️ Ferramentas Utilizadas

- **Python 3**
- **Bibliotecas:**
  - `random` (para simulação de novas compras)
  - Nenhuma biblioteca externa adicional foi necessária (projeto 100% Python puro)

---

## 📚 O que Aprendi

- **Limpeza e tratamento de strings:** remoção de espaços, substituição de caracteres, divisão de nomes
- **Conversão de tipos de dados:** transformação de float para int e tratamento de exceções com `try/except`
- **Padronização de dados:** conversão de categorias para letras minúsculas com `.lower()`
- **Estruturas de repetição:** uso de `for` e `while` para processar listas de usuários
- **Estruturas condicionais:** filtragem de dados com `if` para identificar clientes com perfil específico
- **Cálculo de métricas:** uso de `sum()`, `min()` e `max()` para análise financeira
- **Manipulação de listas aninhadas:** extração e processamento de dados estruturados em tabelas

---

## 🚀 Como Executar o Projeto

```bash
# Clone o repositório
git clone https://github.com/LuizAlmeida/limpeza_tratamento_dados_ecommerce

# Navegue até a pasta do projeto
cd limpeza_tratamento_dados_ecommerce

# Execute o notebook (recomendado: Google Colab ou Jupyter Notebook)
# Ou execute o script Python diretamente
python analise_clientes.py
````


## Requisitos:
- Python 3.x instalado
- Jupyter Notebook (opcional) ou Google Colab (recomendado)

## 🔍 Metodologia
O projeto seguiu uma abordagem estruturada em etapas:

1. Identificação de problemas: revisão manual dos dados para encontrar inconsistências

2. Correção de dados: aplicação de técnicas de limpeza e transformação

3. Análise exploratória: cálculos de métricas e identificação de padrões

4. Filtragem e segmentação: identificação de clientes por idade, gasto e categorias de interesse


## 💡 Melhorias Futuras
- Automatizar a detecção de problemas com expressões regulares (regex)

- Criar funções reutilizáveis para limpeza de dados

- Gerar visualizações gráficas (ex: gráfico de barras com gastos por categoria)

- Expandir o dataset para mais usuários e categorias


## 📁 Estrutura do Projeto
````
📁 limpeza_tratamento_dados_ecommerce/
├── 📁 data/               # Dados utilizados (exemplo: lista de usuários)
├── 📁 notebooks/          # Notebook Jupyter com análise completa
│   └── Projeto_Sprint_1.ipynb
├── 📁 scripts/            # Scripts Python avulsos
├── README.md              # Este arquivo
└── requirements.txt       # Dependências do projeto (nenhuma necessária)
````

## 📌 Contato
- [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/luizmarques84)
- [![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LuizAlmeida)


## ⭐ Este projeto faz parte do meu Bootcamp em Análise de Dados na TripleTen.

````
## 🎯 RESUMO DO QUE FAZER

| Ação | Status |
|------|--------|
| Criar repositório `limpeza_tratamento_dados_ecommerce` | ⬜ |
| Fazer upload do arquivo `.ipynb` | ⬜ |
| Adicionar README.md com o texto acima | ⬜ |
| Adicionar tópico `tripleten` | ⬜ |
| Fixar (pinned) no perfil | ⬜ |
````
