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

int compruebaBus (int v[B], int opcion) { //COMPRUEBA SI EL BUS SE ENCUENTRA LLENO
	
	int lleno = 0;

    if (v[opcion-1] == 0) {
    	
	   lleno = 1;
	}
	return lleno;
}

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




```
```