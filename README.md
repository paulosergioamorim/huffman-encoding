# Compactador e Descompactador usando algoritmo de Huffman

Trabalho 2 da disciplina Estruturas de Dados ministrada pela professora Drª Patrícia Dockhorn Costa.
O trabalho tem como objetivo criar dois programas: um compactador e um descompactador, baseados no algoritmo de huffman.

## Compilação

O build usa a biblioteca [nob.h](https://github.com/tsoding/nob.h), incluída no repositório. Basta um compilador C:

```bash
cc -o nob nob.c
./nob
```

São gerados os binários `compacta` e `descompacta`.

## Uso

```bash
./compacta tests/kjv.txt         # gera tests/kjv.txt.comp
./descompacta tests/kjv.txt.comp # recria tests/kjv.txt
```

O arquivo de entrada do `descompacta` deve terminar em `.comp`. **Os arquivos de saída são sobrescritos sem confirmação.**

## Funcionamento

1. Conta a frequência de cada byte da entrada.
2. Constrói a árvore de Huffman, unindo repetidamente os dois nós de menor frequência.
3. Grava o cabeçalho, a árvore serializada e o código de cada byte.

## Formato do arquivo `.comp`

| Parte | Conteúdo |
|---|---|
| Cabeçalho (5 bytes) | 4 magic bytes (complemento bit a bit de `COMP`) e o número de bits válidos no último byte |
| Árvore | Percurso em pré-ordem: `0` para nó interno; `1` seguido do byte para folha |
| Dados | Códigos de Huffman concatenados, a partir do bit mais significativo |

Um arquivo vazio gera apenas o cabeçalho.

## Estrutura

| Arquivo | Responsabilidade |
|---|---|
| `src/compacta.c` | Compactador |
| `src/descompacta.c` | Descompactador |
| `src/node.c`, `src/node.h` | Nós da árvore |
| `src/file_header.h` | Cabeçalho do formato |
| `nob.c` | Script de build |
| `tests/` | Arquivos de entrada de exemplo |
