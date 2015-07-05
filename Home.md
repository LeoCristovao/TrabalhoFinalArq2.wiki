**Bem Vindo à Nossa Wiki!**

<sub>Este trabalho tem um objetivo principal, a aceleração do Algoritmo de Mandelbrot usando instruções *SIMD*. Estas instruções são empregadas com o intuito de paralelizar as principais operações aritméticas, isto é, aquelas que estão dentro de laços de repetição. O segundo objetivo é comparar o desempenho do algoritmo projetado em diferentes arquiteturas.


**1 Paralelização de um trecho Interno**

**1.1 Acerca do Método Empregado nas Comparações**

<sub>Os testes abaixo foram feitos no processador *AMD E-350 1.6 GHz*. Como são comparações entre trechos de códigos, não os comparamos em diferentes arquiteturas, uma vez que as modificações que não apresentarem desempenho superior aos trechos de código da versão original serão descartadas e o objetivo é comparar trechos de códigos equivalentes entre si.



**1.2 Paralelização da Atribuição de Zeros**

<sub>Tentamos paralelizar o trecho de código em que atribuía-se zeros aos três elementos do vetor de caracteres color, mas verificamos que o tempo gasto pela versão paralela era maior.
O método empregado foi criar um *loop* de 500.000.000 repetições, uma vez que o tempo consumido por uma atribuição é insignificante. Embora o tempo de execução de uma atribuição seja insignificante, ela é executada várias vezes, porém não sequencialmente, o que dificulta as medições e, por isso, foi criado um código exclusivo para ela.


**1.2.1 Primeira Versão Paralela**


```c
	double time_spent;
	static unsigned char color[3], colorBuffer[5];
	int i;

	clock_t begin=clock(), end;


	for(i=0; i<500000000; i++)
    __asm{
		xor eax, eax
		mov edx, offset color[0]
		mov [edx], eax
	}
	end = clock();
	time_spent = (double)(end - begin) / CLOCKS_PER_SEC;
	printf("\nTempo Consumido: %f\n", time_spent);
```

Saída para o primeiro teste:

<sub>Tempo Consumido: 4.983000

Saída para o segundo teste:

<sub>Tempo Consumido: 4.305000

Saída para o terceiro teste:

<sub>Tempo Consumido: 4.380000

Para o processador Intel Core i7-2670QM CPU @ 2.20GHz 2.20GHz

Saída para o primeiro teste:

<sub>Tempo Consumido: 1.246000

Saída para o segundo teste:

<sub>Tempo Consumido: 1.230000

Saída para o terceiro teste:

<sub>Tempo Consumido: 1.250000

**1.2.2 Segunda Versão Paralela**

```c
	double time_spent;
	static unsigned char color[3], colorBuffer[5];
	int i;

	clock_t begin=clock(), end;


	for(i=0; i<500000000; i++)
    __asm{
		mov dword ptr color[0], 0
	}
	end = clock();
	time_spent = (double)(end - begin) / CLOCKS_PER_SEC;
	printf("\nTempo Consumido:%f\n", time_spent);
```

Saída para o primeiro teste:

<sub>Tempo Consumido: 4.274000

Saída para o segundo teste:

<sub>Tempo Consumido: 4.305000

Saída para o terceiro teste:

<sub>Tempo Consumido: 4.258000

Para o processador Intel Core i7-2670QM CPU @ 2.20GHz 2.20GHz

Saída para o primeiro teste:

<sub>Tempo Consumido: 1.322000

Saída para o segundo teste:

<sub>Tempo Consumido: 1.306000

Saída para o terceiro teste:

<sub>Tempo Consumido: 1.318000


**1.2.3 Versão Original**

```c
	double time_spent;
	static unsigned char color[3];
	int i;

	clock_t begin=clock(), end;

	for(i=0; i<500000000; i++)
	{
		color[0]=0;
		color[1]=0;
		color[2]=0;
	}

	end = clock();
	time_spent = (double)(end - begin) / CLOCKS_PER_SEC;
	printf("\nTempo Consumido:%f\n", time_spent);
```

Saída para o primeiro teste:

<sub>Tempo Consumido: 3.775000

Saída para o segundo teste:

<sub>Tempo Consumido: 3.868000

Saída para o terceiro teste:

<sub>Tempo Consumido: 3.759000

Para o processador Intel Core i7-2670QM CPU @ 2.20GHz 2.20GHz

Saída para o primeiro teste:

<sub>Tempo Consumido: 1.082000

Saída para o segundo teste:

<sub>Tempo Consumido: 1.096000

Saída para o terceiro teste:

<sub>Tempo Consumido: 1.109000


**1.2.3 Conclusão**

<sub>Tendo em vista os resultados do testes, optamos pelo descarte de versões paralelas para zerar o código na versão final da paralelização do algoritmo de Mandelbrot.




**1.3 Paralelização das Operações de Multiplicação de Inteiros**

**1.3 Paralelização das Operações de Multiplicação de Inteiros**

**1.3.1 Método de Testes**

<sub>O método empregado nesta sessão é similar ao da anterior, porém usamos 50.000.000 de repetições.

**1.3.1 Primeira Versão Paralela**

<sub>Há uma consideração importante aqui, no conjunto de instruções *SIMD X86*, não há instruções paralelas de divisão ou de resto para inteiros, apenas para números de ponto flutuante. O que fizemos foi portar o código *Assembly* sequencialmente e paralelizar a multiplicação. Esta tentativa foi catastroficamente mal sucedida.


