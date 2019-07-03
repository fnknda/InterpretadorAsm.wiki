Ciclo de busca
t1:     MAR<-PC (0,12)
ULA<-PC (21,0)
t2:     memória<-MAR (19,13,AV)
t3:     MBR<-memória (17,18,READ)
PC<-ULA (22,1)
t4:     IR<-MBR (3,15)


0- MOV R1, const
t1:     R1<-MBR (11/9/7/5, 15)


1- MOV [R1], R2 
t1:     mar <- r1 (12,10/8/6/4)
t2:     memória <- MAR (19,13,AV)
        mbr <- r2(14,10/8/6/4)
t3:     MBR <- memória (19,16,WRITE)


2- MOV [R1], const 
t1:     mar <- r1(12,10/8/6/4)
t2:     memória <- MAR (19,13,AV)
t3:     MBR <- memória (19,16,WRITE)




3- MOV [const], const
?????
t1:    mar<-mbr
t2:    mem<-mar(av)
       mbr <-aether
t3     mem<-mbr(write)



4- MOV [const], R1
t1:     mar<-mbr(15,12)
t2:     mem<-mar(19,13,av)
        mbr<-r1(14,10/8/6/4)
t3:     mem<-mbr(19,16,write)


5 - MOV R1, [const]
t1:    mar<-mbr(12,15) 
t2:    mem<-mar(19,13,av)
t3:    mbr<-mem(17,18,read)
t4:    r1<-mbr(11/9/7/5,15)


6 - MOV R1,[R2]
t1:    mar<-r2(12,10/8/6/4)
t2:    mem<-mar(19,13,av)
t3:    mbr<-mem(17,18,read)
t4:    r1<-mbr(11/9/7/5,15)


7 - ADD R1, R2
t1:     ULA<- R1 (4/6/8/10,20)
t2:     ULA<-R2 (4/6/810, 21)
t3:     R1<- ULA (22, 5/7/9/11)


8 - ADD R1, constante
t1:     ULA <-REGISTRADOR (20, 10/8/6/4)
t2:     ULA<-MBR (15, 21)
t3:     REGISTRADOR<-ULA (22, 11/9/7/5)


9- SUB R1, R2
t1:     ULA<- R1 (4/6/8/10,20)
t2:     ULA<-R2 (4/6/810, 21)
t3:     R1<- ULA (22, 5/7/9/11)


10- SUB R1, constante
t1:     ULA <-REGISTRADOR (20, 10/8/6/4)
t2:     ULA<-MBR (15, 21)
t3:     REGISTRADOR<-ULA (22, 11/9/7/5)


11- MUL R1, R2
t1:     ULA<- R1 (4/6/8/10,20)
t2:     ULA<-R2 (4/6/810, 21)
t3:     R2<- ULA (22, 5/7/9/11)


12 - MUL R1, constante
t1:      ULA <-REGISTRADOR (20, 10/8/7/4)
t2:     ULA<-MBR (20,15)
t3:     REGISTRADOR<-ULA (22, 11/9/7/5)


13 - DIV R1, R2
t1:    ULA<- R1 (4/6/8/10,20)
t2:     ULA<-R2 (4/6/810, 21)
t3:     R1<- ULA (22, 5/7/9/11)


14 - DIV R1, constante  
t1:     ULA <-REGISTRADOR (20, 10/8/7/4)
t2:     ULA<-MBR (21, 15)
t3:     REGISTRADOR<-ULA (22, 11/9/7/5)


15 - MOD R1, R2
t1:     ULA<- R1 (4/6/8/10,20)
t2:     ULA<-R2 (4/6/810, 21)
t3:     R1<- ULA (22, 5/7/9/11)


16 - MOD R1,constante
t1:     ULA <-REGISTRADOR (22, 10/8/7/4)
t2:     ULA<-MBR (20, 15)
t3:     REGISTRADOR<-ULA (22, 11/9,7,5)


17- JMP 
t1:     PC <- MBR (1,15)
18- JE 
t1:    if (not equals 0) jump ciclo de busca
t2:    PC<- MBR (15,1)
19- JNE
t1:    if (equals 0) jump ciclo de busca
t2:    PC <- MBR (1, 15)
20- JG
t1:    if (less than 0 or 0) jump ciclo de busca
t2:    PC <- MBR (1, 15)
21- JGE
t1:    if (less than 0) jump ciclo de busca
t2:    PC <- MBR (1, 15)
22- JL
t1:    if (greater than 0 or 0) jump ciclo de busca
t2:    PC <- MBR (1, 15)
23-JLE
t1:     if (greater than 0) jump ciclo de busca
t2:    PC <- MBR (1, 15)


24- CMP R1, R2
t1:     ULA<-R1 (4/6/8/10,20)
t2:     ULA<-R2 (4/6/810, 21)


25- MOV R1, R2
t1:R1<-R2 (11/9/7/5,10/8/6/4)


26- CMP R1, constante 
t1:     ULA <-REGISTRADOR (22, 10/8/7/4)
t2:     ULA<-MBR (20, 15)

Notas:

    na multiplicação, caso estoure, reportar OVERFLOW, caso contrário, efetuar: R1 *= R2 ou R1 = R1 * cte
    não precisa guardar resultado 32bits, guarda somente com 16

    todos recebendo o endereço (NÃO utilizar label)

    CMP: sub sem armazenamento de resultados (acerto de flags para saber se é maior, menor ou igual)
    guardar as flags no seu registrador na ULA
