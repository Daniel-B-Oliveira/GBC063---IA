# Ordenação de Livros como MDP (Aprendizagem por Reforço)

Repositório referente ao trabalho da disciplina de **Aprendizagem por Reforço** (Universidade Federal de Uberlândia - 2026), que modela o problema de ordenação de livros em uma estante como um Processo de Decisão de Markov (MDP) resolvido via DQN.

## 📄 Apresentação

Acesse os slides da apresentação através do link abaixo:

👉 **[Visualizar Slides no Google Drive](https://drive.google.com/file/d/1qTRZxjSB5ruBfaujX12TVh99vDiyqaI6/view?usp=sharing)**

## 📌 Resumo do Problema

* **Objetivo:** Encontrar a permutação ideal de $n$ livros $\{b_1, \dots, b_n\}$ nas posições da estante para maximizar o lucro esperado das visitas.
* **Estado ($S_t$):** Representado pela posição atual $t$, máscara de livros já alocados $m_t$, ordem parcial montada e matriz de características dos livros $X$.
* **Ações ($\mathcal{A}(s_t)$):** Escolher um livro disponível ($m_{t,i} = 0$) para ocupar a posição $t$.
* **Método:** Aproximação de valor-ação $\hat{Q}(s, a; w)$ utilizando **DQN** com política $\varepsilon$-gulosa.
