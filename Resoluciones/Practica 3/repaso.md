# Ejercicio 1       //Bien, corregido

Resolver el siguiente problema. En una elección estudiantil, se utiliza una máquina para voto 
electrónico. Existen N Personas que votan y una Autoridad de Mesa que les da acceso a la máquina 
de acuerdo con el orden de llegada, aunque ancianos y embarazadas tienen prioridad sobre el resto. 
La máquina de voto sólo puede ser usada por una persona a la vez. Nota: la función Votar() permite 
usar la máquina.



    Process Persona [id: 0..N-1]{
        text miCondicion;
        Admin.llegue(id,miCondicion);
        //Votar();
        Admin.termine();
    }

    Process Autoridad{
        for i = 0..N-1 {
            Admin.darAcceso();
        }
    }

    Monitor Admin {
        cond esperaAcceso[N];
        cond esperaUso;
        cond hayPedido;
        Cola colaOrdenada;

        Procedure llegue(id: in int; condicion: in text){
            colaOrdenada.push(id,miCondicion);
            signal(hayPedido);   
            wait(esperaAcceso[id]);
        }

        Procedure darAcceso(){
            if(empty(colaOrdenada)){
                wait(hayPedido);
            }
            int id = colaOrdenada.pop();
            signal(esperaAcceso[id]);
            wait(esperaUso);
        }
        
        Procedure termine(){
            signal(esperaUso);
        }
    }



# Ejercicio 2       // Bien, corregido.

Resolver el siguiente problema.  En una empresa trabajan 20 vendedores ambulantes que forman 5 
equipos de 4 personas cada uno (cada vendedor conoce previamente a qué equipo pertenece). Cada 
equipo se encarga de vender un producto diferente. Las personas de un equipo se deben juntar antes de comenzar a trabajar. Luego cada integrante del equipo trabaja independientemente del resto 
vendiendo ejemplares del producto correspondiente. Al terminar cada integrante del grupo debe 
conocer la cantidad de ejemplares vendidos por el grupo. Nota: maximizar la concurrencia. 


        Process Vendedor[id:0..19]{
            int grupo;
            int cantGrupo = 0;
            Admin[grupo].llegue();
            int cant = vender();
            Admin[grupo].terminar(cant);
        }


        Monitor Admin [id: 0..4] {
            int cantidadInicio = 0;
            int maximo = 4;
            Cond inicio;
            Cond fin;
            int cantidadFin = 0;
            int totalVentas = 0;

            Procedure llegue(){
                cantidadInicio ++;
                if(cantidadInicio < maximo){
                    wait(inicio);
                } else { 
                    signal_all(inicio);
                }
            }



            Procedure terminar(cantidad: in int; cantidadGrupo: out int){
                totalVentas += cantidad;
                cantidadFin ++;
                if(cantidadFin < maximo){
                    wait(fin);
                } else {
                    signal_all(fin);
                }
                cantidadGrupo = totalVentas;
            }

    }


# Ejercicio 3       

Resolver el siguiente problema. En una montaña hay 30 escaladores que en una parte de la subida 
deben utilizar un único paso de a uno a la vez y de acuerdo con el orden de llegada al mismo. Nota: 
sólo se pueden utilizar procesos que representen a los escaladores; cada escalador usa sólo una vez 
el paso.

    Process Escalador [id: 0..29]{
        Admin.pasar();
        //Cruza el paso
        Admin.salir(id);
    }


    Monitor Admin {
        Cond espera;
        int esperando = 0;
        bool libre = true;


        Procedure pasar(){
            if(not libre){
                esperando ++;
                wait(espera);
            }else{
                libre = false;
            }
        }

        Procedure salir(){
            if(esperando > 0){
                esperando--;
                signal(espera);
            }else{
                libre = true;
            }
        }
    }

# Parcial 1ra Fecha 2025

# Ejercicio 3

    Process Participante[id: 0..49] {
        int edad;
        Admin.llegue(id,edad);
        //TomarFoto();
        Admin.termine();
    }

    Monitor Admin {
    Cola colaOrdenada;
    int esperando = 0;
    boolean libre = true;
    cond espera[N];


    Procedure llegue(int id,edad: in int){
        if(libre){
            libre = false;
        }else{
            esperando++;
            colaOrdenada.agregar(id,edad);
            wait(espera[id]);
        }

    Procedure termine(){
        if(esperando > 0) {
            esperando--;
            int ide = colaOrdenada.sacar();
            signal(espera[ide]);
        }else{
            libre = true;
        }
    }
    }
    }



