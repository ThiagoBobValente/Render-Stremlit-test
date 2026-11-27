# 🪙 Simulação de Lançamento de Moeda com Python e Streamlit

## 📌 Sobre o Projeto

Este projeto consiste em uma aplicação interativa desenvolvida em Python que simula experimentos de lançamento de uma moeda utilizando conceitos de probabilidade e estatística.

Por meio da aplicação, o usuário pode definir a quantidade de lançamentos de uma moeda e acompanhar, em tempo real, a evolução da média de resultados obtidos.

O objetivo é demonstrar, de maneira visual e interativa, como a frequência relativa de um evento aleatório tende a se aproximar de sua probabilidade teórica à medida que o número de experimentos aumenta.

O projeto também permite executar diferentes experimentos e armazenar seus resultados durante a utilização da aplicação.

## 🎯 Objetivos

- Simular lançamentos de uma moeda com probabilidades iguais para cara e coroa.
- Aplicar conceitos de probabilidade e estatística utilizando Python.
- Visualizar a evolução da média dos resultados em tempo real.
- Demonstrar experimentalmente a Lei dos Grandes Números.
- Utilizar o Streamlit para desenvolver uma aplicação interativa.
- Armazenar e apresentar os resultados de diferentes experimentos.

## 🛠️ Tecnologias e Bibliotecas

O projeto foi desenvolvido utilizando as seguintes tecnologias:

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem de programação principal. |
| Pandas | Organização e manipulação dos dados dos experimentos. |
| SciPy | Geração de resultados aleatórios por meio da distribuição de Bernoulli. |
| Streamlit | Desenvolvimento da interface interativa e visualização dos resultados. |
| Time | Controle do intervalo entre as atualizações do gráfico. |

## ⚙️ Como Funciona?

A aplicação permite que o usuário escolha o número de tentativas, entre 1 e 1.000 lançamentos.

Cada lançamento é simulado por meio da distribuição de Bernoulli, utilizando uma probabilidade de sucesso igual a 0,5.

A cada tentativa, o programa calcula a média acumulada dos resultados obtidos e atualiza o gráfico em tempo real.

A lógica considera:

- **1:** representa um resultado de sucesso (cara).
- **0:** representa um resultado de insucesso (coroa).
- **0,5:** representa a probabilidade teórica de cada resultado.

Ao finalizar o experimento, a aplicação registra três informações:

- Número do experimento.
- Quantidade de lançamentos realizados.
- Média final obtida.

Os resultados ficam armazenados em uma tabela utilizando o mecanismo `st.session_state` do Streamlit, permitindo acompanhar os experimentos realizados durante a sessão.

## 📊 Conceito Estatístico: Lei dos Grandes Números

Um dos principais conceitos demonstrados neste projeto é a **Lei dos Grandes Números**.

Esse princípio estatístico estabelece que, conforme o número de observações independentes aumenta, a frequência relativa de um determinado evento tende a se aproximar de sua probabilidade teórica.

No caso do lançamento de uma moeda equilibrada, esperamos que a proporção de caras se aproxime de 50% conforme aumentamos o número de lançamentos.

É importante destacar que isso não significa que os resultados serão exatamente 50% em todos os experimentos, mas que a tendência é de aproximação à medida que o número de tentativas aumenta.

## 🚀 Como Executar o Projeto

### 1. Clone este repositório

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

### 2. Acesse a pasta do projeto

```bash
cd NOME-DO-REPOSITORIO
```

### 3. Instale as dependências

```bash
pip install pandas scipy streamlit
```

### 4. Execute a aplicação

```bash
streamlit run app.py
```

Substitua `app.py` pelo nome do arquivo Python que contém o código, caso seja diferente.

Após a execução, o Streamlit disponibilizará um endereço local para acessar a aplicação pelo navegador.

## 🖥️ Funcionalidades

- Escolha interativa da quantidade de lançamentos.
- Simulação probabilística de lançamentos de moeda.
- Atualização dinâmica do gráfico.
- Cálculo da média acumulada dos resultados.
- Identificação e numeração dos experimentos.
- Histórico dos resultados apresentados em tabela.

## 📚 Aprendizados

O desenvolvimento deste projeto proporcionou a oportunidade de praticar conceitos importantes da programação e da ciência de dados, especialmente:

- Manipulação de dados com Pandas.
- Geração de variáveis aleatórias com SciPy.
- Aplicação de conceitos de probabilidade e estatística.
- Criação de aplicações interativas com Streamlit.
- Visualização de dados em tempo real.
- Gerenciamento de estado utilizando `st.session_state`.

## 🔮 Possíveis Melhorias Futuras

Como oportunidades de evolução, o projeto poderá receber novas funcionalidades, como:

- Comparação entre diferentes experimentos.
- Separação visual dos resultados de cara e coroa.
- Exibição da probabilidade experimental em porcentagem.
- Comparação entre a probabilidade observada e a probabilidade teórica.
- Exportação dos resultados para CSV.
- Inclusão de gráficos comparativos entre experimentos.

## 👨‍💻 Autor

Desenvolvido como projeto de estudo em Python, probabilidade, estatística e visualização de dados.

**Objetivo:** aprofundar conhecimentos em programação Python e desenvolver habilidades práticas em Ciência de Dados.

---

⭐ Se este projeto foi interessante para você, considere deixar uma estrela no repositório!
