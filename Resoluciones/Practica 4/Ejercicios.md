
# PMA

### 1)A)


    chan llegaCliente(int); 
    chan Aviso[N](int);

    Process Cliente [id: 0..N-1]{
        int aviso;
        send llegaCliente(id);
        receive Aviso[id](aviso);
    }

    Process Empleado {
        int ide;
        for int i = 0..N -1 {
            receive llegaCliente(ide);
            //Atiende al cliente
        send Aviso[ide](1);
        }
    }



### 1)B)

    chan llegaCliente(int); 
    chan Aviso[N](int);

    Process Cliente [id: 0..N-1]{
        int aviso;
        send llegaCliente(id);
        receive Aviso[N](aviso);
    }

    Process Empleado[id: 0..1]{
        while(true){
            receive llegaCliente(ide);
            //Atiende al cliente
            send Aviso[ide](1);
        }
    }


###  1)C)

Se podría resolver sin un proceso adicional pero generaríamos Busy Waiting y eso estaría mal. Se debe  resolver con un proceso adicional coordinador.


    chan llegaCliente(texto); 
    chan Pedido(int);
    chan Siguiente[2](texto);


    Process Cliente [id: 0..N-1]{
        send llegaCliente(id);
    }


    Process Coordinador {
        int ident;
        texto resp;
        while(true){
            receive Pedido(ident);
            if(empty llegaCliente){
                resp = "vacio";
            }else{
                receive llegaCliente(ident);
                send siguiente[ident](resp);
            }
        }
    }


    Process Empleado [id: 0..1]{
        texto rep;
        while(true){
            send Pedido(id);
            receive Siguiente[id](rep);
            if(rep <> "vacio"){
                resolver(rep);
            }else{
                delay(900);
            }
        }
    } 



###  2)


    chan esperas[1..5](int);
    chan asignarCaja[1..P](int);
    chan avisoCliente[1..P](int);
    chan avisoFin(int);
    chan ColaBanco(int);
    chan ColaPago(int);
    chan avisoMonto[P](int);
    chan Pago[1..5](int);

    Process Persona [id: 1..P]{
        text comprobante;
        int monto;
        int nroCaja;
        send ColaBanco(id);     //Cliente llega al banco
        receive asignarCaja[id](nroCaja);   //Espera que le asignen una caja para pagar
        send ColaPago[nroCaja](id);     //Se coloca en la fila de la caja 
        receive avisoMonto[id](monto);  //Espera que le digan el monto a pagar
        send pago[nroCaja](monto);      //Realiza el pago
        receive comprobante[id](comprobante);   //Espera que le den el comprobante
        send avisoFin(nroCaja);     //Avisa al coordinador que terminó
    }


    Process Coordinador {
        int vectorContador[5] = (vectorContador[5], 0);
        int min, nroCaja;
        while(true){
            //if NO determinístico
            if(notEmpty(colaBanco)) && empty(avisoFin) --> 
                receive colaBanco(idCliente);   // Espero a que llegue un cliente
                min = calcularMinimo(vectorContador);   //Calcula la caja con menos espera
                send asignarCaja[ideCliente](min);  //Le asigno la caja al cliente
                vectorContador[min]++;   //Incrementa la espera de la caja asignada
            [] (notEmpty(avisoFin)) -->
                receive avisoFin(nroCaja);   //Espera que un cliente termine de usar la caja
                esperasCaja[nroCaja]--;  // Decrementa la espera de la caja
            fi
        }
    }


    Process Empleado[id: 1..5]{
        int ideCliente; 
        text comprobante;
        while(true) {
            receive colaPago[id](ideCliente);   //Espera a que llegue un cliente a pagar
            monto = calcularMontoAPagar();  //Calcula el monto a pagar
            send avisoMonto[ideCliente](monto);     //Envía el monto a pagar
            receive pago[ideCliente]();         // Espera que el cliente realice el pago
            comprobante = generarComprobante(monto);  // Genera el comprobante
            send comprobante[ideCliente](monto);       //Le envía el comprobante al cliente
        }
    }



