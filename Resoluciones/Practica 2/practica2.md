# 1)

1. Existen N personas que deben ser chequeadas por un detector de metales antes de poder 
ingresar al avión.  
a. Analice el problema y defina qué procesos, recursos y semáforos/sincronizaciones 
serán necesarios/convenientes para resolverlo. 
b. Implemente una solución que modele el acceso de las personas a un detector (es decir, 
si el detector está libre la persona lo puede utilizar; en caso contrario, debe esperar).  
c. Modifique su solución para el caso que haya tres detectores.  
d. Modifique la solución anterior para el caso en que cada persona pueda pasar más de 
una vez, siendo aleatoria esa cantidad de veces.  


# b)

    sem mutex = 1;

    Process Persona[id: 0..N-1] {
        P(mutex);
        //Usa el detector 
        V(mutex);
    }

# c)

    sem mutex = 3;

    Process Persona[id: 0..N-1] {
        P(mutex);
        //Usa el detector 
        V(mutex);
    }


# d)

    sem mutex = 3;
    int N;

    Process Persona[id: 0..N-1] {
        for i= 1 to Random(N){
            P(mutex);
            //Usa el detector 
            V(mutex);
        }
    }


# 2)

Un sistema de control cuenta con 4 procesos que realizan chequeos en forma 
colaborativa. Para ello, reciben el historial de fallos del día anterior (por simplicidad, de 
tamaño N). De cada fallo, se conoce su número de identificación (ID) y su nivel de 
gravedad (0=bajo, 1=intermedio, 2=alto, 3=crítico). Resuelva considerando las siguientes 
situaciones: 
a) Se debe imprimir en pantalla los ID de todos los errores críticos (no importa el 
orden). 
b) Se debe calcular la cantidad de fallos por nivel de gravedad, debiendo quedar los 
resultados en un vector global. 
c) Ídem b) pero cada proceso debe ocuparse de contar los fallos de un nivel de 
gravedad determinado. 


# a)

    vector fallos[N];
    int cantBuscar = N div 4;

    Process Worker[id: 0..3]{
        int inicio = id * cantBuscar;
        int fin = (ini + cantBuscar -1);

        for i= ini..fin{
            if(fallos[i].nivel == 3){
                writeln(fallos[i].id);
            }
        }
    }


# b)

    int vectorGlobal[3] = ([3] 0);
    sem mutex[3] = (mutex[3] 1);
    int cantBuscar = N div 4;
    vector fallos[N];
    int contador = 0;
                                    //TODOS CUENTAN TODO
    Process Worker[id: 0..3]{
        int inicio = id * cantBuscar;
        int fin = (ini + cantBuscar -1);
        int vectorGravedadPorLote[3] = (vectorGravedadPorLote[3] 0);    //VECTOR LOCAL 

        for i = ini..fin{
            vectorGravedadPorLote[fallos[i].nivel] ++;   
        }

        for j = 0..3 {
            P(mutex[j]);
            vectorGlobal[j] += vectorGravedadPorLote[j];
            V(mutex[j]);
        }
    } 


# c)

    int vectorGlobal[3] = ([3] 0);
    vector fallos[N];
    int contador = 0;

    Process Worker[id: 0..3]{
        for i = o..N-1{
            if(fallos[N].id == id)
            contador++;
        }
        vectorGlobal[id] = contador;
    } 


# 3)

Un sistema operativo mantiene 5 instancias de un recurso almacenadas en una cola. 
Además, existen P procesos que necesitan usar una instancia del recurso. Para eso, deben 
sacar la instancia de la cola antes de usarla. Una vez usada, la instancia debe ser encolada 
nuevamente para su reúso.  


    Cola c [5];     // Ya cargado
    sem mutex = 1;
    sem instancias = 5;

    Process Worker[id: 0..P-1]{
        P(instancias);
        P(mutex);
        Recurso r = c.pop();
        V(mutex);
        // Usa el recurso 
        P(mutex);       // Bloqueo para devolverlo
        c.push(r);      // Lo devuelvo
        V(mutex);
        V(instancias);
    }


# 4)

Suponga que existe una BD que puede ser accedida por 6 usuarios como máximo al 
mismo tiempo. Además, los usuarios se clasifican como usuarios de prioridad alta y 
usuarios de prioridad baja. Por último, la BD tiene la siguiente restricción: 
• no puede haber más de 4 usuarios con prioridad alta al mismo tiempo usando la BD. 
• no puede haber más de 5 usuarios con prioridad baja al mismo tiempo usando la BD. 
Indique si la solución presentada es la más adecuada. Justifique la respuesta. 


Esta solución tiene un inconveniente porque realiza el P(total) antes del P(alta) o P(baja).
Por ejemplo, si hay 5 procesos de prioridad alta y 5 de prioridad baja, podría suceder que los 5 de prioridad alta se ejecuten primero. En ese caso, el quinto proceso de alta prioridad disminuiría el valor de total con P(total), lo cual no corresponde, dado que la restricción establece que no pueden existir más de 4 usuarios de alta prioridad simultáneamente.

