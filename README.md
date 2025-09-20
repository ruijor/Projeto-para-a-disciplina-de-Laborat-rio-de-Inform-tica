[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/23IsPMfV)
# Trabalho Prático

Licenciatura em Engenharia de Sistemas Informáticos 2023-24

Laboratórios de Informática

  ## Grupo  *36*
| Número | Nome |
| -----   | ---- |
| 22531     | Francisco Lemos  |
| 23131     | João Gonçalves  |
| 23006     | Rui Carvalho  |

# Documentaçao

Este projeto foi feito para a disciplina de Laboratórios de Informática com o objetivo de demonstrar o nosso conhecimento em C, Shell do linux e o uso do Doxygen.

## Requirements:
* Ubuntu Linux (Como o programa tem o ficheiro MakeFile pronto para o Linux só vai dar para correr no mesmo)
* *sudo apt install build-essential* (para ter os comandos Make e Make Clean)

## How to use
* 1 - No Linux, na shell fazer cd's até chegar a pasta de "*_d-36/src/LESI_PI_TP_22531_23006_23131_*"
* 2 - Ao escrever na shell "make clean" em seguida "make" e depois "./program -help" irá executar um comando de ajuda.
* 3 - Ao escrever na shell "make clean" em seguida "make" e depois "./program -bin" e em seguida um dos 3 ficheiros (clientes.dat / alimentos.dat / plano.dat) o programa vai ler um desses ficheiros que está em linguagem maquina e apresentar os mesmos na shell.
* 4 - Ao escrever na shell "make clean" em seguida "make" e depois "./program -tab" e em seguida um dos 3 ficheiros (clienteTab.txt / AlimentosTab.txt / PlanoTab.txt) o programa vai ler um desses ficheiros que está dividido por tabs e apresentar os mesmos na shell.
* 5 - Ao escrever na shell "make clean" em seguida "make" e depois "./program" irá executar o programa.

## How we generate the latex pdf?

No site [OverLeaf](https://www.overleaf.com) criamos uma conta e ao clicar no botao *NEW PROJECT* e demos upload à pasta latex gerada pelo Doxyfile.

## Explanation of files/folders:

* [src](./src) - Contém todo o desenvolvimento feito para o projeto.
* [src/LESI_PI_TP_22531_23006_23131](./src/LESI_PI_TP_22531_23006_23131) - Contém todo o código em *.c* e *.h*.
* [src/html](./src/LESI_PI_TP_22531_23006_23131) - Pasta com ficheiros gerada pelo Doxyfile para criar uma página com dados do programa.
* [src/latex](./src/LESI_PI_TP_22531_23006_23131) - Pasta com ficheiros gerada pelo Doxyfile para criar uma documentação latex.
* [doc](./src/doc) - Ficheiro criado pelo Doxygen para configurar o mesmo.
