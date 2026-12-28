# Práctica 3 - Monitores

# Ejercicio 1

a. ¿El código funciona correctamente? 
Justifique su respuesta.

b. ¿Se podría simplificar el programa? ¿Sin 
monitor? ¿Menos procedimientos? ¿Sin 
variable condition? En caso afirmativo, 
rescriba el código.

c. ¿La solución original respeta el orden de 
llegada de los vehículos? Si rescribió el código 
en el punto b), ¿esa solución respeta el orden 
de llegada?


Monitor  Puente 
    cond cola;  
    int cant= 0; 
 
    Procedure entrarPuente () 
         while ( cant > 0) wait (cola); 
         cant = cant + 1;    
    end; 
 
    Procedure salirPuente () 
        cant = cant – 1; 
        signal(cola); 
    end; 
End Monitor;  
 
Process Auto [a:1..M] 
   Puente. entrarPuente (); 
   “el auto cruza el puente” 
   Puente. salirPuente(); 
End Process; 


# Respuesta

A) Hay un error en vez de un while, debería ser con un if el chequeo. No respeta el orden de llegada porque se sigue el protocolo signal and continue, por lo tanto, cuando un auto hace el signal(cola), igualmente otro auto nuevo podría llegar chequear el while y cruzar el puente dejando al auto que saqué de la cola esperando.

B) Sin monitor no se podría, menos procedimientos entiendo que no y sin variable condition tampoco porque se necesita para mantener el orden de llegada.

C) La solución original no respeta el orden de llegada porque se sigue el protocolo signal and continue, por lo tanto, cuando un auto hace el signal(cola), igualmente otro auto nuevo podría llegar, chequear el while y cruzar el puente dejando al auto que saqué de la cola esperando.

No hay errores, porque no pide orden de llegada.

# Ejercicio 2

Existen N procesos que deben leer información de una base de datos administrada por un 
motor que admite un número limitado de consultas simultáneas. 
a) Analice el problema y defina qué procesos, recursos y monitores/sincronizaciones 
serán necesarios/convenientes para resolverlo. 
b) Implemente el acceso a la base de datos por parte de los procesos, sabiendo que el 
motor de la base de datos puede atender a lo sumo 5 consultas de lectura simultáneas. 


### B)


    Process Lector [0..N-1]{
        BD.conectar();
        // Leo de la BD
        BD.salir();
    }

    Monitor BD {
        int maximo = 5;
        int actual;
        cond cola;

        Procedure entrar(){
            if(actual == maximo){
                wait(cola);
            }else{
                actual++;
            }
        }

        Procedure salir(){
            actual--;
            signal(cola);
        }
    }


# Ejercicio 3

Existen N personas que deben fotocopiar un documento. La fotocopiadora sólo puede ser 
usada por una persona a la vez. Analice el problema y defina qué procesos, recursos y 
monitores serán necesarios/convenientes, además de las posibles sincronizaciones requeridas 
para resolver el problema. Luego, resuelva considerando las siguientes situaciones: 

a) Implemente una solución suponiendo que no importa el orden de uso. Existe una función 
Fotocopiar() que simula el uso de la fotocopiadora.  

b) Modifique la solución de (a) para el caso en que se deba respetar el orden de llegada. 

c) Modifique la solución de (b) para el caso en que se deba dar prioridad de acuerdo con la 
edad de cada persona (cuando la fotocopiadora está libre, la debe usar la persona de mayor 
edad entre las que estén esperando para usarla). 

d) Modifique la solución de (a) para el caso en que se deba respetar estrictamente el orden 
dado por el identificador del proceso (la persona X no puede usar la fotocopiadora hasta 
que no haya terminado de usarla la persona X-1). 

e) Modifique la solución de (b) para el caso en que además haya un Empleado que le indica 
a cada persona cuándo debe usar la fotocopiadora. 

f) Modificar la solución (e) para el caso en que sean 10 fotocopiadoras. El empleado le indica 
a la persona qué fotocopiadora usar y cuándo hacerlo.  


### A)

    Process Persona [id:0..N-1]{
        Fotocopiadora.pasarAImprimir();
    }

    Monitor Fotocopiadora(){

        Procedure pasarAImprimir(){
            fotocopiar();
        }
    }