En consecuencia, esta solución no resulta adecuada, porque no respeta correctamente las condiciones de concurrencia establecidas


# 5)

En una empresa de logística de paquetes existe una sala de contenedores donde se 
preparan las entregas. Cada contenedor puede almacenar un paquete y la sala cuenta con 
capacidad para N contenedores. Resuelva considerando las siguientes situaciones: 

a) La empresa cuenta con 2 empleados: un empleado Preparador que se ocupa de 
preparar los paquetes y dejarlos en los contenedores; un empleado Entregador 
que se ocupa de tomar los paquetes de los contenedores y realizar las entregas. 
Tanto el Preparador como el Entregador trabajan de a un paquete por vez. 

b) Modifique la solución a) para el caso en que haya P empleados Preparadores. 

c) Modifique la solución a) para el caso en que haya E empleados Entregadores. 

d) Modifique la solución a) para el caso en que haya P empleados Preparadores y E 
empleados Entregadores. 


# a)
                        //Productor - Consumidor
    sem vacio = N;
    sem lleno = 0;
    buffer[N];
    int ocupado, libre = 0;

    Process Preparador {        //Productor
        text paquete;
        while(true){
            //Producir
            P(vacio);   //Si tengo espacio en la sala
            buffer[libre] = paquete;    //Pongo el contenido en la posición libre
            libre = (libre + 1) mod N;  //Incremento libre
            V(lleno);       //Aviso que un contenedor está lleno
        }
    }


    Process Entregador {        //Consumidor
        text paquete;
        while(true){
            P(lleno);   //Espero que algún contenedor tenga algo
            paquete = buffer[ocupado];      //Agarro el paquete
            ocupado = (ocupado + 1) mod N;  //Incremento la posición para la proxima
            V(vacio);   //Aviso que un contenedor está vacío
        }
    }





# b)

    sem vacio = N;
    sem lleno = 0;
    buffer[N];
    int ocupado, libre = 0;
    sem mutex = 1;

    Process Preparador[id: 0..P-1] {        //Productor
        text paquete;
        while(true){
            //Producir
            P(vacio);   //Si tengo espacio en la sala
            P(mutex);
            buffer[libre] = paquete;    //Pongo el contenido en la posición libre
            libre = (libre + 1) mod N;  //Incremento libre
            V(mutex);       
            V(lleno);       //Aviso que un contenedor está lleno
        }
    }


    Process Entregador {        //Consumidor
        text paquete;
        while(true){
            P(lleno);   //Espero que algún contenedor tenga algo
            paquete = buffer[ocupado];      //Agarro el paquete
            ocupado = (ocupado + 1) mod N;  //Incremento la posición para la proxima
            V(vacio);   //Aviso que un contenedor está vacío
        }
    }



# c)

     sem vacio = N;
     sem lleno = 0;
     sem mutex = 1;
     buffer[N];
     int ocupado, libre = 0;

    Process Preparador {        //Productor
        text paquete;
        while(true){
            //Producir
            P(vacio);   //Si tengo espacio en la sala
            buffer[libre] = paquete;    //Pongo el contenido en la posición libre
            libre = (libre + 1) mod N;  //Incremento libre
            V(lleno);       //Aviso que un contenedor está lleno
        }
    }

    Process Entregador[id: 0..E-1] {        //Consumidor
        text paquete;
        while(true){
            P(lleno);   //Espero que algún contenedor tenga algo
            P(mutex);
            paquete = buffer[ocupado];      //Agarro el paquete
            ocupado = (ocupado + 1) mod N;  //Incremento la posición para la proxima
            V(mutex);
            V(vacio);   //Aviso que un contenedor está vacío
        }
    }


# d)


    sem vacio = N;
    sem lleno = 0;
    buffer[N];
    int ocupado, libre = 0;
    sem mutex = 1;
    sem mutex2 = 1;

    Process Preparador[id: 0..P-1] {        //Productor
        text paquete;
        while(true){
            //Producir
            P(vacio);   //Si tengo espacio en la sala
            P(mutex);
            buffer[libre] = paquete;    //Pongo el contenido en la posición libre
            libre = (libre + 1) mod N;  //Incremento libre
            V(mutex);       
            V(lleno);       //Aviso que un contenedor está lleno
        }
    }


     Process Entregador[id: 0..E-1] {        //Consumidor
        text paquete;
        while(true){
            P(lleno);   //Espero que algún contenedor tenga algo
            P(mutex2);
            paquete = buffer[ocupado];      //Agarro el paquete
            ocupado = (ocupado + 1) mod N;  //Incremento la posición para la proxima
            V(mutex2);
            V(vacio);   //Aviso que un contenedor está vacío
        }
    }


# 6)

Existen N personas que deben imprimir un trabajo cada una. Resolver cada ítem usando 
semáforos: 

a) Implemente una solución suponiendo que existe una única impresora compartida por 
todas las personas, y las mismas la deben usar de a una persona a la vez, sin importar 
el orden. Existe una función Imprimir(documento) llamada por la persona que simula el 
uso de la impresora. Sólo se deben usar los procesos que representan a las Personas. 

