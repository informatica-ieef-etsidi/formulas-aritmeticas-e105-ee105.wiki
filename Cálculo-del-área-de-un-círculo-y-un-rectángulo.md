//Desarrollador: Manuel Pérez

Código:

***
#include<stdio.h>
#define PI 3.1416

int main() {
	printf("Hola Mundo\n");

	float r, a, l, s, y;
	
	printf("Vamos a calcular el area de una circunferencia de radio, r\n" "Inserte el valor de r: ");
	scanf_s("%f", &r);
	
	a = PI* r * r;

	printf("El resultado del area es: %.2f\n", a);

	printf("Vamos a calcular el area de un cuadrado de lado, l\n" "Inserte el valor de l: ");
	scanf_s("%f", &l);

	s = l * l;

	printf("Tu cuadrado tiene un area de: %.2f\n", s);

	getchar();
	printf("El area del cuadrado es mayor que el del circulo = %d\n", s > a);
	printf("El area del cuadrado es menor que el del circulo = %d\n", s < a);


	system("pause");
	return 0;


}
***