### B)

    Process Persona [id:0..N-1]{
        Fotocopiadora.entrar();
        Fotocopiar();
        Fotocopiadora.salir();
    }

    Monitor Fotocopiadora(){
        boolean libre = true;
        cond cola;
        int esperando;

        Procedure entrar(){
            if(not libre){
                esperando++;
                wait(cola);
            }else{
                libre = false;
            }
        }

        Procedure salir(){
            if(esperando > 0){
                esperando--;
                signal(cola);
            }else{
                libre = true;
            }
        }

    }

### C)

    Process Persona [id:0..N-1]{
        Fotocopiadora.entrar(id,edad);
        Fotocopiar();
        Fotocopiadora.salir();
    }

    Monitor Fotocopiadora(){
        boolean libre = true;
        cond espera[N];          //ESPERA
        Cola colaOrdenada;
        int esperando;

        Procedure entrar(idP, edad: in int){
            if(not libre){
                agregar(colaOrdenada,idP,edad);
                esperando++;
                wait(espera[idP]);
            }else{
                libre = false;
            }
        }

        Procedure salir(){
            int idAux;
            if(esperando > 0){
                cantidad--;
                sacar(colaOrdenada,idAux);  //Saco el id de la persona de mi colaOrdenada
                signal(espera[idAux]);      // Vas a despertar a esa persona específicamente
            }else{
                libre = true;
            }
        }
    }


### D)

    Process Persona [id:0..N-1]{
        Fotocopiadora.entrar();
        Fotocopiar();
        Fotocopiadora.salir();
    }

    Monitor Fotocopiadora(){
        int proximo = 0;
        cond cola[N];           //Esta solución solo admite el orden de 0 a N? O funciona igual si primero llega el id 20? 

        Process entrar(id: in int){
            if(id <> proximo){
                wait(cola[id]);
            }
        }


        Procedure salir(){
            proximo++;
            signal(cola[proximo]);
        }
    }


