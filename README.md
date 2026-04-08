# trabalho-explicado-girotto
Jogos
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>
#include <time.h>

int main() {
    int menu;
    int escolha;
    int jogar;
    int resposta;
    int ganhador;
    int cobra;
    int botao;
    int turno;
    int caixa;
    int gousmas[2][2];
    int j1, j2;
    int opcao;
    int origem;
    int alvo;

    srand(time(0));

    do {
        printf("\n***** MENU DO JOGO *****\n");
        printf("1 - Opcao de jogos\n");
        printf("0 - Sair\n");
        printf("Escolha: ");
        scanf("%d", &menu);

        if (menu == 1) {
            printf("\n1 - Perguntas e Respostas\n");
            printf("2 - Cobra na Caixa\n");
            printf("3 - Gousmas War\n");
            printf("Escolha: ");
            scanf("%d", &escolha);

            switch (escolha) {

                case 1:
                    do {
                        printf("\n##### PERGUNTAS E RESPOSTAS #####\n");

                        printf("\nPergunta 1: Qual linguagem estamos usando nesse trabalho?\n");
                        printf("1) Java\n");
                        printf("2) Python\n");
                        printf("3) C\n");
                        printf("4) Ruby\n");
                        scanf("%d", &resposta);
                        if (resposta == 3) {
                            printf("Acertou!\n");
                        } else {
                            printf("Errou. A resposta correta era C\n");
                        }

                        printf("\nPergunta 2: Quem e o personagem principal de My Little Pony?\n");
                        printf("1) Rainbow Dash\n");
                        printf("2) Pinkie Pie\n");
                        printf("3) Twilight Sparkle\n");
                        printf("4) Fluttershy\n");
                        printf("5) Applejack\n");
                        scanf("%d", &resposta);
                        if (resposta == 3) {
                            printf("Acertou!\n");
                        } else {
                            printf("Errou. A resposta correta era Twilight Sparkle\n");
                        }

                        printf("\nPergunta 3: Qual o nome da gata mais linda do mundo?\n");
                        printf("1) Luna\n");
                        printf("2) Mia\n");
                        printf("3) Mel\n");
                        printf("4) Nina\n");
                        printf("5) Lola\n");
                        scanf("%d", &resposta);
                        if (resposta == 2) {
                            printf("Acertou!\n");
                        } else {
                            printf("Errou. A resposta correta era Mia\n");
                        }

                        printf("\nPergunta 4: Quais sao as alunas preferidas do Pedro Girotto?\n");
                        printf("1) Ana e Julia\n");
                        printf("2) Maria e Clara\n");
                        printf("3) Nicole e Rafaela\n");
                        printf("4) Luiza e Sofia\n");
                        printf("5) Beatriz e Laura\n");
                        scanf("%d", &resposta);
                        if (resposta == 3) {
                            printf("Acertou!\n");
                        } else {
                            printf("Errou. A resposta correta era Nicole e Rafaela\n");
                        }

                        printf("\nPergunta 5: Qual o loop principal?\n");
                        printf("1) if\n");
                        printf("2) while\n");
                        printf("3) switch\n");
                        printf("4) break\n");
                        printf("5) return\n");
                        scanf("%d", &resposta);
                        if (resposta == 2) {
                            printf("Acertou!\n");
                        } else {
                            printf("Errou. A resposta correta era while\n");
                        }

                        printf("\n1 - Jogar novamente\n");
                        printf("0 - Voltar ao menu\n");
                        scanf("%d", &jogar);

                    } while (jogar == 1);
                    break;

                case 2:
                    do {
                        cobra = rand() % 5 + 1;

                        do {
                            botao = rand() % 5 + 1;
                        } while (botao == cobra);

                        ganhador = 0;
                        turno = rand() % 2 + 1;

                        printf("\n##### COBRA NA CAIXA #####\n");

                        while (ganhador == 0) {
                            printf("\nTurno do jogador %d\n", turno);
                            printf("Escolha uma caixa: [1] [2] [3] [4] [5]\n");
                            scanf("%d", &caixa);

                            if (caixa < 1 || caixa > 5) {
                                printf("Valor invalido.\n");
                            }
                            else if (caixa == botao) {
                                printf("Voce encontrou o botao!\n");
                                ganhador = turno;
                            }
                            else if (caixa == cobra) {
                                printf("Voce encontrou uma cobra!\n");
                                if (turno == 1) {
                                    ganhador = 2;
                                }
                                else {
                                    ganhador = 1;
                                }
                            }
                            else {
                                printf("Caixa vazia...\n");
                                if (turno == 1) {
                                    turno = 2;
                                }
                                else {
                                    turno = 1;
                                }
                            }
                        }

                        printf("O ganhador foi o jogador %d\n", ganhador);
                        printf("1 - Jogar novamente\n");
                        printf("0 - Voltar ao menu\n");
                        scanf("%d", &jogar);

                    } while (jogar == 1);
                    break;

                case 3:
                    do {
                        gousmas[0][0] = 1;
                        gousmas[0][1] = 1;
                        gousmas[1][0] = 1;
                        gousmas[1][1] = 1;

                        j1 = 0;

                        printf("\n##### GOUSMAS WAR #####\n");

                        while (true) {
                            j2 = 1 - j1;

                            printf("\nTurno do jogador %d\n", j1 + 1);
                            printf("Suas Gousmas: [1]=%d [2]=%d\n", gousmas[j1][0], gousmas[j1][1]);
                            printf("Gousmas inimigas: [1]=%d [2]=%d\n", gousmas[j2][0], gousmas[j2][1]);

                            printf("1 - Ataque\n");
                            scanf("%d", &opcao);

                            if (opcao == 1) {
                                printf("Qual Gousma sua ira atacar? (1 ou 2)\n");
                                scanf("%d", &origem);
                                origem = origem - 1;

                                printf("Qual Gousma inimiga ira receber o ataque? (1 ou 2)\n");
                                scanf("%d", &alvo);
                                alvo = alvo - 1;

                                if (origem >= 0 && origem <= 1 && alvo >= 0 && alvo <= 1) {
                                    if (gousmas[j1][origem] > 0 && gousmas[j2][alvo] > 0) {
                                        gousmas[j2][alvo] = gousmas[j2][alvo] + gousmas[j1][origem];
                                        printf("Voce atacou o inimigo! A furia dele agora e %d.\n", gousmas[j2][alvo]);

                                        if (gousmas[j2][alvo] > 5) {
                                            printf("A Gousma do inimigo foi desintegrada!\n");
                                            gousmas[j2][alvo] = 0;
                                        }

                                        if (gousmas[j2][0] == 0 && gousmas[j2][1] == 0) {
                                            printf("\nO JOGADOR %d VENCEU!\n", j1 + 1);
                                            break;
                                        }

                                        j1 = j2;
                                    }
                                    else {
                                        printf("Gousma invalida.\n");
                                    }
                                }
                                else {
                                    printf("Escolha invalida.\n");
                                }
                            }
                            else {
                                printf("Opcao invalida.\n");
                            }
                        }

                        printf("1 - Jogar novamente\n");
                        printf("0 - Voltar ao menu\n");
                        scanf("%d", &jogar);

                    } while (jogar == 1);
                    break;

                default:
                    printf("Opcao invalida.\n");
                    break;
            }
        }

    } while (menu != 0);

    return 0;
}
