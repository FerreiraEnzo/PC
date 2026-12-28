# Parcial 1ra Fecha 2025


# Ejericico 1)

    Cola datasets[365];     //Ya cargados
    Cola tropicales
    Cola noTropicales;
    sem mutex = 1;
    sem mutexTropicales = 1;
    sem mutexNoTropicales = 1;


    Process Worker [id: 0..4]{
        P(mutex);
        while(not datasets.isEmpty()){
            Dato d = datasets.pop();
            V(mutex);
            boolean ok = Procesar(d);
            if(ok){
                P(mutexTropicales);
                tropicales.push(d);
                V(mutexTropicales);
            }else{
                P(mutexNoTropicales);
                noTropicales.push(d);
                V(mutexNoTropicales);
            }
            P(mutex);
        }
        V(mutex);
    }


# Ejercicio 2)

    Cola c;
    sem espera[N] = (espera[N], 0);
    sem mutex = 1;
    sem pedido;
    Cola hayPedido;

    Process Cliente [id: 0..N-1]{           //Revisar
        Pieza p;
        while(true){
            P(mutex):
            c.push(id);
            V(mutex);
            V(pedido);
            P(espera[id]);
            boolean ok = verificarPieza(p);
        }
    }

    Process impresora {
        int ide;
        while(true) {
            P(pedido);
            P(mutex);
            ide = c.pop();
            V(mutex);
            //Fabricar
            p = obtenerPedido(p);
            imprimirPieza(p);
            V(espera);
        }
    }


# Práctica Repaso

### 1) Resolver los problemas siguientes: 
   
### a) En una estación de trenes, asisten P personas que deben realizar una carga de su tarjeta SUBE en la terminal disponible. La terminal es utilizada en forma exclusiva por cada persona de acuerdo con el orden de llegada. Implemente una solución utilizando únicamente procesos Persona. Nota: la función UsarTerminal() le permite cargar la SUBE en la terminal disponible.  

### b) Resuelva el mismo problema anterior pero ahora considerando que hay T terminales disponibles.

### Las personas realizan una única fila y la carga la realizan en la primera terminal que se libera.

### Recuerde que sólo debe emplear procesos Persona. Nota: la función UsarTerminal(t) le permite cargar la SUBE en la terminal t. 


### A)

    sem mutex = 1;
    Cola c;
    boolean libre = true;
    sem espera[P] = (espera[P], 0);

    Process Persona [id: 0..P-1]{
        P(mutex);
        if(not libre){
            c.push(id);
            V(mutex);
            P(espera[id]);
        }else{
            libre = false;
            V(mutex);
        }
        //UsarTerminal();
        P(mutex);
        if(c.isEmpty()){
            libre = true;
        }else{
            int idAux = c.pop();
            V(espera[idAux]);
        }
        V(mutex);
    }


### B)

    sem mutex = 1;
    Cola c;
    sem espera[P] = (espera[P], 0);
    COla terminales[T];
    int asignada[P];

    Process Persona [id: 0..P-1]{
        int terminal,aux;
        P(mutex);
        if(not terminales.isEmpty()){
            terminal = terminales.pop();
            V(mutex);
        }else{
            c.push(id);
            V(mutex);
            P(espera[id]);
            terminal = asignada[id];
        }
        //UsarTerminal(terminal);
        P(mutex);
        if(c.isEmpty()){
            terminales.push(terminal);
            V(mutex);
        }else{
            int ide = c.pop();
            asignada[ide] = terminal;
            V(mutex);
            V(espera[ide]);
        }
        }

### 2)

