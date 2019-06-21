Serão 27 diferentes comandos, então os opcodes aqui tem 6 bits de comprimento para todos eles.

Os opcodes utilizados estão definidos aqui (em binário):

###### exemplo:
* 000000 - MOV R1, const
* 000001 - MOV [R1], R2
* 000010 - MOV [R1], const
* 000011 - MOV [const], const
* 000100 - MOV [const], R1
* 000101 - MOV R1, [const]
* 000110 - MOV R1,[R2]
* 000111 - ADD R1, R2
* 001000 - ADD R1, constante
* 001001 - SUB R1, R2
* 001010 - SUB R1, constante
* 001011 - MUL R1, R2
* 001100 - MUL R1, constante
* 001101 - DIV R1, R2
* 001110 - DIV R1, constante
* 001111 - MOD R1, R2
* 010000 - MOD R1,constante
* 010001 - JMP
* 010010 - JE
* 010011 - JNE
* 010100 - JG
* 010101 - JGE
* 010110 - JL
* 010111 - JLE
* 011000 - CMP R1, R2
* 011001 - MOV R1, R2
* 011010 - CMP R1, constante