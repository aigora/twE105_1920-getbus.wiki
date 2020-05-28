Desde el menú principal podemos ver los servicios que ofrece la aplicación y sus precios.
Tanto los destinos, como los descuentos, como la comida y bebida, se encuentran en ficheros (para que en caso de cambiar o añadir cualquier cosa fuese más sencillo). 
Cuando queremos abrir un menú para ver los precios o descuentos, la aplicación simplemente abre el fichero por medio de una función.
Solo indicando el nombre en el menú principal abre el fichero y lo muestra al cliente.

`void leerfichero (char nombreFich[]) {`

Al iniciar la compra de billetes, se indica cuantos se quieren reservar.
Varias funciones leen un fichero en el que se indican las plazas disponibles para cada destino e indican por pantalla si hay suficientes plazas y en caso de haberlas, modifican el fichero para reservar las plazas.

```
void guardaplaza (int v[B]) { //ABRE EL FICHERO DE PLAZAS DE CADA BUS Y LO GUARDA EN UN VECTOR
	
	FILE *buses;
	
	int i = 0, fin, disponibles;
	
	buses = fopen ("buses.txt", "r");
	
	fin = fscanf (buses, "%d", &disponibles);
	
	while (fin != EOF) {
	
	   v[i] = disponibles;
	   i++;
	   fin = fscanf (buses, "%d", &disponibles);
	}
	fclose (buses);
}
```
```
int compruebaPlaza (int v[B], int opcion) {  //ASEGURA QUE EL NUMERO DE PLAZAS INTRODUCIDAS NO SEA SUPERIOR AL DISPONIBLE
	
	int nplazas;
	
	scanf ("%d", &nplazas);
	fflush (stdin);

    while (nplazas > v[opcion-1]) {

       printf ("Lo sentimos, el numero introducido es mayor que el numero de plazas disponibles. Intentalo de nuevo\n\n");
       scanf ("%d", &nplazas);
   }
   return nplazas;	
}
```
```
int compruebaBus (int v[B], int opcion) { //COMPRUEBA SI EL BUS SE ENCUENTRA LLENO
	
	int lleno = 0;

    if (v[opcion-1] == 0) {
    	
	   lleno = 1;
	}
	return lleno;
}
```
```
int llenaPlazas (autobuses bus, int nplazas) { //LLENA LAS PLAZAS DEL BUS
	
	int i, contador = 0;
	
	for (i = 0; i < nplazas; i++) {
	
	    bus.plaza[i] = 1;
	}
	
	for (i = 0; i < A; i++) { //CUENTA EL NUMERO DE PLAZAS QUE SE HAN AÑADIDO
	
	    if (bus.plaza[i] == 1) {
		
		    contador++;
		}
	}
	return contador;
}
```


Para organizar mejor las plazas y precios de los buses, se usa una estructura en la que se guardan estos dos parámetros. En las funciones anteriores se utiliza el número de plazas y en el menú principal el precio para poder calcularlo al adquirir los billetes.
```
typedef struct {
	int plaza[A];
	float precio;
} autobuses;
```


Al realizar el registro, se emplea una función que utiliza un fichero para almacenar los datos de los clientes.
En ese fichero se guarda el nombre y los apellidos del cliente y su número de teléfono.

La función pide el nombre y en caso de no estar registrado, lo registra pidiendo el número para terminar con el proceso.
En caso de que el número de teléfono no tenga 9 cifras indica que no es correcto y cuando se termina el registro indica al cliente que obtendrá un descuento del 10%.