- Ejercicio Parcial 1ra Fecha 2026:

##

    Process Pasajero[id: 1..P] {
        int grupo;

        Armado.inscribirse(grupo);
        //Sube al auto
        Viaje[grupo].viajar();
        //Baja
    }

    Monitor Armado {
        int cantidad = 0;
        int grupoActual = 0;
        cond esperaPasajeros[P/4];


        Procedure inscribirse(grupo: out int){

            grupo = grupoActual;
            cantidad++;

            if(cantidad < 4){
                wait(esperaPasajeros[grupo]);
            }else{
                cantidad = 0;
                grupoActual++;
                signal_all(esperaPasajeros[grupo]);
            }
        }
    }

    Monitor Viaje [id: 1..P/4] {
        cond pasajeros;
        int cantidad = 0;

        Procedure viajar() {
            cantidad++;
            if(cantidad < 4){                   // Si todavia no se subieron todos?????
                wait(pasajeros);
            }else{
                delay(1800);                //Viajan
                signal_all(pasajeros);      //Despierto a todos para que se bajen
            }
        }
    }





# Práctica 3 - Ejercicios

### 1) A) El código si funciona pero no respeta el orden de llegada.

### 1) B) Si se podría simplificar, si no se requiere orden de llegada:



    Monitor Puente {

        Procedure cruzar() {
            //CruzarPuente();
        }
    }

    Process Auto [id: 1..M] {
        Puente.cruzar();
    }

1)C) No se respeta el orden de llegada ni en la solución propuesta por la cátedra, ni en la que desarrollé en el punto anterior.


### 2) A)



    Process Worker[id: 1..N] {
        BD.llegada();
        //Lee
        BD.salida();
    }

    Monitor BD {
        int cantidadActual = 0;
        int esperando = 0;
        Cond espera;

        Procedure llegada() {

            if(cantidadActual < 5) {
                cantidadActual ++;
            }else{
                esperando ++;
                wait(espera);
            }
        }

        Procedure salida() {

            if(esperando > 0){
                esperando --;
                signal(espera)
            }else{
                cantidad --;    
        }  
    }
    }



### 3)A)

    Process Persona [id: 1..N] {
        Impresora.Fotocopiar();
    }

    Monitor Impresora {

        Procedure fotocopiar(){
            //Imprimir();
        }
    }


### 3)B)

     Process Persona [id: 1..N] {
        Impresora.llegada();
        //Usar();
        Impresora.salir();
    }

    Monitor Impresora {
        Cond cola;
        boolean libre = true;
        int esperando = 0;

        Procedure llegada() {
            if(libre){
                libre = false;
            }else{
                esperando++;
                wait(cola);
            }
        }

        Procedure salir() {
            if(esperando > 0) {
                esperando--;
                signal(cola);
            }else{
                libre = true;
            }
        }
    }


### 3)C)

     Process Persona [id: 1..N] {
        int edad;

        Impresora.llegada(id,edad);
        //Usar();
        Impresora.salir();
    }

    Monitor Impresora {
        Cond espera[N];
        cola colaOrdenada;
        boolean libre = true;
        int esperando = 0;
        int idAux;

        Procedure llegada(id: in int) {
            if(libre){
                libre = false;
            }else{
                insertarOrdenado(id,edad);
                esperando++;
                wait(espera[id]);
            }
        }

        Procedure salir() {

            if(esperando > 0) {
                esperando--;
                ide = colaOrdenada.sacar();
                signal(espera[ide]);
            }else{
                libre = true;
            }
        }
    }


### 3)D)

    Process Persona [id: 1..N] {
        Impresora.llegada(id);
        //Usar();
        Impresora.salir();
    }

    Monitor Impresora {
        Cond espera[N];
        int proximo = 0;
        int esperando = 0;

        Procedure llegada(id: in int) {
            if(id <> proximo) {
                wait(espera[id]);
            }
        }

        Procedure salir() {
            proximo++;
            if(proximo < N){
                signal(espera[proximo]);
            }
        }
    }