### 3)

    chan ordenes(int,texto);
    chan respuesta[C](texto);
    chan siguiente[2](texto);
    chan avisoVendedor(texto);
    chan asignarCliente[2](int,texto);


    Process Cliente[id:1..C]{
        text orden,plato;
        send ordenes(id,orden);
        receive respuesta[id](plato);
    }

    Process Coordinador{
        int idCliente, idVendedor;
        text orden;
        while(true){
            receive avisoVendedor(idVendedor);  //Espera el aviso de un vendedor listo
            if(empty(ordenes)){ // 1 solo receptor, puedo preguntar
                idCliente = -1;
            }else{
                receive ordenes(idCliente,orden);
            }
            send asignarCliente[idVendedor](idCliente,orden);
        }
    }


    // Si tengo una tarea adicional y multiples instancias de ese proceso, debo tener un coordinador.

    Process Vendedor[id:1..3]{
        int idCliente, idCocinero;
        texto orden;
        while(true){    
            send avisoVendedor(id);     //Avisa al coordinador que está listo.
            receive asignarCliente[id](idCliente,orden);    
            if(idCliente = -1){
                delay(180); //Repone pack de bebidas
            }else{
                send cocina(idCliente,orden);
            }
        }
    }


    // Como el cocinero no tiene multiples tareas, no se requiere un coordinador.

    Process Cocinero[id:1..2]{
        int idCliente
        texto plato;
        while(true){
            receive cocina(idCliente);  // Por qué no hace lo mismo que el vendedor de avisar cuando está listo?????
            plato = Cocinar();
            send respuesta[idCliente](plato);
        }
    }
        // No tengo sincronización entre cocinero y vendedor porque no tengo que aprovechar el tiempo muerto en el cocinero.
        // Voy a tener coordinador cuando tengo que aprovechar el tiempo muerto.
        // Tiene que haber involucradas entre las tareas del empleado un tema con canales.


###  4)A) B)

    chan solicitarCabina(int);
    chan pagar(int,int);
    chan esperarTicket[N](text);
    chan esperarCabina[N](int);


    Process Cliente[id:1..N]{
        int idCabina;
        texto ticket;
        send solicitarCabina(id);
        receive esperarCabina[id](idCabina);
        send pagar(id,idCabina);
        receive esperarTicket[id](ticket);
    }

    Process Empleado{
        boolean cabinasOcupadas[10] = (cabinasOcupadas[10], false);
        boolean ok;
        int idCabina,idCliente;
        while(true){
            if(not empty(pagar)) -> 
                receive pagar(idCliente,idCabina);
                cabinasOcupadas[idCabina] = false;
                texto ticket = //Cobrar();
                send esperarTicket[idCliente] = ticket;
            [] (not empty(solicitarCabina) && empty(pagar) && hayLibre(cabinasOcupadas)) -> 
                receive solicitarCabina(idCliente);
                int cabina = buscarCabinaLibre(cabinasOcupadas);
                cabinasOcupadas[cabina] = true;
                send esperarCabina[idCliente](cabina);
                fi
        }
    }




//solución original correcta.
### 4)B)


    chan solicitarCabina(int);
    chan pagar(int,int);
    chan esperarTicket[N](text);
    chan esperarCabina[N](int);
    chan hayPedido(boolean);

    Process Cliente[id:1..N]{
        int idCabina;
        texto ticket;
        send solicitarCabina(id);
        send hayPedido(True);
        receive esperarCabina[id](idCabina);
        send pagar(id,idCabina);
        send hayPedido(True);
        receive esperarTicket[id](ticket);
    }


    Process Empleado{
        boolean cabinasOcupadas[10] = (cabinasOcupadas[10], false);
        boolean ok;
        int idCabina,idCliente;
        while(true){
            receive hayPedido(ok);      
            if(not empty(pagar)) -> 
            receive pagar(idCliente,idCabina);
            cabinasOcupadas[idCabina] = false;
            texto ticket = //Cobrar();
            send esperarTicket[idCliente] = ticket;
        [] (not empty(solicitarCabina)) -> 
                if (not hayCabinasLibres(cabinasOcupadas)){
                    receive pagar(idCliente, idCabina);   // Espero que venga alguien a pagar, porque ahi se liberará una cabina
                    cabinasOcupadas[idCliente] = false;
                    text ticket = //Cobrar(idCliente);
                    send esperarTicket[idCliente] = ticket;
                }
                receive hayPedido(ok);
                receive solicitarCabina(idCliente);
                int cabina = buscarCabinaLibre(cabinasOcupadas);
                cabinasOcupadas[cabina] = true;
                send esperarCabina[idCliente](cabina);
                fi
        }
    }