```
void registro (char op) {
	//COMPRUEBA SI YA ESTAS REGISTRADO Y ADEMAS SI TU NUMERO TIENE 9 CIFRAS
	
	FILE *registro;
	
	int n = 100, encontrado = 0, longitud;
	
	char nom[n];
	
	registro = fopen ("registro.txt", "r");
	
	printf ("Introduce tu nombre y apellidos\n\n");
	
	gets (nom); 
	
	while (fgets (cliente.nombre, n, registro) != NULL) {
		
		if (strncmp(nom, cliente.nombre, strlen(nom)) == 0) {
			
			encontrado = 1;
		}
	}
	
	fclose (registro);
	
	if (encontrado == 1) {
	
	   printf ("Tu nombre y numero de telefono ya estan registrados\n\n");
	   system("pause");
	}
	
	else {
	
	registro = fopen ("registro.txt", "a");
	
	system("cls");
	
	printf ("Tu nombre no figura en el registro.\n\nRegistrate ahora %s:\n\n", nom);
	
	strncpy(cliente.nombre,nom, 100);
	
	system("pause");
	
	system("cls");
	
	printf ("Introduce un telefono de contacto\n\n");
	
	scanf ("%s", cliente.telefono);
		
	longitud = strlen (cliente.telefono);
			
	while (longitud != 9) {
			
	    printf ("ERROR. Tu numero no tiene 9 cifras\n\n");
		scanf ("%s", cliente.telefono);
		longitud = strlen (cliente.telefono);
	}
		
	fputs (cliente.nombre, registro);
		
	fprintf (registro, " ");
	
	fprintf (registro, "%s", cliente.telefono);
	
	fprintf (registro, "\n");
	
	fclose (registro);
	
	system("cls");
	
	printf("Gracias por registrarse en GETBUS. Obtendra un 10 %% de descuento en el pago final\n\n");
	
	system("pause");
	
	}
}
```
Esta función se ayuda de una estructura para almacenar los datos de los clientes.

```
struct {
    char nombre[100];
    char telefono[15];
} cliente;
```


Antes de realizar los registros, la aplicación comprueba que el cliente no es un robot generando un número aleatorio que muestra por pantalla y que el cliente debe introducir de nuevo.
Para ello se usa una función que genera este número de forma aleatoria.

```
int numAleatorio (int a) {

    int num;
	srand (time(0)); /*GENERADOR NUMERO ALEATORIO*/
	num = rand()%50001;
    
	return num;
}
```


Para la reserva de la comida, se utiliza una función que va preguntando al cliente que productos quiere y en caso de quererlos, cuantos quiere.
Finalmente, la aplicación hace una suma con los productos que se han seleccionado para devolver el numero que es el precio de estos mismos y poder sumarlos al total con los asientos.

```
float comida (autobuses bus) { //CALCULA EL COSTE DE SERVICIO DE COMIDA
	
	int i, eleccion, selec, num, C = 3;
	float precioComida[C];
	float total = 0;
	
	for (i = 0; i < C; i++) { //GUARDAMOS EN CADA COMPONENTE DEL VECTOR EL PRECIO DE CADA ARTICULO
		
		if (i == 0) {
			
			precioComida[i] = 3; //REFRESCO
		}
		
		if (i == 1) {
			
			precioComida[i] = 2; //PATATAS
		}
		
		if (i == 2) {
			
			precioComida[i] = 5;  //SANDWICH
		}
	}
	
	system ("pause");
	system("cls");
	
	printf ("Si desea consumir alguno de nuestros articulos pulse 1. En caso contrario pulse 2\n\n");
	
	leerfichero("comida.txt");
	
	printf ("\n");
	
	scanf ("%d", &eleccion);
	getchar();
	fflush (stdin);
	
	while (eleccion != 1 && eleccion != 2) {
		
		printf ("Opcion incorrecta. Por favor, introduzcala de nuevo\n\n");
		scanf ("%d", &eleccion);
		getchar();
	}
	
	if (eleccion == 1) {
		
		printf ("Desea tomar algun refresco? Pulse 1 en caso afirmativo. Otra tecla en caso contrario\n\n");
		scanf ("%d", &selec);
		getchar();
		fflush (stdin);
		
		if (selec == 1) {
			
			printf ("Por favor, seleccione el numero de refrescos que desea encargar:\n\n");
			scanf ("%d", &num);
			getchar();
			fflush (stdin);
			total = precioComida[selec-1]*num;
		}
		
		printf ("Desea tomar patatas fritas? Pulse 2 en caso afirmativo. Otra tecla en caso contrario\n\n");
		scanf ("%d", &selec);
		getchar();
		fflush (stdin);
		
		if (selec == 2) {
			
			printf ("Por favor, seleccione el numero de bolsas de patatas que desea encargar:\n\n");
			scanf ("%d", &num);
			getchar();
			fflush (stdin);
			total = total + precioComida[selec-1]*num;
		}
		
		printf ("Desea tomar algun sandwich? Pulse 3 en caso afirmativo. Otra tecla en caso contrario\n\n");
		scanf ("%d", &selec);
		getchar();
		fflush (stdin);
		
		if (selec == 3) {
			
			printf ("Por favor, seleccione el numero de sandwichs que desea encargar:\n\n");
			scanf ("%d", &num);
			getchar();
			fflush (stdin);
			total = total + precioComida[selec-1]*num;
		}
	}
	
	if (eleccion == 2) {
		
		printf ("Sentimos que no desee consumir nada durante el viaje. A continuacion comienza el proceso de pago\n\n");
	}
	return total;
}
```


