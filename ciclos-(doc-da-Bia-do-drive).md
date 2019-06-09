12.a.        mov R1,R2
        12.b.        mov R1,cte
        12.c.        mov [R1],R2
        12.d.        mov [R1],cte        
        12.e.        mov [cte],cte
        12.f.        mov [cte],R1
        12.g.        mov R1,[cte]
        12.h.        mov R1,[R2]


        12.i.        add R1,R2        * (sub / mul / div / mod)
        12.j.        add R1,cte        * (sub / mul / div / mod)
* na multiplicação, caso estoure, reportar OVERFLOW, caso contrário, efetuar: R1 *= R2 ou R1 = R1 * cte
* não precisa guardar resultado 32bits, guarda somente com 16
        12.k.        jmp
        12.l.        je / jne
        12.m.        jg / jge
        12.n.        jl / jle
*  todos recebendo o endereço (NÃO utilizar label)
        12.o.        cmp
*  sub sem armazenamento de resultados (acerto de flags para saber se é maior, menor ou igual)
* guardar as flags no seu registrador na ULA