### 3)E)

    Process Persona [id: 1..N] {
        Impresora.llegada();
        //UsarImpresora();
        Impresora.salida();
    }

    Process Empleado {
        while(true){
            Impresora.sig();
        }
    }


    Monitor Impresora {
        Cond esperaEmpleado;
        Cola c;
        cond esperaPersona;
        cond imprimiendo;

        Procedure sig(){
            if(c.isEmpty()){                //Si NO hay ninguna persona esperando para usar la impresora
                wait(esperaEmpleado);       //Espero que llegue una persona
            }
            c.pop();                        //Saco una persona
            signal(esperaPersona);          //La despierto
            wait(imprimiendo);              //Espero que termine de imprimir
        }

        Procedure llegada() {
            c.push();
            signal(esperaEmpleado);     //Avisa al empleado que llegó
            wait(esperaPersona);         //Espera su turno
        }

        Procedure salida() {
            signal(imprimiendo);        
        }
    }




### 3)E)

    
    Process Persona [id: 1..N] {
        Impresora.llegada();
        //UsarImpresora();
        Impresora.salida();
    }

    Process Empleado {
        while(true){
            Impresora.sig();
        }
    }


    Monitor Impresora[id: 1..10] {
        Cond esperaEmpleado;
        Cola c;
        cond esperaPersona;
        cond imprimiendo;

        Procedure sig(){
            if(c.isEmpty()){                //Si NO hay ninguna persona esperando para usar la impresora
                wait(esperaEmpleado);       //Espero que llegue una persona
            }
            c.pop();                        //Saco una persona
            signal(esperaPersona);          //La despierto
            wait(imprimiendo);              //Espero que termine de imprimir
        }

        Procedure llegada() {
            c.push();
            signal(esperaEmpleado);     //Avisa al empleado que llegó
            wait(esperaPersona);         //Espera su turno
        }

        Procedure salida() {
            signal(imprimiendo);        
        }
    }



### 3)F)

      Process Persona [id: 1..N] {
        int idImp;

        Impresora.llegada(id,idImp);
        //UsarImpresora(idImp);
        Impresora.salida(idImp);
    }

    Process Empleado {
        while(true){
            Impresora.sig();
        }
    }

    Monitor Impresora {
        cond esperaEmpleado;
        cond esperaAsignacion[N];
        Cola c;
        Cola libres;            //Ya cargada con las 10 impresoras
        int asignada[N];

        Procedure sig() {
            int idP, f;

            if(c.isEmpty()){                //Si NO hay ninguna persona esperando para usar la impresora
                wait(esperaEmpleado);       //Espero que llegue una persona
            }

            idP = c.pop(); //Saco una persona
                                    
            if(libres.isEmpty()){       //Si NO hay impresora libre
                wait(esperaEmpleado2);// POR QUÉ NO PUEDO USAR LA UNICA esperaEmpleado? Porque espero por 2 condiciones distintas
            }

            f = libres.pop();
            asignada[idP] = f;
            signal(esperaAsignacion[idP]);        
        }

        Procedure llegada(id: in int; idImp: out int) {
            c.push(id);
            signal(esperaEmpleado);     //Avisa al empleado que llegó
            wait(esperaAsignacion[id]);         //Espera su turno
            idImp = asignada[id];
        }

        Procedure salida(idImp: in int) {
            libres.push(idImp);
            signal(esperaEmpleado2);        
        }
    }



### 4)   


        //Estaría bien igual sin N variables conditions

    Process Vehiculo [id: 1..N] {
        int peso;

        Puente.llegada(id,peso);
        //CruzarPuente();
        Puente.salida(id,peso);
    }

    Monitor Puente {
        Cola c;
        Cond espera[N];
        int pesoActual = 0;

        Procedure llegada(id: in int, peso: in int) {
            if(!c.isEmpty()) OR (pesoActual + peso > 50000) {
                c.push(id,peso);
                wait(espera[id]);
            }else{
                pesoActual += peso;
            }
        }

        Procedure salida(peso: in int) {
            int ide, pesoNuevo;
            pesoActual -= peso;

            if(!c.isEmpty()) {
                ide,pesoNuevo = c.top();               //OBTIENE EL ELEMENTO SIN POPEARLO!!!!
                while(!c.isEmpty() && (pesoActual + pesoNuevo <= 50000)) {
                    c.pop();
                    pesoActual += pesoNuevo;
                    signal(espera[ide]);
                    if(!c.isEmpty())
                        ide,pesoNuevo = c.top();                
                }
            }
        }
    }