Implemente una solución para el siguiente problema. Un sistema debe validar un conjunto de 10000 transacciones que se encuentran disponibles en una estructura de datos. Para ello, el sistema dispone de 7 workers, los cuales trabajan colaborativamente validando de a 1 transacción por vez cada uno. Cada validación puede tomar un tiempo diferente y para realizarla los workers disponen de la función Validar(t), la cual retorna como resultado un número entero entre 0 al 9. Al finalizar el procesamiento, el último worker en terminar debe informar la cantidad de transacciones por cada resultado de la función de validación. Nota: maximizar la concurrencia. 

    Cola c[10000];      //Ya cargada
    int cantidad = 0;
    sem mutexCola = 1;
    sem mutexBarrera = 1;
    sem contador[10] = (contador[10], 1);
    int vecContador[10] = (vecContador[10], 0);

    Process Worker[id: 0..6] {
        text t;
        int i;
        P(mutexCola);
        while(not c.isEmpty()){
            c.pop(t);
            V(mutexCola);
            int resultado = Validar(t);
            P(contador[resultado]);
            vectorContador[resultado] ++; 
            V(contador[resultado]);
            P(mutexCola);
        }
        V(mutexCola);
        P(mutexBarrera);
        cantidad++;
        if(cantidad == 7){
            for i = 0..9 {
                print(i, vectorContador[i]);
            }
        }
        V(mutexBarrera);
    }


### 3)

Implemente una solución para el siguiente problema. Se debe simular el uso de una máquina 
expendedora de gaseosas con capacidad para 100 latas por parte de U usuarios. Además, existe un repositor encargado de reponer las latas de la máquina. Los usuarios usan la máquina según el orden de llegada. Cuando les toca usarla, sacan una lata y luego se retiran. En el caso de que la máquina se  quede sin latas, entonces le debe avisar al repositor para que cargue nuevamente la máquina en forma completa. Luego de la recarga, saca una botella y se retira. Nota: maximizar la concurrencia; mientras se reponen las latas se debe permitir que otros usuarios puedan agregarse a la fila. 


    sem mutex = 1;
    int latas = 100;
    cola fila;
    sem espera[N] = (espera[N], 0);
    sem esperaRepositor = 1;
    sem reposicion = 0;
    boolean libre = true;
    sem listo = 0;

    Process Usuario[id: 0..U-1] {
        P(mutex);
        if(libre) {
            libre = false;
            V(mutex);
        }else{
            fila.push();
            V(mutex);
            P(espera[id]);
        }
         if(latas == 0){
            V(reposicion);
            P(listo);
        }
        latas--;
        P(mutex);
        if(fila.isEmpty()){
            libre = true
        }else{
            int ide = fila.pop();
            V(espera[ide]);
        }
        V(mutex);
    }

    Process Repositor {
        while(true){
            P(reposicion);
            latas = 100;        //semáforo para las latas?
            V(listo);
        }
    } 


# Práctica Semáforos

### 1)B)

##
            //NO ES PASSING THE BATON PORQUE NO PIDE ORDEN. ES EXCLUSIÓN MUTUA PURA. NO IMPORTA QUIEN TOMA EL RECURSO MIENTRAS
            SEA DE A UNO A LA VEZ.

    sem mutex = 1;

    Process Persona [id: 1..N] {
        P(mutex);
        //UsaDetector();
        V(mutex);
    }



### 1)C)

    sem mutex = 3;

    Process Persona [id: 1..N] {
        P(mutex);
        //UsaDetector();
        V(mutex);
    }



### 1)D)

    sem mutex = 3;

    Process Persona [id: 1..N] {

        while(true){
            P(mutex);
            //UsaDetector();
            V(mutex);
        }
    } 


### 2)A)

    historial[N];       //Ya cargado
    int cantBuscar = N DIV 4;       //Cada worker va a iterar la cantidad de elementos / la cantidad de procesos

    Process Worker[id: 1..4] {

        int inicio = id * cantBuscar;
        int fin = (ini + cantBuscar - 1);

        for i = inicio..fin {
            if(historial[i].nivelGravedad == 3){
                writeln(historial[i].ID);
            }
        } 
    }

