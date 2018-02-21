# Desarrollador: Óscar Devesa Moreno

Programa para calcular el área de un círculo



'''
#include <stdio.h>
#include <math.h>
#define Pi 3.14159

void main() {
	float r, c;
	printf("Incluye el radio del circulo r: r\n");
	scanf_s("%f", &r);

	c = Pi * r * r;

	printf("El area del circulo es = %f\n", c);

	system("PAUSE");
}


'''