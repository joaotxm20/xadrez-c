# xadrez.c
#include <stdio.h>

int main() {

    int i;

    /* Torre */
    int casasTorre = 5;
    printf("Movimento da Torre:\n");
    for (i = 0; i < casasTorre; i++) {
        printf("Direita\n");
    }

    printf("\n");

    /* Bispo */
    int casasBispo = 5;
    int bispo = 0;
    printf("Movimento do Bispo:\n");
    while (bispo < casasBispo) {
        printf("Cima Direita\n");
        bispo++;
    }

    printf("\n");

    /* Rainha */
    int casasRainha = 8;
    int rainha = 0;
    printf("Movimento da Rainha:\n");
    do {
        printf("Esquerda\n");
        rainha++;
    } while (rainha < casasRainha);

    return 0;
}


