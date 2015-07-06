**Bem Vindo à Nossa Wiki!**

<sub>Este trabalho tem um objetivo principal, a aceleração do Algoritmo de Mandelbrot usando instruções *SIMD*. Estas instruções são empregadas com o intuito de paralelizar as principais operações aritméticas, isto é, aquelas que estão dentro de laços de repetição. O segundo objetivo é comparar o desempenho do algoritmo projetado em diferentes arquiteturas.


**1 Paralelização de Trechos Internos**

**1.1 Paralelização da Atribuição de Zeros**

<sub>Tentamos paralelizar o trecho de código em que atribuía-se zeros aos três elementos do vetor de caracteres color, mas verificamos que o tempo gasto pela versão paralela era maior.
O método empregado foi criar um *loop* de 500.000.000 repetições, uma vez que o tempo consumido por uma atribuição é insignificante. Embora o tempo de execução de uma atribuição seja insignificante, ela é executada várias vezes, porém não sequencialmente, o que dificulta as medições e, por isso, foi criado um código exclusivo para ela.


**1.1 Primeira Versão Paralela**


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



Figura 1.1
```
<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 4.983000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 4.305000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 4.380000

<sub>**Para o processador Intel Core i7-2670QM CPU @ 2.20GHz**

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 1.246000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 1.230000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 1.250000

**1.2 Segunda Versão Paralela**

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



Figura 1.2
```

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 4.274000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 4.305000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 4.258000

<sub>**Para o processador Intel Core i7-2670QM CPU @ 2.20GHz**

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 1.322000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 1.306000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 1.318000


**1.3 Versão Original**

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



Figura 1.3
```

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 3.775000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 3.868000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 3.759000

<sub>**Para o processador Intel Core i7-2670QM CPU @ 2.20GHz**

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 1.082000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 1.096000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 1.109000


**1.4 Conclusão**

<sub>Tendo em vista os resultados do testes, optamos pelo descarte de versões paralelas no trecho do algoritmo de Mandelbrot responsável pela atribuição de zeros no vetor *color*. Portanto essa implementação não será usada na versão que paralelizará as operações em *Cx* e *Cy*.

<sub>Planilha para a comparação dos valores apresentados:

https://docs.google.com/spreadsheets/d/18qOpyeYl8UdDmNtUCZESRdOh3djHfBJIUFSk5pyuCtA/edit#gid=84483678

**1.2 Paralelização das Operações de Multiplicação de Inteiros**

**1.2.1 Método de Testes**

<sub>O método empregado nesta sessão é similar ao da anterior, porém usamos 50.000.000 de repetições.

**1.2.1 Primeira Versão Paralela**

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
			inc eax							 
			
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



Figura 1.4
```

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 4.492000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 4.212000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 4.804000

<sub>**Para o processador Intel Core i7-2670QM CPU @ 2.20GHz**

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 1.279000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 1.297000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 1.278000

**1.2.2 Segunda Versão Paralela**

<sub>Outra consideração importante é que, neste código, a parte sequencial foi mantida em c e paralelizamos apenas a multiplicação. Mudamos o modo de escrita em arquivo que, nesta versão, independe de *color*. Escrevemos os *bytes* 0, 2 e 4 de *colorAux2* diretamente no arquivo, e fizemos os testes para esta versão.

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



Figura 1.5
```

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 0.920000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 0.951000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 1.060000

<sub>**Para o processador Intel Core i7-2670QM CPU @ 2.20GHz**

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 0.624000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 0.612000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 0.608000

**1.2.3 Versão Original**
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



Figura 1.6
```

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 0.436000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 0.452000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 0.546000

<sub>**Para o processador Intel Core i7-2670QM CPU @ 2.20GHz**

<sub>Saída para o primeiro teste:

<sub>Tempo Consumido: 0.137000

<sub>Saída para o segundo teste:

<sub>Tempo Consumido: 0.142000

<sub>Saída para o terceiro teste:

<sub>Tempo Consumido: 0.139000


**1.2.4 Conclusão**

<sub>Mais uma vez a versão original é mais rápida que a versão paralela. Isso se deve ao fato de as instruções *SIMD* demandarem carregamento de dados da memória e depois armazenarem o resultado da multiplicação nela. Os pacotes de 64 bits carregados contém, na verdade, 3 bytes; as multiplicações são de 16 bits (não existe multiplicação paralela de bytes inteiros), e 8 bits de resultado são ignorados. Houvesse instruções de multiplicação paralela de bytes, quiçá teríamos melhor desempenho, pois carregaríamos menos dados da memória e armazenaríamos menos dados nela.



**2 Resultados Finais**

**2.1 Acerca do Método Empregado para os Testes**

<sub>Nesta sessão, usamos a ferramenta *Windows PowerShell* que nos dá o tempo de execução de um programa. Isto elimina a necessidade de usar as funções de tempo da biblioteca *time.h*. Os tempos mostrados aqui estão em minutos e seus múltiplos em escala decimal, i.e., **1min30s seria mostrado como 1,5 minuto**.

**2.2 Versão Paralela com AVX**, ***MandelbrotAVX.c***

