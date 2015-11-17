#include <stdio.h>
#include <math.h>
#include <time.h>
#include <stdlib.h>
void main(){
	
	int i,j,k;
	int sayi,kupon,bulundu,ySayi;
	int sayilar[6][6],ySayilar[6];
	
	printf("Kac kupon oynuyacaksin :"); scanf("%d",&kupon);
	srand(time(NULL));
	
	for(k=0;k<kupon;k++){
		printf("%d. kupon\n",(k+1));
		for(i=0;i<6;i++){
			do{
				sayi = rand()%49+1;
				ySayi = rand()%49+1;
				bulundu = 0;
				for(j=0;j<i;j++){
					if(sayilar[k][j]==sayi && sayilar[j] ==ySayi){
						bulundu =1;
						break;
					}
				}
			}while(bulundu);
			sayilar[k][i] =sayi;
			ySayilar[i] = ySayi;
			printf("%d\n",sayi);			
			
		}
		printf("\n");
	}
	
	printf("\nSayisal Loto Cekilis Sonuclari :");

	for(i=0;i<6;i++){
		printf("%d  ",ySayilar[i]);
	}	

	for(i=0;i<kupon;i++){
		printf("\n%d. kuponda tutan sayilar :",i+1);
		for(j=0;j<6;j++){
			if(sayilar[i][j] == ySayilar[j]){
				printf("%d ",ySayilar[j]);			
			}
			
		}
	}
	
	getch();
}
