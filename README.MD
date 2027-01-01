# Compactador e Descompactador de Huffman

Projeto desenvolvido em C para compactação de arquivos utilizando o algoritmo de Huffman, com programas separados para compactar e descompactar.

## Como compilar

```bash
make
```

Isso gera os executáveis `compressor` e `descompressor`. Sem o Make, compile diretamente:

```bash
gcc -Wall -Wextra -O2 compressor.c -o compressor
gcc -Wall -Wextra -O2 descompressor.c -o descompressor
```