Para aplicar el descuento al precio final se utiliza una función que llama primero a la función del numero aleatorio y después a la función de registro para comprobar que el cliente está registrado.
En caso de estarlo modifica el precio y devuelve el precio final con el descuento aplicado.

```
float descuentos (float total, char op) { //APLICA EL DESCUENTO A LA CANTIDAD TOTAL
	
	op = 'R'; //MODIFICAMOS LA COPIA DEL PARAMETRO PARA USO DE FUNCION REGISTRO
	
	int eleccion, naleatorio, codigo;
	
	system ("pause");
	system("cls");
	
	printf ("Desea obtener descuento del 10%%? Para ello debe registrarse. 1 - Afirmativo. Otra tecla en caso contrario\n\n");
	
	scanf ("%d", &eleccion);
	getchar();
	fflush (stdin);
	
	if (eleccion == 1) {
		
		naleatorio = numAleatorio(1);
		printf ("Verificacion de codigo: %d\n\n", naleatorio);
		scanf ("%d", &codigo);
		getchar();
		fflush (stdin);
		
		system("cls");
		
		while (compruebaRobot (codigo, naleatorio) != 1) {
		
		    printf ("Introduce de nuevo el codigo: %d\n\n");
			scanf ("%d", &codigo);
			getchar();
		}
			
		registro (op);
		
		total = total*0.9;
		printf ("Le agradecemos que haya confiado en nosotros al aplicar su descuento\n\n");
	}
	
	else {
		
		printf ("Sentimos que no desee ningun descuento\n\n");
	}
	
	return total;
}
```


Por ultimo, para realizar el pago, se utiliza el siguiente código.
Este comprueba que la tarjeta introducida por el usuario tenga 16 dígitos numéricos.

```
if ((notarjeta == 0) && (op >= 1 && op <= 8)) {
			
			printf ("Introduce tu numero de tarjeta:\n\n");
			
			scanf ("%s", numtarjeta);
			
			fflush (stdin);
			
			while (strlen (numtarjeta) != 16) {
				
				system ("cls");
				printf ("ERROR. El numero introducido no tiene 16 cifras. Introduzcalo de nuevo\n\n");
				scanf ("%s", numtarjeta);
			}
			
			printf ("Su numero de tarjeta se ha guardado correctamente\n\n");
			
			for (i = 0; i < 16; i++) {
				
				printf ("%c ", numtarjeta[i]);
			}
			
			printf ("\n\nSus tickets se estan imprimiendo. Gracias por confiar en GETBUS. Que tenga un buen viaje\n\n");
			
			system ("Pause");
			getchar();
			}
```