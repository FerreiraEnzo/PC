# Repaso Práctica 2


# Ejercicio 1


### 1)B)

    sem mutex = 1;
    espera[N] = (N,0);
    Cola c;

    Process Persona[id: 1..N] {
        P(mutex);
        //Usa el recurso (pasa por el detector)
        V(mutex);
    }


### 1)C) // Caso de 3 detectores

    sem mutex = 3;

     Process Persona[id: 1..N] {
        P(mutex);
        //Usa el recurso (pasa por el detector)
        V(mutex);
    }



### 1)D)

     sem mutex = 3;

     Process Persona[id: 1..N] {
        while(true){
            P(mutex);
            //Usa el recurso (pasa por el detector)
            V(mutex);
        }
    }



### 2)A)

    vectorFallos[N];
    int cantBuscar = N DIV 4;

    Process Worker[id: 0..3] {
        int inicio = cantBuscar * id;
        int fin = (ini + cantBuscar - 1) ;

        for i = ini..fin {
            if(vectorFallos[i].nivelGravedad = 3){
                writeln(vectorFallos[i].ID);
            }
        }
    }



### 2)B)

    vectorFallos[N];
    int cantBuscar = N DIV 4;
    vectorContadorGlobal[4] = ([4],0);
    sem mutex = 1;

    //TODOS CUENTAN TODO

    Process Worker[id: 0..3] {
        int inicio = cantBuscar * id;
        int fin = (ini + cantBuscar - 1);
        int vectorContador[4] = ([4], 0);

        for i = ini..fin {
            vectorContador[vectorFallos[i].nivel] ++;
        }

        P(mutex);

        for j = 0..3 {
            vectorContadorGlobal[j] += vectorContador[j];
        }

        V(mutex);

    }
    

### 2)C)

    vectorFallos[N];
    vectorContadorGlobal[4] = ([4],0);
    sem mutex = 1;

    //Están haciendo solo lectura todos, por eso no se requiere semáforo.

    Process Worker[id: 0..3] {
        int contador = 0;

        for i = N {
            if(vectorFallos[i].nivel == id){
                contador ++;
            }
        }

        vectorContadorGlobal[id] = contador;
    }




### 3)

    sem recurso = 5;
    sem mutex = 1;
    Cola c[5];


    Process Worker[id: 1..P] {

        P(recurso);
        P(mutex);
        Recurso r = c.pop();
        V(mutex);

        //Usa el recurso

        P(mutex);
        c.push(r);
        V(mutex);
        V(recurso);
    }



### 5)A)

    buffer[N];
    sem vacio = N;
    sem lleno = 0;
    int ocupado = 0;        //Para manejar las posiciones, enteras!!
    int libre = 0;          //Para manejar las posiciones, enteras!!



    Process Preparador {
        texto paq;

        while(true) {
            //paq = prepararPaquete();
            P(vacio);       //Me fijo si hay espacio en el buffer
            buffer[libre] = paq;        //Dejo el paquete en la posicion libre
            libre = (libre + 1) mod N;    //Posiciono a libre en la próxima posición libre
            V(lleno);       //Aviso que hay una posición llena
        }
    }


    Process Entregador {

        texto paquete;

        while(true) {
            P(lleno);   //Espero que alguna posición esté llena
            paquete = buffer[ocupado];      //Obtengo el paquete
            ocupado = (ocupado + 1) mod N;      //Incremento a la siguiente posición ocupada 
            V(vacio);          //Aviso que esa posición que saqué ya está vacía porque saqué el elemento.
        }
    }
    

### 5)B)

    buffer[N];
    sem vacio = N;
    sem lleno = 0;
    sem mutexPreparador = 1;
    int ocupado = 0;        //Para manejar las posiciones, enteras!!
    int libre = 0;          //Para manejar las posiciones, enteras!!



    Process Preparador[id: 1..P] {
        texto paq;

        while(true) {
            //paq = prepararPaquete();
            P(vacio);       //Me fijo si hay espacio en el buffer
            P(mutexPreparador);
            buffer[libre] = paq;        //Dejo el paquete en la posicion libre
            libre = (libre + 1) mod N;    //Posiciono a libre en la próxima posición libre
            V(mutexPreparador);
            V(lleno);       //Aviso que hay una posición llena
        }
    }


    Process Entregador {

        texto paquete;

        while(true) {
            P(lleno);   //Espero que alguna posición esté llena
            paquete = buffer[ocupado];      //Obtengo el paquete
            ocupado = (ocupado + 1) mod N;      //Incremento a la siguiente posición ocupada 
            V(vacio);          //Aviso que esa posición que saqué ya está vacía porque saqué el elemento.
        }
    }