###  5)A)


    chan Pedidos(texto);

    Process Administrativo[id: 1..N]{
        while(true){
            texto impresion = Trabajando();
            send pedidos(impresion);
        }
    }

    Process Impresora[id: 1..3] {
        texto pedido;
        while(true){
            receive pedidos(pedido);
            Imprimir(pedido);
            }
        }



### 5)B)


    chan pedidoAdmin(texto);
    chan pedidoDirector(texto);
    chan hayDocumento(boolean);

    Process Administrativo[id: 1..N]{
        while(true){
            texto impresion = Trabajando();
            send pedidos(impresion);
            send hayDocumento(True):
        }
    }

    Process Director {
        while(true){
            texto impresion = Trabajando();
            send pedidos(impresion);
            send hayDocumento(True):
        }
    }


    //Agregar proceso coordinador, recibe un pedido de la impresora, recibe un aviso hayDocumento, cuando tiene esas 2 cosas le dará un documento a la impresora.

    Process Impresora[id: 1..3] {
        texto pedido;
        boolean okey;
        while(true){
            receive hayDocumento(okey);
            if(not empty(pedidoDirector)){
                receive pedidoDirector(pedido);
            }else{
                receive pedidoAdmin(pedido);
            }
            Imprimir(pedido);
        }   
    }



### 5)C)
 

    chan Pedidos(texto);
    chan colaCoordinador(texto,boolean);

    Process Administrativo[id: 1..N] {
        int i;
        for i = 1..10 {
            texto impresion = Trabajando();
            send pedidos(impresion);
        }
    }

    Process Coordinador {
        texto pedido;
        int i;
        int rango = N*10;
        for i = 1..rango {
            receive pedidos(pedido);
            send colaCoordinador(pedido,true);
        }
        for i = 1..3 {
            send colaCoordinador("",false);
        }
    }


    Process Impresora[id: 1..3] {
        texto pedido;
        boolean ok;
        while(true){
            receive colaCoordinador(pedido,ok);
            Imprimir(pedido);
            if(!ok){
                break;
            }
        }
    }




### 5)D)

Solución 1:

    chan pedidoAdmin(texto);
    chan pedidoDirector(texto);
    chan hayDocumento(boolean);

    Process Administrativo[id: 1..N]{
        int i;
        for i = 1..10 {
            texto impresion = Trabajando();
            send pedidos(impresion);
            send hayDocumento(True):
        }
    }

    Process Director {
        int i
        for i = 1..10 {
            texto impresion = Trabajando();
            send pedidos(impresion);
            send hayDocumento(True):
        }
    }

    // Necesito coordinador que reciba el pedido y el aviso de la impresora y va a decidir qué pedido enviarle a esa impresora.

    Process Impresora[id: 1..3] {
        texto pedido;
        boolean okey;
        int i;
        for i = 1..20 {
            receive hayDocumento(okey);
            if(not empty(pedidoDirector)){
                receive pedidoDirector(pedido);
            }else{
                receive pedidoAdmin(pedido);        
            }
            Imprimir(pedido);
        }   
    }



Solución 2:


    chan pedidoAdmin(texto);
    chan pedidoDirector(texto);
    chan hayDocumento(boolean);
    chan colaDirector(texto);
    chan colaAdmin(texto);
    chan avisoImpresora(boolean);


    Process Administrativo[id: 1..N]{
        int i;
        for i = 1..10 {
            texto impresion = Trabajando();
            send pedidos(impresion);
            send hayDocumento(True):
        }
    }

    Process Director {
        int i
        for i = 1..10 {
            texto impresion = Trabajando();
            send pedidos(impresion);
            send hayDocumento(True):
        }
    }

    Process Coordinador {
        texto pedido;
        int i;
        boolean ok;
        int rango = (N + 1)*10;
        for i = 1..rango {
            receive hayDocumento(ok);
            //Recibiría aviso de impresora libre con su id
            if(not empty(pedidoDirector)) -->
                receive pedidoDirector(pedido);
                send colaDirector(pedido);
            [] (empty(pedidoDirector) && not empty(pedidoAdmin))
                    receive pedidoAdmin(pedido);
                    send colaAdmin(pedido);

            send avisoImpresora(true);
        }

        for i = 1..3{
            send avisoImpresora(false); // Debo avisarle a cada uno en específico, con su id.
        }
    }

    Process Impresora[id: 1..3] {
        texto pedido;
        boolean okey;
        int i;
        while(true) {
            //Aviso que estoy disponible, mando mi id
            receive avisoImpresora(okey);
            if(!okey){
                break;
            }
            if(not empty(colaDirector)){
                receive colaDirector(pedido);
            }else{
                receive colaAdmin(pedido);        
            }
            Imprimir(pedido);
        }   
    }   