### E)

    Process Persona [id:0..N-1]{
        Fotocopiadora.llegue(id);
        Fotocopiar();
        Fotocopiadora.finalizar();
    }

    Process Empleado {
        while(true){
            Fotocopiadora.siguiente();
        }
    }

    Monitor Fotocopiadora(){
        Cola cola;
        cond espera[N];
        cond esperaEmpleado; 
        cond imprimiendo;

        Procedure llegue(id : in int){
            push(cola,id);
            signal(personaEnEspera);
            wait(espera);
        }

        Procedure siguiente(){
            if(empty(cola)){
                wait(esperaEmpleado);
            }
            pop(cola,id);
            signal(espera);
            wait(imprimiendo);
        }

        Procedure finalizar(){
            signal(imprimiendo);
        }


### F)

    Process Persona [id:0..N-1]{
            Escritorio.llegue(id,idI);
            Escritorio[idI].fotocopiar();
            Escritorio.finalizar();
        }

        Process Empleado {
            while(true){
                Fotocopiadora.siguiente();
            }
        }

        Monitor Escritorio(){
            Cola cola;
            Cola impresoras[10];
            cond espera[N];
            cond esperaEmpleado; 
            cond imprimiendo;
            cond esperaAsignacion[N];
            cond esperaImpresoras;
            vector asignacion[N];

            Procedure llegue(id: in int; idI: out int){
                push(cola,id);
                signal(esperaEmpleado);
                wait(esperaAsignacion);
            }

            Procedure siguiente(){
                if(empty(cola)){
                    wait(esperaEmpleado);
                }
                pop(cola,id);
                if(impresoras.isEmpty()){
                    wait(esperaImpresoras);
                }
                int imp = esperaImpresoras.pop();
                asignacion[id] = imp;
                signal(esperaAsignacion);
            }

            Procedure finalizar(id: in int){
                impresoras.push(id);
                signal(esperaImpresoras);
            }

        }



# 4)

Existen N vehículos que deben pasar por un puente de acuerdo con el orden de llegada.  
Considere que el puente no soporta más de 50000 kg y que cada vehículo cuenta con su 
propio peso (ningún vehículo supera el peso soportado por el puente).  


    Process Vehiculo [id: 0..N-1]{
        int peso;
        Puente.llegar(id,peso);
        //cruzando
        Puente.salir(peso);
    }

    Monitor Puente(){
        Cond cola;
        int maximo = 50000;
        boolean libre = true;
        int esperando = 0;
        int pesoActual = 0;

        Procedure llegar(id,peso: in int){
            if(not libre){  //CONTROLAR MI PESO Y SI NO HAY NADIE ESPERANDO
                esperando++;
                wait(cola);
            }else{
                int nuevoPeso = pesoActual + peso;
                if(nuevoPeso <= maximo){
                    pesoActual += peso;
                    libre = false;
                }
            }
        }

        Procedure salir(peso: in int){      //MAL, CORREGIR
            pesoActual -= peso;
            if(esperando > 0){
                esperando--
                signal(cola);
            }else{
                libre = true;
            }
        }


# 5)

### En un corralón de materiales se debe atender a N clientes de acuerdo con el orden de llegada. 
Cuando un cliente es llamado para ser atendido, entrega una lista con los productos que 
comprará, y espera a que alguno de los empleados le entregue el comprobante de la compra 
realizada.

### a) Resuelva considerando que el corralón tiene un único empleado.

### b) Resuelva considerando que el corralón tiene E empleados (E > 1). Los empleados no 
deben terminar su ejecución.

### c) Modifique la solución (b) considerando que los empleados deben terminar su ejecución 
cuando se hayan atendido todos los clientes. 


    Process Cliente [id: 0..N-1] {
        text lista,comprobante;
        Corralon.llegue(id,lista);
        Corralon.atencion(id,comprobante);
    }


    Process Empleado {
        while(true){
            Corralon.siguiente(lista);
            lista = generarComprobante(lista); //Resolver compra
            Corralon.entregar(comprobante);
        }
    }

    Monitor Corralon {
        Cola cola[N];
        Cola esperaComprobante;
        Cond espera;
        cond empleadoEsperando;
        cond colaComprobante;
        text resultados[N];

        Procedure llegue(id: in int; lista: in text){
            push(cola,lista);
            signal(personaEsperando);
        }

        Procedure siguiente(lista: out text){
            if(cola.isEmpty()){
                wait(empleadoEsperando);
            }
            cola.pop(lista);
        }

        Procedure atencion(id: in int; comprobante: out text){
            esperaComprobante.push(id);
            wait(colaComprobante);
            comprobante = resultados[id];
        }


        Procedure entregar(comprobante: in text){
            int idAux;
            if(esperaComprobante.isEmpty()){
                wait()
            }

        }
        
    }
    }


### 6)

### Existe una comisión de 50 alumnos que deben realizar tareas de a pares, las cuales son 
corregidas por un JTP. Cuando los alumnos llegan, forman una fila. Una vez que están todos 
en fila, el JTP les asigna un número de grupo a cada uno. Para ello, suponga que existe una 
función AsignarNroGrupo() que retorna un número “aleatorio” del 1 al 25. Cuando un alumno ha recibido su número de grupo, comienza a realizar su tarea. Al terminarla, el alumno le avisa 
al JTP y espera por su nota. Cuando los dos alumnos del grupo completaron la tarea, el JTP 
les asigna un puntaje (el primer grupo en terminar tendrá como nota 25, el segundo 24, y así 
sucesivamente hasta el último que tendrá nota 1). Nota: el JTP no guarda el número de grupo 
que le asigna a cada alumno.


    Process Alumno [id: 1..50]{
        int numero;
        Escuela.llegada(id,numero);
        Escuela.terminar(id,numero);
    }

    Process JTP{
        Escuela.esperar();
        for i= 1..50{
            Escuela.asignar(i, AsignarGrupo());
        }
        for i= 1..50{
            Escuela.recibir();    
        }
    }

    Monitor Escuela {
        Cola C;
        int cantidad, esperando = 0;
        int puntaje = 25;
        cond espera, inicio, hayAlumno;
        cond asignado_a[50];
        cond fin[25];
        grupo[50];
        nota[25];
        cont[25, 0];
        bool llegaron = true;

        Procedure llegada(id: in int; numero: out int){  //Alumno
            push(C,id);
            cantidad++;
            if(cant <> 50){     // Espera que se forme la fila
                wait(espera);
            }else{
                signal(inicio);     //El ultimo, le avisa al JTP que ya se formó la fila
    }        }
            numero = grupo[id];         // Ya me asignaron numero de grupo
        }


        Process Esperar(){  //JTP espera que lleguen todos
            if(cantidad < 50){  //Que pasa si el coordinador llega despues del signal?
                wait(inicio);
            }
            //ASIGNAR A CADA UNO EL GRUPO
            signal_all(espera); // JTP despierta a todos
        }

        Procedure asignar(idAlu, numero: in int){   //JTP
            grupo[idAlu] = numero;  //Asigna grupo al alumno
            signal(asignado_a[idAlu]);  //Le avisa a ESE alumno que ya le asignó grupo
        }

        Procedure terminar(id, numero: in int){     // Alumno
            esperando++;
            signal(HayAlumno);
            push(C,id,numero);
            wait(fin[numero]);      // Espero que mi par haya terminado????
            P = nota[nro];
        }

        Procedure recibir() {
            if(esperando > 0){
                esperando--;
                pop(C,idAux,nroG);
                cont[nroG]++;       //Cantidad de alumnos que terminaron segun el grupo
                if(cont[nroG] == 2){
                    nota[nro] = puntaje;
                    puntaje--;
                    signal_all(fin[nro]);
                }
            }else{
                wait(hayAlumno);
            }
        }
        }