### 5)C)


    buffer[N];
    sem vacio = N;
    sem lleno = 0;
    sem mutexEntregadores = 1;
    int ocupado = 0;        //Para manejar las posiciones, enteras!!
    int libre = 0;          //Para manejar las posiciones, enteras!!
    

    Process Preparador {
        texto paq;

        while(true) {
            //paq = prepararPaquete();
            P(vacio);       //Me fijo si hay espacio en el buffer
            buffer[libre] = paq;        //Dejo el paquete en la posicion libre
            libre = (libre + 1) mod N;    //Posiciono a libre en la próxima posición libre
            V(lleno);       //Aviso que hay una posición llena
        }
    }


    Process Entregador [id: 1..E] {

        texto paquete;

        while(true) {
            P(lleno);   //Espero que alguna posición esté llena
            P(mutexEntregador);
            paquete = buffer[ocupado];      //Obtengo el paquete
            ocupado = (ocupado + 1) mod N;      //Incremento a la siguiente posición ocupada 
            V(mutexEntregador);
            V(vacio);          //Aviso que esa posición que saqué ya está vacía porque saqué el elemento.
        }
    }



### 5)D)

    buffer[N];
    sem vacio = N;
    sem lleno = 0;
    sem mutexEntregadores = 1;
    sem mutexPreparadores = 1;
    int ocupado = 0;        //Para manejar las posiciones, enteras!!
    int libre = 0;          //Para manejar las posiciones, enteras!!
    

    Process Preparador {
        texto paq;

        while(true) {
            //paq = prepararPaquete();
            P(vacio);       //Me fijo si hay espacio en el buffer
            P(mutexPreparadores);
            buffer[libre] = paq;        //Dejo el paquete en la posicion libre
            libre = (libre + 1) mod N;    //Posiciono a libre en la próxima posición libre
            V(mutexPreparadores);
            V(lleno);       //Aviso que hay una posición llena
        }
    }


    Process Entregador [id: 1..E] {

        texto paquete;

        while(true) {
            P(lleno);   //Espero que alguna posición esté llena
            P(mutexEntregador);
            paquete = buffer[ocupado];      //Obtengo el paquete
            ocupado = (ocupado + 1) mod N;      //Incremento a la siguiente posición ocupada 
            V(mutexEntregador);
            V(vacio);          //Aviso que esa posición que saqué ya está vacía porque saqué el elemento.
        }
    }



### 6)A)

    sem mutex = 1;

    Process Persona [id: 1..N] {
        P(mutex);
        //Imprimir(documento);
        V(mutex);
    }



### 6)B)

    sem mutex = 1;
    Cola c;
    boolean libre = true;
    sem espera[N] = (N,0);

    Process Persona [id: 1..N] {
        int idSiguiente;
        //Llega la persona
        P(mutex);
        if(libre){
            libre = false;
            V(mutex);
        }else{
            c.push(id);
            V(mutex);
            P(espera[id]);
        }

        //Usa el recurso

        P(mutex);
        if(c.isEmpty()){
            libre = true;
        }else{
            idSiguiente = c.pop();
            V(espera[idSiguiente]);
        }
        V(mutex);
    }



### 6)C)

    sem mutex = 1;
    Cola c;
    sem espera[N] = (N,0);

    Process Persona [id: 1..N] {
        
        P(espera[id]);      //Espero a que mi id Anterior me despierte
        //Imprimir(documento);
        if(id < N - 1){
            V(espera[id + 1]);
        }
    }


### 6)D)

    Cola c;
    boolean libre = true;
    sem espera[N] = (N,0);
    sem aviso = 0;
    sem termine = 0;
    sem mutex = 1;

    Process Persona [id: 1..N] {

        P(mutex);
        c.push(id);
        V(mutex);
        V(aviso);
        P(espera[id]);
        //Imprimir(documento);
        V(termine);
    }

    Process Coordinador {
        int idPersona;

        for i = 1..N {
            P(aviso);
            P(mutex);
            idPersona = c.pop();
            V(mutex);
            V(espera[idPersona]);
            P(termine);
        }
    }