```asm
	double time_spent;
	static unsigned char color[3];
	int Iteration=1;
	const int IterationMax=256;

	static unsigned char colorAux[]={63,0,127,0,255,0,0,0};
	static unsigned char colorAux2[8];


	int i;
	clock_t begin=clock(), end;

	for(i=0; i<50000000; i++)
              /* exterior of Mandelbrot set = white */
						
		__asm{
			mov eax, 256 //IterationMax
			sub eax, Iteration
											 
			
			xor dx, dx
			push eax
			mov bx, 8
			div  bx
			mov word ptr colorAux2[0], dx
			pop eax
								
			xor dx, dx
			push eax
			mov bx, 4
			div bx
			mov word ptr colorAux2[2], dx
			pop eax
								
			xor dx, dx
			push eax
			mov bx, 2
			div bx
			mov word ptr colorAux2[4], dx
			pop eax
						
			movq mm2, qword ptr colorAux2[0]
					
			//paralelizacao:
				
			PMULLW mm2, qword ptr colorAux[0]
							
			movq qword ptr colorAux2[0], mm2
							
			mov al, colorAux2[0]
			mov color[0], al
								
			mov al, colorAux2[2]
			mov color[1], al
								
			mov al, colorAux2[4]
			mov color[2], al
								
							
			emms
		}

	end = clock();
	time_spent = (double)(end - begin) / CLOCKS_PER_SEC;
	printf("\nTempo Consumido:%f\n", time_spent);

```
Saída para o primeiro teste:

<sub>Tempo Consumido: 4.492000

Saída para o segundo teste:

<sub>Tempo Consumido: 4.212000

Saída para o terceiro teste:

<sub>Tempo Consumido: 4.804000


**1.3.2 Segunda Versão Paralela**

<sub>Outra consideração importante é que, neste código, a parte sequencial foi mantida em c e paralelizamos apenas a multiplicação, em contrapartida, ainda temos que usar a instrução *mov* três vezes para mover três bytes para *color*. O desempenho obtido foi melhor que o da versão anterior.

```asm
	double time_spent;
	static unsigned char color[3];
	int Iteration=1;
	const int IterationMax=256;

	static unsigned char colorAux[]={63,0,127,0,255,0,0,0};//auxiliar pra fazer mult de word com byte
	static unsigned char colorAux2[8];


	int i;
	clock_t begin=clock(), end;

	
	
	for(i=0; i<50000000; i++)
	{
		
	    colorAux2[0]=((IterationMax-Iteration) % 8);  /* Red */
		colorAux2[1]=0;
        colorAux2[2]=((IterationMax-Iteration) % 4);  /* Green */
		colorAux2[3]=0;
        colorAux2[4]=((IterationMax-Iteration) % 2);  /* Blue */
		colorAux2[5]=0;
		
		__asm{
		movq mm2, qword ptr colorAux2[0]
							
		PMULLW mm2, qword ptr colorAux[0] //(%8, %4, %2)*(63, 127, 255)
							
		movq qword ptr colorAux2[0], mm2
								
		mov al, colorAux2[0]
		mov color[0], al
								
		mov al, colorAux2[2]
		mov color[1], al
								
		mov al, colorAux2[4]
		mov color[2], al
								
		emms
		}
	}
	end = clock();
	time_spent = (double)(end - begin) / CLOCKS_PER_SEC;
	printf("\nTempo Consumido:%f\n", time_spent);
```

**1.3.3 Terceira Versão Paralela**

<sub>Aqui, mudamos o modo de escrita em arquivo que, nesta versão, independe de *color*. Escrevemos os *bytes* 0, 2 e 4 de *colorAux2* diretamente no arquivo, e fizemos os testes para esta versão.

```asm
	double time_spent;
	static unsigned char color[3];
	int Iteration=1;
	const int IterationMax=256;

	static unsigned char colorAux[]={63,0,127,0,255,0,0,0};//auxiliar pra fazer mult de word com byte
	static unsigned char colorAux2[8];


	int i;
	clock_t begin=clock(), end;

	
	
	for(i=0; i<50000000; i++)
	{
		
	    colorAux2[0]=((IterationMax-Iteration) % 8);  /* Red */
        colorAux2[2]=((IterationMax-Iteration) % 4);  /* Green */
        colorAux2[4]=((IterationMax-Iteration) % 2);  /* Blue */
		
		__asm{
		movq mm2, qword ptr colorAux2[0]
		PMULLW mm2, qword ptr colorAux[0] //(%8, %4, %2)*(63, 127, 255)
		movq qword ptr colorAux2[0], mm2
       emms
		}
	}
	end = clock();
	time_spent = (double)(end - begin) / CLOCKS_PER_SEC;
	printf("\nTempo Consumido:%f\n", time_spent);
```

Saída para o primeiro teste:

<sub>Tempo Consumido: 0.920000

Saída para o segundo teste:

<sub>Tempo Consumido: 0.951000

Saída para o terceiro teste:

<sub>Tempo Consumido: 1.060000

**1.3.4 Versão Original***
```asm
	double time_spent;
	static unsigned char color[3];
	int Iteration=1;
	const int IterationMax=256;

	int i;
	clock_t begin=clock(), end;

	
	
	for(i=0; i<50000000; i++)
	{
		color[0]=((IterationMax-Iteration) % 8) *  63;  /* Red */
		color[1]=((IterationMax-Iteration) % 4) * 127;  /* Green */ 
		color[2]=((IterationMax-Iteration) % 2) * 255;  /* Blue */
	}
	end = clock();
	time_spent = (double)(end - begin) / CLOCKS_PER_SEC;
	printf("\nTempo Consumido:%f\n", time_spent);
```

Saída para o primeiro teste:

<sub>Tempo Consumido: 0.436000

Saída para o segundo teste:

<sub>Tempo Consumido: 0.452000

Saída para o terceiro teste:

<sub>Tempo Consumido: 0.546000