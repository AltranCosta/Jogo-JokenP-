📝 Descrição do Programa - JokenPô (Pedra, Papel ou Tesoura)

Este programa em linguagem C simula o clássico jogo JokenPô, também conhecido como Pedra, Papel ou Tesoura, entre o jogador e o computador.

🎮 Regras do Jogo:

Pedra vence Tesoura

Tesoura vence Papel

Papel vence Pedra

Jogadas iguais resultam em empate

⚙️ Como funciona o programa:

O jogador escolhe uma opção digitando:

1 para Pedra

2 para Papel

3 para Tesoura

O computador faz sua escolha de forma aleatória.

O programa exibe as escolhas de ambos e informa o resultado:

Jogador ganhou

Computador ganhou

Empate

✅ Recursos utilizados:

stdlib.h para gerar números aleatórios (rand())

time.h para inicializar a semente aleatória (srand(time(0)))

Validação de entrada do jogador para garantir opções válidas

👨‍💻 Ideal para:

Praticar estruturas de decisão (if, else if, switch)

Trabalhar com operadores lógicos

Introdução à aleatoriedade em C

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(){

  int escolhaJogador, escolhaComputador;
  srand(time(0));

  printf("*** Jogo de JokenPó ***\n");
  printf("Escolha o menu\n");
  printf("1 - Pedra\n");
  printf("2 - Papel\n");
  printf("3 - Tesoura\n");
  printf("Escolha:\n");
  scanf("%d", &escolhaJogador);

  escolhaComputador = rand() % 3 + 1 ;

  switch (escolhaJogador){
  case 1:
    printf("Jogador escolheu Pedra - ");
    break;
  case 2:
    printf("Jogador escolheu Papel - ");
    break;
  case 3:
    printf("Jogador escolheu Tesoura - ");
    break;
  default:
    printf("Opção Invalida!");
    break;
  }

  switch (escolhaComputador){
  case 1:
    printf(" Computador escolheu Pedra:\n");
    break;
  case 2:
    printf(" Computador escolheu Papel:\n" );
    break;
  case 3:
    printf(" Computador escolheu Tesoura:\n");
    break;
  }
   if (escolhaComputador == escolhaJogador){
        printf("*** Jogo Empate ***");
    }else if((escolhaJogador == 1) && (escolhaComputador == 3)||
              (escolhaJogador == 3) && (escolhaComputador == 2)||
              (escolhaJogador == 2) && (escolhaComputador == 1)){
                printf("*** Jogador Ganhou ***");
    }else{
        printf("*** Computador Ganhou ***");
    }
  
    
    return 0;
}