<sub>Com o auxilio da biblioteca *immintrin.h*, criamos uma versão paralela usando *AVX*, na qual calculamos quatro valores consecutivos de *Cx* e *Cy* e armazenamos nos vetores *Cxx* e *Cy* que possuem 16384 posições. Após calcular todos os valores de *Cx* e *Cy*, o código entra no *loop* original, com a ressalva de que as operações de cálculo para as coordenadas foram removidas.

```asm
                for(iY=0;iY<iYmax/4;iY++)
		{
			 __m256d ymm0 = _mm256_mul_pd(ymm3, ymm2); //Cy = iY*PixelHeight
			 ymm0 = _mm256_add_pd(ymm0, ymm1);         //Cy = iY*PixelHeight + CyMin
			 __asm{
					//pop esi
					vmovupd [esi], ymm0 //Até aqui ok, os 4 primeiros valores de Cy estão em ymm0
					//preciso incrementar o offset de Cy
					add esi, 32
				  }
			 
			 ymm3 = _mm256_add_pd(ymm3, ymm4);
		}



Figura 2.1 -- Trecho do código MandelbrotAVX.c entre as linhas 70 e 82.
```


```asm
for(iX=0;iX<iXmax/4;iX++)
		{
			 ymm0 = _mm256_mul_pd(ymm3, ymm6); //Cx = iX*PixelWidth
			 ymm0 = _mm256_add_pd(ymm0, ymm5); //Cx = iX*PixelWidth + CxMin
			 __asm{
					//pop esi
					vmovupd [esi], ymm0 //Até aqui ok, os 4 primeiros valores de Cx estão em ymm7
					//preciso incrementar o offset de Cx
					add esi, 32
				  }
			 
			 ymm3 = _mm256_add_pd(ymm3, ymm4);
		}



Figura 2.2 -- Linhas 92 a 104
```


```c
for(iY=0;iY<iYmax;iY++)
        {
             //Cy=CyMin + iY*PixelHeight;
			//cout << Cy[iY] << endl;
             if (fabs(Cy[iY])< PixelHeight[0]/2) Cy[iY]=0.0; /* Main antenna */
             for(iX=0;iX<iXmax;iX++)
             {         
                        //Cx[iX]=CxMin + iX*PixelWidth[0];
                        /* initial value of orbit = critical point Z= 0 */
                        Zx=0.0;
                        Zy=0.0;
                        Zx2=Zx*Zx;
                        Zy2=Zy*Zy;
                        /* */



Figura 2.3 -- Linhas 106 a 119, note que os cálculos de *Cy* e *Cx* estão comentados.
```



<sub>**Resultados de teste para o processador Intel i7-2670QM CPU @ 2.20GHz:**

<sub>Primeira Execução: 1,534

<sub>Segunda Execução: 1,530

<sub>Terceira Execução: 1,535

**2.3 Versão Paralela com MMX,** ***mandelbrotMMX.c***

<sub>Como já comentado na sessão 1, não alcançamos melhor desempenho paralelizando as operações aritméticas mais internas, porém registramos nesta sessão o desempenho da primeira versão MMX criada. Na sessão 2.3, mostraremos o desempenho da segunda versão. O trecho de código modificado corresponde a parte interna do *for* da Figura 1.4 e está entre as linhas 86 e 140 do código fonte.

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Primeira Execução: 5,73807647 minutos

<sub>Segunda Execução: 6,023644835 minutos

<sub>Terceira Execução: 6,35946463 minutos

**2.4 Versão MMX melhorada,** ***mandelbrotMMXmelhorado.c***

<sub>Versão alternativa do código apresentado em 2.3 com menos trechos em *Assembly*. Embora a parte paralelizada ficou mais eficiente, os tempos de execução foram maiores, devido ao modo de escrita em arquivo ter sido fragmentado. Os ganhos temporais para a parte paralela foram verificados na sessão 1.

```c
fwrite(&colorAux2[0],1,1,fp);
fwrite(&colorAux2[2],1,1,fp);
fwrite(&colorAux2[4],1,1,fp);



Figura 2.4 -- Linhas 90 a 92, o modo de escrita separado tornou a execução mais lenta
```

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Primeira Execução: 8,330141277 minutos

<sub>Segunda Execução: 8,06644956 minutos

<sub>Terceira Execução: 8,2132558 minutos

**2.5 Versão Original,** ***mandelbrotOriginal.c***

<sub>**Resultados de teste para o processador** ***AMD E-350 1.6 GHz***:

<sub>Primeira Execução: 5,67485 minutos

<sub>Segunda Execução: 5,335199 minutos

<sub>Terceira Execução: 5,75987 minutos

<sub>**Resultados de teste para o processador** ***Intel i7-2670QM CPU @ 2.20GHz***:

<sub>Primeira Execução: 1,507 minuto

<sub>Segunda Execução: 1,503 minuto

<sub>Terceira Execução: 1,499 minuto

**2.6 Conclusões**

<sub>O uso de instruções *SIMD* com muitos acessos a memória dificilmente tem desempenho superior a uma versão sequencial. Embora as operações aritméticas seja executadas simultaneamente, cada vez que os valores são carregados para os registradores, temos mais acesso à memoria.

<sub>Tabela para a comparação de tempos de execução:

https://docs.google.com/spreadsheets/d/1yl4uCUkPexR8Sjr3Z8Ajxg0mmyCa-oUm6Cl0mGjAM3Q/edit#gid=84483678