# PMS

### 1)A)B)


            //Debo usar un arreglo porque tengo varias instancias de Examinadores.

    Process Examinador [id: 1..R] {
        texto r, res;
        while(true) {
            r = generarReporte();
            Analizador!reporte(r,id);
            Analizador?respuesta(res);      //NO espera en su posición??
        }
    }

    Process Analizador {
        texto p;
        int ide;
        while(true) {
            Examinador[*]?reporte(p,ide);
            p = Resolver(p);
            Examinador[ide]!respuesta(p);
        }
    }


###  1) C)


    Process Examinador [id: 1..R] {
        texto r, res;
        while(true) {
            r = generarReporte();
            Coordinador!reporte(r,id);
            Analizador?respuesta(res);      
            }
        }

    Process Coordinador {
        cola fila;
        texto r;
        int ide;
        do Examinador[*]?reporte(r,ide) -> push(fila,(r,ide));
        [] not empty(Fila); Analizador?pedido() -> pop(fila,(r,ide));
                                                   Analizador!reporte(r,ide);
        od
    }

    Process Analizador {
        texto p;
        int ide;
        while(true) {
            Coordinador!pedido();
            Coordinador?reporte(p,ide);
            p = Resolver(p);
            Examinador[ide]!respuesta(p);
        }
    }


###  1) D)

Me evitaría esperar la respuesta, sería 1 linea.

### 2)


    Process Empleado1 {
        texto muestras;
        while(true) {
            muestras = generandoMuestra();
            Administrador!enviarMuestra(muestras);
        }
    }

    Process Empleado2 {
        texto m,r;
        while(true) {
            Administrador!pedido();
            Administrador?enviarPedido(m);
            m = armarSet();
            Empleado3!enviarSet(m);
            Empleado3?respuesta(r);
        }
    }

    Process Administrador {
        Cola fila;
        texto m;
        do Empleado1?enviarMuestra(m) -> push(fila,m);
        [] not empty(c); Empleado2?pedido() -> pop(c,m);
                                               Empleado2!enviarPedido(m); 
        od
    }

    Process Empleado3 {
        texto m;
        while(true) {
            Empleado2?enviarSet(m);
            m = realizarAnalisis();
            Empleado2!respuesta(m);
        }
    }


### 1) A)


    Process Alumno [id: 1..N] {
        text e, nota;
        // Rinde el examen
        Coordinador!enviarExamen(e,id);
        Profesor?respuesta(nota);
    }

    Process Coordinador {
        Cola fila;
        text e;
        int ide;
        do Alumno[*]?enviarExamen(e,ide) -> push(fila,(e,ide));     //FUNCIONA COMO WHILE TRUE
        [] not empty(fila); Profesor?pedido() -> pop(fila,(e,ide)); // PORQUE SIN CONDICIÓN SE TOMA COMO TRUE Y EN CASO DE QUE
                                                 Profesor!enviarPedido(e,ide);      // NO RECIBA NADA QUEDA BLOQUEADA.
        od
    }

    Process Profesor {
        text e;
        int nota,i,ide;
        for i = 1..N {
            Coordinador!pedido();
            Coordinador?enviarPedido(e,ide);
            nota = corregirExamen(e);
            Alumno[ide]!respuesta(nota);
        }

    }