# 7)

### Se debe simular una maratón con C corredores donde en la llegada hay UNA máquina 
expendedora de agua con capacidad para 20 botellas. Además, existe un repositor encargado 
de reponer las botellas de la máquina. Cuando los C corredores han llegado al inicio, comienza 
la carrera. Cuando un corredor termina la carrera, se dirige a la máquina expendedora, espera 
su turno (respetando el orden de llegada), saca una botella y se retira. Si encuentra la máquina 
sin botellas, le avisa al repositor para que cargue nuevamente la máquina con 20 botellas; 
espera a que se haga la recarga; saca una botella y se retira. Nota: mientras se reponen las 
botellas, se debe permitir que otros corredores se encolen.


    Process Corredor [0..C-1]{
        Admin.llegue(id);
        // Correr
        Admin.pedirAcceso();
        Maquina.sacarBotella();
        Admin.terminar();
    }

    Process Repositor {
        while(true){
            Maquina.reponer();
        }
    }

    Monitor Admin {
        int contador = 0;
        cond inicio;
        boolean libre = true;
        cond espera;
        int esperando = 0;

        Procedure llegue(id: in int){
            contador++;
            if(contador < C){
                wait(inicio);
            }else{
                signal_all(inicio);
            }
        }

        Procedure pedirAcceso(){
            if(not libre){
                esperando++;
                wait(espera);
            }else{
                libre = false;
            }
        }

        Procedure terminar(){
            if(esperando > 0){
                esperando--;        
                signal(espera);
            }else{
                libre = true;
            }
        }

    }


    Monitor Maquina {
        int cantidadBotellas = 20;
        cond esperaRepositor;
        cond esperaBotella;


        Procedure sacarBotella(){
            if(cantidadBotellas == 0){
                signal(esperaRepositor);
                wait(esperaBotella);
            }
            cantidadBotellas--;
        }

        Procedure reponer(){
            if(cantidadBotellas > 0){   
                wait(esperaRepositor);  
            }
            cantidadBotellas = 20;
            signal(esperaBotella);
        }
    }



# 9)

### En un examen de la secundaria hay un preceptor y una profesora que deben tomar un examen 
escrito a 45 alumnos. El preceptor se encarga de darles el enunciado del examen a los alumnos 
cuando los 45 han llegado (es el mismo enunciado para todos). La profesora se encarga de ir 
corrigiendo los exámenes de acuerdo con el orden en que los alumnos van entregando. Cada 
alumno, al llegar, espera a que le den el enunciado, resuelve el examen y, al terminar, lo deja 
para que la profesora lo corrija y le envíe la nota. Nota: maximizar la concurrencia; todos los 
procesos deben terminar su ejecución; suponga que la profesora tiene una función 
corregirExamen que recibe un examen y devuelve un entero con la nota.    



    Process Alumno [id: 1..45]{
        int nota;
        Inicial.llegue();
        // Hace el examen
        Final.terminar(id,nota);
    }

    Process Preceptor(){
        Inicial.darExamenes();
    }


    Process Profesora(){
        text examen; int idAlumno, notaFinal;

        for i = 1..45 {
            Final.tomarExamen(idAlumno,examen);
            int notaFinal = corregirExamen();
            Final.darNota(idAlumno,notaFinal);
        }
    }

    Monitor Inicial(){
        Cond inicio;
        int contador = 0;
        int maximo = 45;
        cond esperaPreceptor;

        Procedure darExamenes(){
            if(contador <> maximo){
                wait(esperaPreceptor);
            }else{
                //Dar enunciado
                signal_all(inicio);
            }
        }

        Procedure llegue(){
            contador++;
            if(contador == maximo){
                signal(esperaPreceptor);
                wait(inicio);
            }else{
                wait(inicio);
            }
            }
        }


    Monitor Final {
        cond esperaNota[id];
        Cola c;
        cond esperaProfesora
        resultados[N];
        int contador = 0;


        Procedure terminar(id: in int; nota out int){
            contador++;
            c.push(id);
            signal(esperaProfesora);
            wait(esperaNota[id]);
            nota = resultados[id];
        }

        Procedure tomarExamen(nota: in int){
            if(contador == 0){
                wait(esperaProfesora);
            
            contador--;
            int ide = c.pop();
            
        }

        Procedure darNota(nota: in int){
            resultados[ide] = nota;
            signal(esperaNota[ide]);
        }
    }
    }