### 5)A)            //Cliente servidor ejercicio 6 explicación

    Process Cliente [id: 1..N] {
        text productos, comprobante;

        Admin.pedido(id,productos,comprobante);
    }

    Process Empleado {
        text result,prod;
        int idAux;

        while(true){
            Admin.sig(idAux,prod);
            result = resolver(prod);
            Admin.resultado(idAux,result);
        }
    }

    Monitor Admin {
        Cola c;
        Cond espera;
        Cond hayPedido;
        resultados[N];


        Procedure pedido(id: in int, productos: in text, comprobante: out text) {

            c.push(id,productos);
            signal(hayPedido);
            wait(espera);
            comprobante = resultados[id];
        }

        Procedure sig(idAux: out int, prod: out text) {
            if(c.isEmpty) {
                wait(hayPedido);
            }
            idAux,prod = c.pop();
        }

        Procedure resultado(idAux: in int, result: in text) {

            resultados[idAux] = result;
            signal(espera);
        }
    }

### 5)B)

     Process Cliente [id: 1..N] {
        text productos, comprobante;

        Admin.pedido(id,productos,comprobante);
    }

    Process Empleado [id: 1..E] {
        text result,prod;
        int idAux;

        while(true){
            Admin.sig(idAux,prod);
            result = resolver(prod);
            Admin.resultado(idAux,result);
        }
    }

    Monitor Admin {
        Cola c;
        Cond espera[N];
        Cond hayPedido;
        resultados[N];


        Procedure pedido(id: in int, productos: in text, comprobante: out text) {

            c.push(id,productos);
            signal(hayPedido);
            wait(espera[id]);
            comprobante = resultados[id];
        }

        Procedure sig(idAux: out int, prod: out text) {
            while(c.isEmpty) {          //WHILE PORQUE OTRO SERVIDOR LE PUEDE GANAR EL ACCESO AL MONITOR Y SACAR SU ELEMENTO, 
                wait(hayPedido);        // POR ESO DEBE VOLVER A CHEQUEAR LA CONDICIÓN
            }
            idAux,prod = c.pop();
        }

        Procedure resultado(idAux: in int, result: in text) {

            resultados[idAux] = result;
            signal(espera[idAux]);
        }
    }



### 5)C)

    Process Cliente [id: 1..N] {
        text productos, comprobante;

        Admin.pedido(id,productos,comprobante);
    }

    Process Empleado [id: 1..E] {
        text result,prod;
        int idAux;
        boolean hayQueParar = false;

        Admin.sig(idAux,prod,hayQueParar);
        while(! hayQueParar){
            result = resolver(prod);
            Admin.resultado(idAux,result);
            Admin.sig(idAux,prod,hayQueParar);
        }
    }

    Monitor Admin {
        Cola c;
        Cond espera[N];
        Cond hayPedido;
        resultados[N];
        int cantRestante = N;      //Pedidos que faltan todavía 


        Procedure pedido(id: in int, productos: in text, comprobante: out text) {

            c.push(id,productos);
            signal(hayPedido);
            wait(espera[id]);
            comprobante = resultados[id];
        }

        Procedure sig(idAux: out int, prod: out text, hayQueParar: out boolean) {
            while(c.isEmpty) && (cantRestante > 0) {          //WHILE PORQUE OTRO SERVIDOR LE PUEDE GANAR EL ACCESO AL MONITOR Y 
                wait(hayPedido);                            // SACAR SU ELEMENTO.
            }                                               // POR ESO DEBE VOLVER A CHEQUEAR LA CONDICIÓN

            if(cantRestante == 0) {
                hayQueParar = true;
            }else{
                idAux,prod = c.pop();
                restantes--;
                hayQueParar = false;
                if(cantRestante == 0) {
                    signal_all(hayPedido);      //Es la espera del empleado, despierto a todos los empleados  
                }                               //para que vean que hay que parar
            }
        }

        Procedure resultado(idAux: in int, result: in text) {

            resultados[idAux] = result;
            signal(espera[idAux]);
        }
    }


# Práctica Repaso MC - Monitores