### 3)B)

    Process Alumno [id: 1..N] {
        text e, nota;
        // Rinde el examen
        Coordinador!enviarExamen(e,id);
        Profesor[*]?respuesta(nota);
    }

    Process Coordinador {           //CONSULTA: CUANDO VOY A SALIR DE ESE DO GUARDADO??
        Cola fila;
        text e;
        int ide,idProfesor;
        int cantAlumnos = 0;
        do cantAlumnos < N; Alumno[*]?enviarExamen(e,ide) -> push(fila,(e,ide));
        [] not empty(fila); Profesor[*]?pedido(idProfesor) -> pop(fila,(e,ide));
                                                              Profesor[idProfesor]!enviarPedido(e,ide);
                                                              cantAlumnos++;
        od
        for i = 1..N {
            Profesor[*]?pedido(idProfesor);
            Profesor[idProfesor]!enviarPedido(null,-1);
        }
    }

    Process Profesor[id: 1..P] {
        text e;
        int nota,i,ide;
        Coordinador!pedido(id);
        Coordinador?enviarPedido(e,ide);
        while(ide != -1){
            nota = corregirExamen(e);
            Alumno[ide]!respuesta(nota);
            Coordinador!pedido(id);
            Coordinador?enviarPedido(e,ide);
        }
    }


### 3) C)

     Process Alumno [id: 1..N] {
        text e, nota;
        Barrera!llegue();
        Barrera!comenzar();
        // Rinde el examen
        Coordinador!enviarExamen(e,id);
        Profesor[*]?respuesta(nota);
    }

    Process Barrera {
        int contador = 0; 
        int i;
        for i = 1..P {
            Alumno[*]?llegue();
        }
        for i = 1..P {
            Alumno[*]?comenzar();
        }
    }


    Process Coordinador {          
        Cola fila;
        text e;
        int ide,idProfesor;
        int cantAlumnos = 0;
        do cantAlumnos < N; Alumno[*]?enviarExamen(e,ide) -> push(fila,(e,ide));
        [] not empty(fila); Profesor[*]?pedido(idProfesor) -> pop(fila,(e,ide));
                                                 Profesor[idProfesor]!enviarPedido(e,ide);
                                                 cantAlumnos++;
        od
        for i = 1..N {
            Profesor[*]?pedido(idProfesor);
            Profesor[idProfesor]!enviarPedido(null,-1);
        }
    }

    Process Profesor[id: 1..P] {
        text e;
        int nota,i,ide;
        Coordinador!pedido(id);
        Coordinador?enviarPedido(e,ide);
        while(ide != -1){
            nota = corregirExamen(e);
            Alumno[ide]!respuesta(nota);
            Coordinador!pedido(id);
            Coordinador?enviarPedido(e,ide);
        }
    }



### 1) A)

//Genero demora? NO respeta el orden, confirmado.

    Process Persona [id: 1..P] {
        Empleado!llegue(id);
        Empleado?usarSimulador();
        //Usa el simulador
        Empleado!termine();
    }

    Process Empleado {
        int i,ide;
        for i = 1..P {
            Persona[*]?llegue(ide);
            Persona[ide]!usarSimulador();
            Persona[ide]?termine();
        }
    }


### 4)B)


     Process Persona [id: 1..P] {
        Empleado!llegue();
        Empleado?usarSimulador();
        //Usa el simulador
        Empleado!termine();
    }

    Process Empleado {
        int i,ide;
        for i = 1..P {
            Persona[i]?llegue(ide);
            Persona[i]!usarSimulador();
            Persona[i]?termine();
        }
    }


### 1) C)


    Process Persona [id: 1..P] {
        Coordinador!llegue(id);
        Empleado?usarSimulador();
        //Usa el simulador
        Empleado!termine();
    }

    Process Coordinador {
        cola c;
        int ide;
        do Persona[*]?llegue(ide) -> push(c,ide);
        [] not empty (c); Empleado?pedido() -> pop(c,ide);
                                               Empleado!envioPersona(ide);
    }

    Process Empleado {
        int i,ide;
        for i = 1..P {
            Coordinador!pedido();
            Coordinador?envioPersona(ide);
            Persona[ide]!usarSimulador();
            Persona[ide]?termine();
        }
    }


### 5)


    Process Espectador[id: 1..E] {
        texto m;
        Administrador!llegue(id);
        Administrador?usarMaquina();
        //Usa la maquina
        Administrador!termine(id);
    }


    Process Administrador {
        Cola c;
        int i,ide;
        boolean libre = true;
        while(true) {
            if(libre); Espectador?llegue(ide); -> libre = false; 
                                                  Espectador[ide]!usarMaquina();
            [] (!libre); Espectador?llegue(ide) -> push(c,ide);
            [] Espectador?termine(); -> 
                                        if not empty (c) {
                                            int siguiente = c.pop();
                                            Especatador[siguiente]!usarMaquina();
                                        }else{
                                            libre = true;
                                        }
            }
        }