# 10

### En un parque hay un juego para ser usado por N personas de a una a la vez y de acuerdo al 
orden en que llegan para solicitar su uso. Además, hay un empleado encargado de desinfectar el 
juego durante 10 minutos antes de que una persona lo use. Cada persona, al llegar, espera 
hasta que el empleado le avisa que puede usar el juego, lo usa por un tiempo y luego lo 
devuelve. Nota: suponga que la persona tiene una función Usar_juego que simula el uso del 
juego; y el empleado tiene una función Desinfectar_Juego que simula su trabajo. Todos los 
procesos deben terminar su ejecución.  



    Process Persona [id: 0..N]{
        Juego.llegue();
        //jugar
        Juego.liberar();
    }


    Process Empleado {
        for i = 1..N {
            Juego.desinfectar();
        }
    }


    Monitor Juego {
        boolean libre = true;
        cond esperaEmpleado, esperaPersona;
        int esperando = 0;      //Siempre que tengo un passing the condition, cuento?


    Procedure llegue(){
        if(not libre){
            esperando++;
            wait(esperaPersona);
        }else{
            libre = false;
        }
    }

    Procedure liberar(){
        signal(esperaEmpleado);
    }

    Procedure desinfectar(){
        if(libre){
            libre = false;
            delay(10 min);
        }
        libre = true;
        if (esperando > 0) {
            esperando--
            signal(esperaPersona)
        }
    }

    }



# Parcial 1ra Fecha 2025

    Process Participante [id: 0..49]{
        int edad = obtenerEdad();
        Cabina.solicitarAcceso(id,edad);
        //Tomar foto
        Cabina.retirarse(id);
    } 

    Monitor Cabina {
        cond esperaParticipante[N];
        boolean libre = true;
        cola c;
        int contador = 0; 

        Procedure solicitarAcceso(id,edad: in int){
            if(not libre){
                contador++;
                c.agregar(id,edad);
                wait(esperaParticipante[id]);
            }else{
                libre = false;
            }
        }

        Procedure retirarse(id: in int){
            if(esperando > 0){
                esperando--;
                id,edad=c.sacar(); //COMO SACA EL ID???
                signal(espera[id]);
                }

            }
    }
















### Implemente una solución para el siguiente problema. Un sistema debe validar un conjunto de 10000 
transacciones que se encuentran disponibles en una estructura de datos. Para ello, el sistema dispone 
de 7 workers, los cuales trabajan colaborativamente validando de a 1 transacción por vez cada uno. 
Cada validación puede tomar un tiempo diferente y para realizarla los workers disponen de la 
función Validar(t), la cual retorna como resultado un número entero entre 0 al 9. Al finalizar el 
procesamiento, el último worker en terminar debe informar la cantidad de transacciones por cada 
resultado de la función de validación. Nota: maximizar la concurrencia. 

    queue transacciones; //ya esta llena
    int resultados[9] = 0
    sem mutex=1, mutex_v[9] = ([9]1)

    process W 1 to 7
        P(mutex)
        if (not empty transacciones)
            t = transacciones.pop()
            V(mutex)
            res = validar(t)
            V(mutex_v[res])
            resultados[res]++
            P(mutex_v[res])
        
        termino++
        if (termino == 7){
            for i=1 to 9
                print(resultados[i])
        }
