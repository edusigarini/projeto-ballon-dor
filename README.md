# ⚽ Projeto de Análise de Dados - Bola de Ouro (1995-2024)

## 📋 Sobre o Projeto

Este projeto de estudo tem como objetivo aplicar algumas bibliotecas Python para explorar e analisar os dados dos **top 10 jogadores indicados ao prêmio Bola de Ouro** nos anos de **1995 até 2024**. A análise busca entender padrões, tendências e insights sobre clubes, países, posições e desempenho dos jogadores ao longo dos anos.

## 🛠️ Tecnologias e Ferramentas Utilizadas

### Linguagem de Programação
- **Python 3.x**

### Bibliotecas Python

#### Manipulação e Análise de Dados
- **Pandas** - Manipulação e análise de dados estruturados
- **NumPy** - Computação numérica e operações com arrays

#### Visualização de Dados
- **Matplotlib** - Criação de gráficos e visualizações estáticas
- **Seaborn** - Visualizações estatísticas de alto nível

### Ambiente de Desenvolvimento
- **Jupyter Notebook** - Ambiente interativo para análise de dados

## 📊 Conjunto de Dados

- **Fonte**: `ballon_dor_1995_2024.csv`
- **Período**: 1995 - 2024
- **Conteúdo**: Dados dos top 10 jogadores indicados ao prêmio Bola de Ouro

### Variáveis do Dataset
- **Ano**: Ano da premiação
- **Rank**: Classificação do jogador
- **Nome**: Nome do jogador
- **País**: Nacionalidade do jogador
- **Clube**: Clube que o jogador representava
- **Posição**: Posição do jogador em campo
- **Pontuação**: Pontos obtidos na votação
- **Títulos**: Títulos conquistados pelo jogador

## 🔍 Análises Realizadas

### 1. Carregamento e Limpeza de Dados
- Importação do dataset
- Visualização das primeiras linhas
- Verificação da estrutura do DataFrame
- Identificação de valores ausentes (NaN)
- Verificação de duplicatas

### 2. Análise Exploratória

#### Análise por País
- Países com mais indicações ao prêmio
- Visualização dos top 10 países com mais indicações
- Países campeões da Bola de Ouro (1995-2024)
- Linha do tempo dos países campeões

#### Análise por Clube
- Clubes com maior número de indicações

#### Análise por Posição
- Posições mais frequentes entre os indicados

#### Análise de Títulos
- Títulos mais presentes entre os indicados
- Separação e análise individual de títulos
- Títulos mais frequentes entre os campeões
- Contagem cumulativa de títulos ao longo do tempo

## 📈 Técnicas de Análise de Dados

### Manipulação de Dados
- **GroupBy operations** - Agrupamento de dados por categorias
- **Data exploding** - Separação de listas em linhas individuais
- **Value counting** - Contagem de frequências
- **Data sorting** - Ordenação de dados

### Visualizações
- **Gráficos de Barras** - Comparação de categorias
- **Gráficos de Linha** - Análise temporal e tendências

### Análise Estatística
- Análise descritiva
- Contagem de frequências
- Distribuições de dados

## 🚀 Como Executar o Projeto

### Pré-requisitos

```bash
# Instalar as dependências necessárias
pip install pandas numpy matplotlib seaborn
```

### Executando o Notebook

1. Clone este repositório
2. Certifique-se de que o arquivo `ballon_dor_1995_2024.csv` está no mesmo diretório do notebook
3. Abra o Jupyter Notebook:
```bash
jupyter notebook ballon95-24.ipynb
```
4. Execute as células sequencialmente

## 📁 Estrutura do Projeto

```
.
├── ballon95-24.ipynb           # Notebook principal com análises
├── ballon_dor_1995_2024.csv    # Dataset utilizado
└── README.md                    # Este arquivo
```

## 💡 Insights e Descobertas

Este projeto permite identificar:
- Os países que mais produziram jogadores de elite no futebol mundial
- Os clubes que mais aparecem entre os indicados ao prêmio
- As posições mais valorizadas ao longo dos anos
- Os títulos mais relevantes para conquistar a Bola de Ouro
- Tendências históricas e padrões na premiação

## ✍️ Autor

Projeto desenvolvido por Eduardo Sigarini como estudo de análise de dados aplicada ao futebol.