### 2)B)

    int vectorGlobal[4] = ([4] 0);         // un contador por nivel de gravedad (0..3)
    sem mutex[4] = ([4] 1);                // un mutex por posición del vector global
    int cantBuscar = N div 4;
    vector fallos[N];                      // historial de fallos (ID, nivel) ya cargado

    Process Worker[id: 0..3] {
        int inicio = id * cantBuscar;
        int fin = inicio + cantBuscar - 1;
        int vectorGravedadPorLote[4] = ([4] 0);    // vector local

        for i = inicio..fin {
            vectorGravedadPorLote[fallos[i].nivel]++;
        }

        for j = 0..3 {
            P(mutex[j]);
            vectorGlobal[j] += vectorGravedadPorLote[j];
            V(mutex[j]);
        }
    }



### 2)C)

    Fallo historial[N];
    int vec[4] = ([4] 0);

    Process P[id: 0..3] {
        int cant = 0;
        for i: 0..N-1 {
            if (historial[i].gravedad == id)
                cant = cant + 1;
        }
        vec[id] = cant;
    }



### 3)

    sem mutex = 1;
    Cola c;         //Ya cargada con 5 recursos;
    sem instancias = 5;


    Process Worker[id: 1..P] {

        P(instancias);
        P(mutex);
        c.pop();
        V(mutex);

        //Utiliza el recurso

        P(mutex);
        c.push();
        V(mutex);
        V(instancias);
    }



### 5)A)

    buffer[N];
    int libre, ocupado = 0;
    sem vacio = N;
    sem lleno = 0;


    Process Preparador {
        text dato;

        while(true) {
            // dato = producirDato();
            P(vacio);           //Si tengo espacio en la sala
            buffer[libre] = dato;       //Inserto el dato
            libre = (libre + 1) MOD N;              //Incremento libre
            V(lleno);           //Aviso que inserte un dato
        }
    }

    Process Entregador {
        text d;

        while(true) {
            P(lleno);
            d = buffer[ocupado];
            ocupado = (ocupado + 1) MOD N;
            V(vacio);           //Aviso que hay un lugar libre, es un buffer circular, NO termina.
        }
    }

    
### 6)A)

    sem mutex = 1;

    Process Persona[id: 1..N] {
        P(mutex);
        //Imprimir();
        V(mutex);
    }

### 6)B)

##

    sem mutex = 1;
    boolean libre = true;
    sem espera[N] = ([N],0);
    Cola c;


    Process Persona[id: 1..N] {
        int idAux;

        P(mutex);
        if(not libre) {
            c.push(id);
            V(mutex);
            P(espera[id]);
        }else{
            libre = false;
            V(mutex);
        }

        //Usa el recurso

        P(mutex);
        if(c.isEmpty) {
            libre = true;
        }else{
            idAux = c.pop();
            V(espera[idAux]);
        }
        V(mutex);
    }


### 6)C)
    
    P(turno[N]) = ([N] 1,0,0,0,0...);
    
    Process Persona[id: 1..N] {
        P(turno[id]);
        //Imprimir();
        if(id <> N) {
            V(turno[id + 1]);
        }
    }




### 6)D)    


            //SATISFACE ORDEN DE LLEGADA?
            

    sem mutex = 1;
    sem espera[N] = ([N],0);
    sem llegue = 0;
    sem listo = 0;
    Cola c;

    Process Persona[id: 1..N] {

        P(mutex);
        c.push(id);
        V(mutex);
        V(llegue);
        P(espera[id]);
        //Imprimir();
        V(listo);
    }

    Process Coordinador {
        int ide;

        for i = 1..N {
            P(llegue);
            P(mutex);
            ide = c.pop();
            V(mutex);
            V(espera[ide]);
            P(listo);
        }
    }


