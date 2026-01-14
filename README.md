# BNN Cable Classification

Projeto de **classificação de imagens de cabos industriais** utilizando **Redes Neurais Binarizadas (Binary Neural Networks – BNN)**, com foco em eficiência computacional, baixo consumo de memória e aplicação em ambientes industriais e edge computing.

---

## 📌 Visão Geral

Este projeto investiga o uso de **redes neurais profundas com pesos binarizados** para a tarefa de classificação automática de cabos industriais a partir de imagens.  
A principal motivação é reduzir o custo computacional e o consumo de memória dos modelos, mantendo desempenho competitivo quando comparado a arquiteturas convencionais em ponto flutuante.

A abordagem central baseia-se em uma **Wide Residual Network (WRN)** adaptada para o contexto de **binarização de pesos e ativações**, além da comparação com métodos clássicos de extração de características.

---

## 🎯 Objetivos

- Desenvolver um classificador de cabos industriais baseado em **Binary Neural Networks**
- Adaptar e avaliar uma **Wide Residual Network (WRN)** binarizada
- Comparar redes profundas binarizadas com **descritores clássicos**
- Avaliar a viabilidade da solução para **aplicações industriais e sistemas embarcados**
- Analisar embeddings gerados por diferentes abordagens

---

## 🧠 Metodologia

O projeto contempla três frentes principais:

### 🔹 Redes Neurais Binarizadas (BNN)

- Arquitetura baseada em **Wide Residual Network (WRN)**
- Pesos e ativações binarizados (valores +1 / −1)
- Inspiração em arquiteturas do tipo **Binary ResNet**
- Treinamento supervisionado para classificação de imagens

A WRN foi escolhida por:
- Maior capacidade de representação em comparação a redes muito profundas
- Melhor estabilidade no treinamento
- Boa adaptação à binarização dos pesos

---

### 🔹 Extração de Características Clássicas

Além do deep learning binarizado, foram avaliados métodos tradicionais:

- **HOG (Histogram of Oriented Gradients)**
- **LBP (Local Binary Patterns)**

Esses descritores foram utilizados para:
- Comparação direta com embeddings aprendidos pela WRN binarizada
- Avaliação do impacto da aprendizagem profunda na separabilidade das classes

---

### 🔹 Avaliação Experimental

- Análise de **matrizes de confusão**
- Visualização de **embeddings**
- Comparação de desempenho entre:
  - WRN binarizada
  - HOG
  - LBP

---

## 📂 Estrutura do Repositório

```text
bnn-cable-classification/
├── docs/
│   ├── Relatorio_final.pdf
│   ├── document/
│   │   └── main.tex
│   ├── imagens/
│   │   ├── Plot_embeddings.png
│   │   └── matriz de confusão por embedding.png
│   └── references/
│       └── Referencias.md
├── src/
│   ├── treinamento.ipynb
│   ├── melhor_modelo.pth
│   ├── Embeddings/
│   │   ├── Avaliação_embeddings.ipynb
│   │   ├── Binary ResNet Embeddings.py
│   │   └── Extracao_HOG_LBP.py
│   └── __init__.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Requisitos
As dependências do projeto estão listadas em requirements.txt.

Principais bibliotecas utilizadas:

Python 3.8+

PyTorch

NumPy

OpenCV

Scikit-learn

Matplotlib

### Instalação das dependências

```bash
pip install -r requirements.txt
```
---

## 🚀 Como Executar

🔹 Treinamento da WRN Binarizada
Abra o notebook de treinamento:

```bash
src/treinamento.ipynb
```
Neste notebook é possível:

- Configurar a arquitetura da Wide Residual Network binarizada

- Treinar o modelo

- Salvar o melhor modelo treinado (melhor_modelo.pth)

🔹 Extração e Avaliação de Embeddings
Para análise comparativa dos embeddings:

```bash
src/Embeddings/Avaliação_embeddings.ipynb
```
Esse processo inclui:

- Extração de embeddings da WRN binarizada

- Extração de descritores HOG e LBP

- Avaliação da separabilidade das classes

---

## 📊 Resultados
Os resultados experimentais incluem:

- Matrizes de confusão

- Visualização de embeddings

- Comparação entre WRN binarizada e métodos clássicos

Todos os resultados e análises detalhadas estão descritos no relatório final:

📄 docs/Relatorio_final.pdf

---

## 📈 Trabalhos Futuros
- Avaliação do modelo em hardware embarcado (edge devices)

- Comparação com redes quantizadas (INT8)

- Testes com diferentes larguras da WRN

- Expansão do dataset de cabos industriais

- Otimização para inferência em tempo real

## 📝 Referências
As referências bibliográficas utilizadas no projeto estão disponíveis em:

```text
docs/references/Referencias.md
```
## 🛠️ Tecnologias Utilizadas

Este projeto foi desenvolvido utilizando as seguintes tecnologias, bibliotecas e ferramentas:

### 🔹 Linguagem e Ambiente
- **Python 3.8+** – Linguagem principal para desenvolvimento e experimentação
- **Jupyter Notebook** – Execução interativa dos experimentos e análises

### 🔹 Deep Learning e Redes Neurais
- **PyTorch** – Framework principal para implementação e treinamento das redes neurais
- **Binary Neural Networks (BNN)** – Redes neurais com pesos e ativações binarizados
- **Wide Residual Network (WRN)** – Arquitetura base adaptada para binarização

### 🔹 Visão Computacional
- **OpenCV** – Pré-processamento e manipulação de imagens
- **HOG (Histogram of Oriented Gradients)** – Extração de características clássicas
- **LBP (Local Binary Patterns)** – Descritor de textura para análise comparativa

### 🔹 Análise e Avaliação
- **NumPy** – Operações numéricas e manipulação de dados
- **Scikit-learn** – Avaliação de modelos, métricas e análise de embeddings
- **Matplotlib** – Visualização de resultados, matrizes de confusão e embeddings

### 🔹 Versionamento e Documentação
- **Git & GitHub** – Controle de versão e hospedagem do projeto
- **LaTeX** – Escrita e formatação do relatório acadêmico final