### 6)E)    Correcta, con matices.


    Cola c;
    sem libres = 5;
    sem mutex = 1;
    sem espera[N] = ([N],0);
    Cola recursos[5];
    sem aviso = 0;

    Process Persona [id: 1..N] {

        P(mutex);
        c.push(id);
        V(mutex);
        V(aviso);
        P(espera[id]);
        P(mutex);
        Recurso r = recursos.pop();
        V(mutex);
        
        //Imprimir(documento);

        P(mutex);
        recursos.push(r);
        V(mutex);
        V(libres);
    }

    Process Coordinador {
        int idPersona;

        for i = 1..N {
            P(aviso);
            P(libres);
            P(mutex);
            idPersona = c.pop();
            V(mutex);
            V(espera[idPersona]);
        }
    }


# Práctica Repaso

### 1)A)

    Cola c;
    boolean libre = true;
    sem mutex = 1;
    sem espera[P] = ([P],0);


    Process Persona [id: 1..P] {
        int idSiguiente;

        P(mutex);
        if(libre){
            libre = false;
            V(mutex);
        }else{
            c.push(id);
            V(mutex);
            P(espera[id]);
        }

        //UsarTerminal();

        P(mutex);
        if(c.isEmpty()){
            libre = true;
        }else{
            idSiguiente = c.pop();
            V(espera[idSiguiente]);
        }

        V(mutex);
    }



### 1)B)

    sem mutex = 1;
    sem turno[N] = ([N] 0);
    Cola c;
    Cola tDisponibles;               // todas las terminales, cargadas al inicio
    Terminal asignada[N];

    Process Persona[id: 0..N-1] {
        Terminal tt;
        int sig;

        P(mutex);
        if (not empty(tDisponibles)) {
            pop(tDisponibles, tt);
            V(mutex);
        } else {
            push(c, id);
            V(mutex);                    // se libera antes de dormirse
            P(turno[id]);
            tt = asignada[id];
        }

        UsarTerminal(tt);

        P(mutex);
        if (empty(c)) {
            push(tDisponibles, tt);
        } else {
            pop(c, sig);
            asignada[sig] = tt;
            V(turno[sig]);
        }
        V(mutex);
    }

### 1)B)

    sem mutex = 1;
    sem espera[N] = ([N],0);
    Cola c;
    Cola tDisponibles;          //Todas las terminales, cargadas al inicio
    vector asignada[N];

    Process Persona {

        Terminal t;
        int sig;

        P(mutex);
        if(not empty(tDisponibles)){
            t = tDisponibles.pop();
            V(mutex);
        }else{
            c.push(id);
            V(mutex);
            P(espera[id]);
            t = asignada[id];
        }
        
        //UsarTerminal(t);

        P(mutex);
        if(c.isEmpty()){
            tDisponibles.push(t);
        }else{
            sig = c.pop();
            asignada[sig] = t;
            V(espera[sig]);
        }

        V(mutex);
    }

### 2)

    Cola transacciones[10000];     //Estructura inicial, ya cargada
    int vectorContador[10] = ([10],0);
    sem contador[10] = ([10],1);
    sem mutex = 1;
    int contador = 0;
    sem barrera = 0;



    Process Worker[id: 1..7] {
        Transaccion t;

        P(mutex);
        while(not transacciones.isEmpty()) {
            t = transacciones.pop();
            V(mutex);
            int res = Validar(t);
            P(contador[res]);
            vectorContador[res] ++;
            V(contador[res]);
            P(mutex);
        }
        V(mutex);
        P(barrera);     // Es un mutexBarra, por el contador creo.
        contador++;
        if(contador == 7){
            for i = 0.9 {
                writeln(vectorContador[i]);
            }
        }
        V(barrera);
    }



### 3)


    Cola c;
    int cantidadLatas = 100;
    sem mutex = 1;
    sem espera[N] = ([N], 0);
    sem esperaRepositor = 0; 
    sem esperaLatas = 0;
    boolean libre = true;


    Process Usuario [id: 1..N] {
        int idSiguiente;

        P(mutex);
        if(libre){
            libre = false;
            V(mutex);
        }else{
            c.push(id);
            V(mutex);
            P(espera[id]);
        }

        if(cantidadLatas == 0) {
            V(esperaRepositor);
            P(esperaLatas);
        }

        cantidadLatas --;

        P(mutex);
        if(c.isEmpty()){
            libre = true;
        }else{
            idSiguiente = c.pop();
            V(espera[idSiguiente]);
        }

        V(mutex);
    }



    Process Repositor {

        while(true) {
            P(esperaRepositor);
            cantidadLatas = 100;
            V(esperaLatas);
        }
    }