### 6)E)

    sem mutex = 1;
    sem mutex2 = 1;
    sem impresoras = 5;
    sem espera[N] = ([N],0);
    sem llegue = 0;
    Cola c;
    Cola colaImpresoras;
    int impAsignada[N];

    Process Persona[id: 1..N] {
        int i;

        P(mutex);
        c.push(id);
        V(mutex);
        V(llegue);
        P(espera[id]);
        i = impAsignada[id];
        //Imprimir();
        P(mutex2);
        colaImpresoras.push(i);
        V(mutex2);
        V(impresoras);
    }

    Process Coordinador {
        int ide,imp;

        for i = 1..N {
            P(impresoras);
            P(mutex2);
            imp = colaImpresoras.pop();
            V(mutex2);
            P(llegue);
            P(mutex);
            ide = c.pop();
            V(mutex);
            impAsignada[ide] = imp;
            V(espera[ide]);
        }
    }

# Práctica de Repaso - Semáforos

### 1)A)

##

    sem mutex = 1;
    boolean libre = true;
    Cola c;
    sem espera[N] = ([N],0);

    Process Persona[id: 1..N] { 
        int idAux;

        P(mutex);
        if(not libre) {
            c.push(id);
            V(mutex);
            P(espera[id]);
        }else {
            libre = false;
            V(mutex);
        }

        usarTerminal();

        P(mutex);
        if(c.isEmpty()){
            libre = true;
        }else{
            idAux = c.pop();
            V(espera[idAux]);
        }
        V(mutex);
    }



### 1)B)

    
    sem mutex = 1;
    sem mutex2 = 1;
    Cola c;
    Cola impresorasLibres;
    sem (espera[N]) = ([N],0);
    int asignada[N];

    Process Persona[id: 1..N] { 
        Terminal t;
        int idAux;

        P(mutex2);
        if(impresorasLibres.isEmpty()){
            c.push(id);
            V(mutex2);
            P(espera[id]);
            t = asignada[id];           //Lee la terminal que le asignaron
        }else{
            t = impresorasLibres.pop();
            V(mutex2);
        }

        usarTerminal(t);

        P(mutex2);
        if(c.isEmpty()){
            impresorasLibres.push(t);       // Si NO hay nadie, libero la terminal
        }else{
            idAux = c.pop();
            asignada[idAux] = t;
            V(espera[idAux]);
        }
        V(mutex2);
    }

### 2)

    Cola transacciones[10000];        //Ya cargado
    sem mutexCola = 1;
    sem mutexVector[9] = ([9],1);
    sem mutexContador = 1;
    int contador = 0;
    int vectorContador[9] = ([9], 0);


    Process Worker [id: 1..7] {
        int t;

        P(mutexCola);
        while(!transacciones.isEmpty()) {
            t = transacciones.pop();
            V(mutexCola);
            Validar(t);
            P(mutexVector[t]);
            vectorContador[t] ++;
            V(mutexVector[t]);
            P(mutexCola);
        }

        V(mutexCola);
        P(mutexContador);
        contador++;
        if(contador == 7) {
            for j = 1..9 {
                writeln(vectorContador[j]);
            }
        }
        V(mutexContador);
    }


### 3)

    Cola c;
    sem espera[U] = ([U],0);
    sem esperaRepositor = 0;
    sem hayLatas = 0;
    sem mutex = 1;
    int cantLatas = 100;       
    boolean libre = true;

    Process Usuario [id: 1..U] {
        int ide;

        P(mutex);
        if(not libre) {
            c.push(id);
            V(mutex);
            P(espera[id]);
        }else{
            libre = false;
            v(mutex);
        }

        if(cantLatas == 0){
            V(esperaRepositor);
            P(hayLatas);
        }

        cantLatas--;        //Usa el recurso

        P(mutex);
        if(c.isEmpty){
            libre = true;
        }else{
            ide = c.pop();
            V(espera[ide]);
        }
        V(mutex);
    }

    Process Repositor {
        while(true) {
            P(esperaRepositor);     //Espera que haya que reponer
            cantLatas = 100;
            V(hayLatas);
        }
    }

