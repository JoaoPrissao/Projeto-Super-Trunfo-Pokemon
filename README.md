# Super Trunfo Pokémon

Jogo de cartas no terminal, em C: você contra o computador, uma carta para cada lado e um atributo para comparar.

Fiz sozinho, como projeto de Fundamentos da Programação, em 2024, na UTFPR (Engenharia de Computação).

## Como funciona

1. O jogo sorteia uma carta para você e outra para o computador.
2. Você vê só a sua e escolhe o atributo: ataque, defesa, velocidade ou HP.
3. Vence o maior valor.

Uma carta do baralho pode ser a Super Trunfo. Se ela for a sua, você vence com qualquer atributo. Se for a do computador, ele ganha também em caso de empate.

Pelo menu dá para listar as cartas, criar uma nova, jogar uma partida e carregar o baralho do CSV. Ao sair, o baralho é salvo em `data/cartas.bin` e volta na próxima vez. Cabem até 100 cartas.

## Como rodar

Precisa do GCC e do `make`. Rode a partir da pasta do jogo, porque ele procura as cartas em `data/`:

```sh
cd Projeto-Super-Trunfo/super_trunfo
make run
```

No GCC 14 ou mais novo, use:

```sh
make run CFLAGS="-Wall -Wno-error=implicit-function-declaration"
```

Na primeira vez, escolha a opção 4 para carregar as cartas de exemplo e depois a 3 para jogar.

## As cartas

Cada linha de `data/cartas.csv` é uma carta, sem cabeçalho:

```
nome,letra,número,ataque,defesa,velocidade,HP,super trunfo (1 ou 0)
Pikachu,A,1,50.0,60.0,55.0,70.0,1
```

## Organização do código

| Arquivo | O que faz |
|---|---|
| `main.c` | menu |
| `src/cartas.c` | baralho: listar, criar, ler o CSV e salvar em binário |
| `src/jogo.c` | sorteio das cartas e comparação dos atributos |
| `src/io.c` | exportação do baralho, ainda fora do menu |
| `src/utils.c` | limpeza da entrada do teclado |

## O que o projeto usa

`struct` e vetores, leitura de texto com `sscanf`, arquivos binários, divisão do programa em módulos e `makefile`.

---

Projeto de estudo, sem vínculo com a Nintendo, a Game Freak ou a The Pokémon Company, donas da marca Pokémon.
