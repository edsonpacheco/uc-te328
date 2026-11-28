# TE328: linguagem C e Python no Colab

Notebooks da disciplina TE328, Microprocessadores e Microcontroladores (Engenharia Elétrica, UFPR). Cada notebook abre
no Google Colab, direto no navegador, sem instalar nada: basta uma conta Google. Os de C compilam e rodam de verdade o
código C das aulas, com o compilador gcc; o de Python roda o código MicroPython das aulas do Pico
numa placa de mentira, que escreve na tela o que a placa faria.

## Como usar

1. Clique no nome do notebook (ou no quadro "No Colab" do slide, que já abre no exemplo da aula).
2. Rode a primeira célula (ela prepara a célula mágica `%%c`). Se o Colab avisar que o notebook não é do Google, escolha
   "Executar assim mesmo".
3. Em cada exemplo, aperte ▶: o programa é compilado com avisos ligados (`-Wall -Wextra`) e executado. Os avisos do
   compilador aparecem explicados em português.
4. Faça o que o "Modifique:" sugere e rode de novo: é o jeito mais rápido de ver o que cada linha faz.

| Notebook | Assunto |
|---|---|
| [c01_tipos](https://colab.research.google.com/github/edsonpacheco/uc-te328/blob/main/c01_tipos.ipynb) | Linguagem C · Tipos, operadores e E/S |
| [c02_controle](https://colab.research.google.com/github/edsonpacheco/uc-te328/blob/main/c02_controle.ipynb) | Linguagem C · Controle de fluxo |
| [c03_funcoes](https://colab.research.google.com/github/edsonpacheco/uc-te328/blob/main/c03_funcoes.ipynb) | Linguagem C · Funções |
| [c04_vetores](https://colab.research.google.com/github/edsonpacheco/uc-te328/blob/main/c04_vetores.ipynb) | Linguagem C · Vetores, strings e matrizes |
| [c05_ponteiros](https://colab.research.google.com/github/edsonpacheco/uc-te328/blob/main/c05_ponteiros.ipynb) | Linguagem C · Ponteiros e structs |
| [c06_bits](https://colab.research.google.com/github/edsonpacheco/uc-te328/blob/main/c06_bits.ipynb) | Linguagem C · Bits, máscaras e registradores |

## Python para o Pico

Antes das aulas de MicroPython: rode a primeira célula (ela cria a placa de mentira, com `machine` e `time`) e
depois cada exemplo.

| Notebook | Assunto |
|---|---|
| [pico_00_python](https://colab.research.google.com/github/edsonpacheco/uc-te328/blob/main/pico/colab/pico_00_python.ipynb) | Python para quem vem do C: o básico que o MicroPython usa |