# Parcial 1ra Fecha ATIC 2026


    Cola c;
    sem espera[22] = ([22], 0);
    sem mutex = 1;
    sem barrera = 0;
    sem inicio = 0;
    int contador = 0;
    sem termine = 0;
    resultados[22];

    Process Auto [id: 1..22] {
        text res;
        //Ubicarse();

        P(mutex);
        contador++;
        if(contador == 22){
            V(inicio);
        }
        V(mutex);
        P(barrera);
        for i = 1..50 {
            //dar_vuelta();
        }
        P(mutex);
        c.push(id)
        V(mutex);
        V(termine);
        P(espera[id]);
        res = resultados[id];
    }

    Process Comisario {
        int ide;
        boolean ok;

        P(inicio);
        for j = 1..22 {
            V(barrera);
        }

        for y = 1..22 {
            P(termine);
            P(mutex);
            ide = c.pop();
            V(mutex);
            //Revisar(ide,ok);
            if(ok){
                resultados[ide] = y;
            }else{
                resultados[ide] = -1;
            } 
            V(espera[ide]);
        }
    }

# Parcial 1ra Fecha ATIC 2026:


    int contador = 0;
    sem espera[22] = ([22],0);
    sem mutex = 1;
    int resultado[N];
    Cola c;
    sem termine = 0;
    sem barrera = 0;
    sem listo = 0;
    

    Process Auto [id: 1..22] {

        //Ubicarse();
        P(mutex);
        contador++;
        if(contador = 22){
            V(mutex);
            V(listo);    
        }else{
            V(mutex);
        }
        P(barrera);

        for i = 1..50 {
            //darVuelta();
        }

        P(mutex);
        c.push(id);
        V(mutex);
        V(termine);
        P(espera[id]);
        int res = resultado[id];
    }


    Process Comisario {
        
        P(listo);
        for i = 1..22 {
            V(barrera);
        }

        for i = 1..22 {
            P(termine);
            P(mutex);
            int ide = c.pop();
            V(mutex);
            int resul = revisar(ide);
            resultado[ide] = i;
            V(espera[ide]);
        }
    }


# Parcial 2da Fecha MC

### 1)

    sem mutexC = 1;
    sem mutexS = 1;
    sem servidorLibre = 0;
    sem mutexT;
    Cola c;
    Cola servidores;
    Cola trabajos;
    sem hayPedido = 0;
    resultado[C];
    sem espera[C] = ([C],0);
    int resultados[C];
    //Debo usar arreglo[3] para enviarle el trabajo a los servidores.


    Process Cliente [id: 1..C] {
        int sec1,sec2;

        P(mutex);
        c.push(sec1,sec2,id);
        V(mutex);
        V(hayPedido);
        P(esperaC[id]);
        int res = resultados[id];
    }


    Process Coordinador {
        int idS,idCl, s1,s2;

        for i = 1..C {
            P(servidorLibre);
            P(hayPedido);
            idS := servidores.pop();
            s1,s2,idCl := c.pop();
            V(servidorLibre);
            V(hayPedido);
            P(mutexT);
            trabajos.push(s1,s2,idCl);
            V(mutexT);
            V(esperaS[idS]);
        }

        for j = 1..3 {
            P(mutexT);
            trabajos.push(-1,-1,-1);
            V(mutexT);
            V(esperaS[j]);
        }
    }


    Process Servidor [id: 1..3] {
        int s1,s2,idCl;
        boolean seguir = true;

        while(seguir) {
            P(mutexS);
            servidores.push(id);
            V(mutexS);
            V(servidorLibre);
            P(esperaS[id]);             
            P(mutexTrabajos);
            int s1,s2,idCl := trabajos.pop();
            V(mutexTrabajos);
            if(idCl == -1){
                break;      // seguir = false;
            }else{
                int res = Analizar(s1,s2);
                resultados[idCl] = res;
                V(esperaC[idCl]);
            }
        }
    }




