#include <stdio.h>

void main() {

      //Autor: Angel Molina
	// OPERACIONES LOGICAS 
	float nota ;
	char codigo;
	//printf("A= aprobado, S= suspenso\n");
	printf("  Pon tu nota\n");
	scanf_s("%f", &nota);
	//codigo = nota >= 5.0 ? 'A' : 'S';
	//printf("Nota academica: %c\n", codigo);
	//otra forma
	 if (nota < 4 && nota >= 0) {
		printf("SUSPENSO\n");
	 }
	if (nota >=4  && nota <5) {
		printf("CASI, buen intento\n");
	 }
	if (nota==5) {
		printf("UFF por los pelos\n");
	 }
	if (nota <=10 && nota >5) {
		printf("Aprobado\n");
	 }
	if (nota<0 && nota>10) {
		printf("no te inventes tu nota");
	 }
	{

	}
	system("pause");

}