b) Modifique la solución de (a) para el caso en que se deba respetar el orden de llegada. 

c) Modifique la solución de (a) para el caso en que se deba respetar estrictamente el 
orden dado por el identificador del proceso (la persona X no puede usar la impresora 
hasta que no haya terminado de usarla la persona X-1). 

d) Modifique la solución de (b) para el caso en que además hay un proceso Coordinador 
que le indica a cada persona que es su turno de usar la impresora. 

e) Modificar la solución (d) para el caso en que sean 5 impresoras. El coordinador le 
indica a la persona cuándo puede usar una impresora, y cual debe usar.  



# a)


    sem mutex = 1;

    Process Persona [id: 0..N-1] {
        P(mutex);
        // Imprimir(documento);
        V(mutex);
    }

# b)

    sem mutex = 1;
    Cola c;
    boolean libre = true;
    sem espera[N] = (espera[N] 0);

    Process Persona [id: 0..N-1] {
        int aux;
        //llega la persona
        P(mutex);
        if(libre){
            libre = false;
            V(mutex);
        }else{
            c.push(id);
            V(mutex);
            P(espera[id]);
        }
        //Imprimir(documento);
        P(mutex);
        if(c.isEmpty()){
            libre = true;
        }else{
            int ide = c.pop();
            V(espera[ide]);
        }
        V(mutex);
    }


# c)

    sem mutex = 1;
    sem espera[N] = (espera[N] 0);
    Cola c;

    Process Persona [id: 0..N-1] {
        P(espera[id]);
        //Imprimir(documento);
        V(espera[id + 1]);
    }


# d)

        sem mutex = 1;
        Cola llamado[N];
        sem espera[N] = (espera[N] 0);
        sem fin = 0;
        sem llegada = 0;

        Process Persona [id: 0..N-1] {
            int aux;
            P(mutex);
            c.push(id);
            V(mutex);
            V(llegada);
            P(llamado[id]);
            //Imprimir(documento);
            V(fin);
        }

        Process Coordinador {
            int aux;
            for i = 0..N-1{
                P(llegada);
                P(mutex);
                int ide = c.pop();
                V(mutex);
                V(llamado[ide]);
                P(fin);    
            }
        }



# e)

        Cola c;
        Cola recursos[5];
        sem mutex = 1;
        sem mutex2 = 1;
        sem llegada = 0;
        sem espera[N] = (espera[N] 0);
        sem libres = 5;


        Process Persona [id: 0..N-1] {
            int aux;
            P(mutex);
            c.push(id);
            V(mutex);
            V(llegada);
            P(espera[id]);
            P(mutex2);
            Recurso r = recursos.pop();
            //Imprimir(recurso,documento);
            recursos.push(r);
            V(libres);
        }

        Process Coordinador {
            int aux;
            while(true){
                P(llegada);
                P(libres);
                P(mutex);
                int ide = c.pop();
                V(mutex);
                V(espera[ide]);    
            }
        }



# 7)

Suponga que se tiene un curso con 50 alumnos. Cada alumno debe realizar una tarea y 
existen 10 enunciados posibles. Una vez que todos los alumnos eligieron su tarea, 
comienzan a realizarla. Cada vez que un alumno termina su tarea, le avisa al profesor y se 
queda esperando el puntaje del grupo (depende de todos aquellos que comparten el 
mismo enunciado). Cuando un grupo termina, el profesor les otorga un puntaje que 
representa el orden en que se terminó esa tarea de las 10 posibles. 

Nota: Para elegir la tarea, suponga que existe una función elegir que le asigna una tarea 
a un alumno (esta función asignará 10 tareas diferentes entre 50 alumnos, es decir, que 5 
alumnos tendrán la tarea 1, otros 5 la tarea 2 y así sucesivamente para las 10 tareas). 


    Cola c;
    int contador = 0;
    sem mutex = 1;
    sem barrera = 0;
    sem comenzar = 0;
    sem llegue = 0;
    int tareas[10] = (tareas[10], 0);
    int puntajes[10] = (puntajes[10], 0);
    sem esperaNota[10] = (esperaNota[10], 0);


    Process Alumno [id: 0..49] {
        int numTarea = elegir();
        
        P(mutex);
        contador++;
        if(contador == C){
            for i = 1..C {
                V(barrera);
            }
        }
        V(mutex);
        P(barrera);
        //Realiza la tarea
        P(mutex);
        c.push(numTarea);
        V(mutex);
        V(llegue);
        P(esperaNota[numTarea]);
        int nota = puntajes[numTarea];
    }

    Process Profesor {
        int numTarea;
        int puntaje = 1;

        for i = 0..49 {
            P(llegue);

            P(mutex);
            c.pop(numTarea);
            V(mutex);

            tareas[numTarea] ++;
            if(tareas[numTarea] == 5){
                puntajes[numTarea] = puntaje;
                
                for j = 0..4 {
                    V(esperaNota[numTarea]);
                }
            }
            puntaje ++;
        }
    }