### 1)    // 2 ESPERAS HACE LA AUTORIDAD. QUE LLEGUE ALGUIEN Y QUE TERMINEN DE USAR LA MAQUINA/VOTAR  



    Process Persona [id: 1..N] {
        text condicion;

        Sala.llegada(id,condicion);
        //Votar();
        Sala.salida();
    }

    Process Autoridad {
        int i;

        for i = 1..N {
            Sala.sig();
        }
    }
    
    Monitor Sala {
        Cola c;
        Cond espera[N];
        Cond esperaAutoridad;
        Cond esperaFin;

        Procedure llegada(id: in int, condicion: in text) {

            c.insertar(id,condicion);
            signal(esperaAutoridad);
            wait(espera[id]);
        }

        Procedure sig() {
            int idAux;

            if(c.isEmpty()){
                wait(esperaAutoridad);      //Espero que haya alguien en la cola
            }
            idAux = c.sacar();
            signal(espera[idAux]);
            wait(esperaFin);                //Espero que termine
        }

        Procedure salida() {
            signal(esperaFin);
        }
    }


    



### 2)

    Process Vendedor [id: 1..20] {
        int grupo;
        int cant,res = 0;

        Equipo[grupo].llegada();
        //Vender(cant);
        Equipo[grupo].termine(cant,res);
    }

    Monitor Equipo[id: 1..5] {
        Cond esperaInicio;
        int llegaron = 0;
        int terminaron = 0;
        int total = 0;
        Cond esperaFin;

        Procedure llegada() {
            llegaron ++;
            if(llegaron < 4){
                wait(esperaInicio);
            }else{
                signal_all(esperaInicio);
            }
        }

        Procedure termine(cant: in int, res: out int){

            total += cant;
            terminaron ++;
            if(terminaron < 4){
                wait(esperaFin);
            }else{
                signal_all(esperaFin);
            }
            res = total;
        }
    }


### 3)

    Process Escalador [id: 1..30] {
        Admin.pasar();
        //Cruza el paso
        Admin.salir();
    }

    Monitor Admin {
        boolean libre = true;
        Cond espera;
        int esperando = 0;

        Procedure pasar() {
            if(not libre){
                esperando ++;
                wait(espera);
            }else{
                libre = false;
            }
        }

        Procedure salir() {
            if(esperando > 0) {
                esperando --;
                signal(espera);
            }else{
                libre = true;
            }
        }
    }


# Parcial 1ra Fecha 2026 Tema 1

### 2)

    Process Banda [id: 1..N] {
        int antiguedad = obtenerAntiguedad();

        Sala.llegada(id,antiguedad);
        //UsarSala();
        Sala.salida();
    }

    Monitor Sala {
        Cola c;
        Cond espera[N];
        boolean libre = true;

        Process llegada(id: in int, antiguedad: in int) {
            if(not libre) {
                c.agregar(id,antiguedad);
                wait(espera[id]);
            }else {
                libre = false;
            }
        }

        Procedure salida() {
            int idAux;

            if(c.isEmpty) {
                libre = true;
            }else {
                idAux = c.sacar();
                signal(espera[idAux]);
            }
        }
    }



# Parcial 1ra Fecha 2026 Tema 2

### 2)

    Process Pasajero [id: 1..P] {
        int miGrupo;

        Agencia.inscribirse(miGrupo);
        Auto[miGrupo].Viajar();
    }

    Monitor Agencia {
        int cantidad = 0;
        int grupoActual = 1;
        Cond espera[P/4];       //1 VC PARA CADA GRUPO, A LO SUMO CADA VC VA A TENER 3 INTEGRANTES



        Procedure inscribirse(gr: out int) {
            cantidad++;
            gr = grupoActual;
            if(cantidad < 4){
                wait(espera[gr]);
            }else{
                cantidad = 0;
                grupoActual++;
                signal_all(espera[gr]);
            }
        }
    }

    Monitor Auto [id: 1..P/4] {
        Cond espera;
        int cantidad = 0;


        Procedure viajar() {
            cantidad++;
            if(cantidad < 4) {
                wait(espera);
            }else{
                delay(1800);        //30 minutos
                signal_all(espera);
            }
        }
    }


# Parcial 2024 1ra Fecha - Monitores

### 2)A)

    Process Persona [id: 1..N] {
        Mirador.llegada();
        //Usa el mirador
        Mirador.salida();
    }

    Monitor Mirador {
        Cond espera;
        int esperando = 0;
        boolean libre = true;


        Procedure llegada() {
            if(not libre) {
                esperando++;
                wait(espera);
            }else{
                libre = false;
            }
        }


        Procedure salida() {
            if(esperando > 0) {
                esperando--;
                signal(espera);
            }else{
                libre = true;
            }
        }
    }