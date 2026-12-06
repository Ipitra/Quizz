# 🎮 Quiz Interativo em C++ (`questions.txt` & `ranking.txt`)

![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Terminal](https://img.shields.io/badge/Interface-CLI%20%2F%20Terminal-4D4D4D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

Um jogo de perguntas e respostas desenvolvido em **C++** para terminal. O programa lê perguntas estruturadas de um arquivo externo (`questions.txt`), interage com o usuário, calcula a pontuação final e mantém um **ranking persistente** ordenado de forma decrescente salvo em disco (`ranking.txt`).

---

## 🎯 Qual problema resolve?
Ideal para projetos acadêmicos e para quem deseja praticar conceitos fundamentais de programação orientada a objetos ou estruturada em C++ (como uso de `struct`/`class`, leitura e escrita de arquivos com `fstream`, manipulação de vetores/strings e controle de fluxo lógico), oferecendo uma experiência de jogo interativa e automatizada baseada em arquivos de configuração externos.

---

## 🚀 Funcionalidades

* **Leitura Dinâmica de Perguntas:** Carrega perguntas, opções de resposta (A, B, C, D) e gabaritos diretamente do arquivo `questions.txt`.
* **Validação Robusta:** Verifica se o arquivo de perguntas existe e se possui o formato correto, exibindo mensagens de erro descritivas caso haja falhas.
* **Interação via Terminal:** Permite que o usuário responda escolhendo a letra correspondente à opção desejada.
* **Sistema de Pontuação:** Atribui 1 ponto por resposta correta e exibe o desempenho geral ao final do quiz.
* **Ranking Persistente:** Solicita o primeiro nome do jogador ao término, salvando e atualizando automaticamente o arquivo `ranking.txt` em ordem decrescente de pontos (atualizando pontuações anteriores caso o recorde seja batido).

---

## 📂 Estrutura de Arquivos

* `main.cpp` — Código-fonte principal com toda a lógica de carregamento, jogo, validação e manipulação do ranking.
* `questions.txt` — Arquivo de texto contendo as perguntas estruturadas (cada questão ocupa 6 linhas: pergunta, 4 opções, gabarito, separadas por linha em branco).
* `ranking.txt` — Arquivo gerado/atualizado automaticamente para armazenar os nomes dos jogadores e suas respectivas pontuações.

### Exemplo de formato do `questions.txt`:
```text
Qual eh a capital do Brasil?
A) Sao Paulo
B) Brasilia
C) Rio de Janeiro
D) Belo Horizonte
B

Qual a raiz quadrada de 144?
A) 10
B) 11
C) 12
D) 14
C
