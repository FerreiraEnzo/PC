# ADA



### 1)


    Procedure ejercicio1 IS

        Task Type Banco IS 
            Entry 


        Task API;

        Task tarea;
            Entry Resultado(valor: OUT float);



### 1)A)


    Procedure ejercicio1 IS

        Task Type Camion;

        Task Type Camioneta;

        Task Type Auto;

        vecAutos(1..A) of Auto;
        vecCamioneta(1..B) of Camioneta;
        vecCamion(1..C) of Camion;

        Task Admin IS
            Entry accesoAuto;
            Entry accesoCamioneta;
            Entry accesoCamion;
            Entry salir(peso: IN integer);
        End Admin;
        

        Task Body Auto IS

        Begin
            Admin.accesoAuto;
            //Cruza el puente
            Admin.salirAuto;
        End Auto;

        Task Body Camioneta IS

        Begin
            Admin.accesoCamioneta;
            //Cruza el puente
            Admin.salirCamioneta;
        End Auto;


        Task Body Camion IS

        Begin
            Admin.accesoCamion;
            //Cruza el puente
            Admin.salirCamion;
        End Auto;
        

        Task Body Admin IS
            pesoTotal: Integer := 0;        
        Begin
            Loop
                SELECT 
                    WHEN(pesoTotal < 5) -> Accept accesoAuto do
                        pesoTotal = pesoTotal + 1;
                    End accesoAuto;
                OR
                    WHEN(pesoTotal < 4) -> Accept accesoCamioneta do
                        pesoTotal = pesoTotal + 2;
                    End accesoCamioneta;
                OR
                    WHEN(pesoTotal < 3) -> Accept accesoCamion do
                        pesoTotal = pesoTotal + 3;
                    End accesoCamion;
                OR
                    Accept Salir(peso: IN integer) -> do 
                        pesoTotal:= pesoTotal - peso;
                    End Salir;
                End SELECT;
            End Loop;
        End Admin;
    Begin
        NULL;
    End ejercicio1;

### 1)B)


    Procedure ejercicio1 IS

        Task Type Camion;

        Task Type Camioneta;

        Task Type Auto;

        vecAutos(1..A) of Auto;
        vecCamioneta(1..B) of Camioneta;
        vecCamion(1..C) of Camion;

        Task Admin IS
            Entry accesoAuto;
            Entry accesoCamioneta;
            Entry accesoCamion;
            Entry salir(peso: IN integer);
        End Admin;
        

        Task Body Auto IS

        Begin
            Admin.accesoAuto;
            //Cruza el puente
            Admin.salirAuto;
        End Auto;

        Task Body Camioneta IS

        Begin
            Admin.accesoCamioneta;
            //Cruza el puente
            Admin.salirCamioneta;
        End Auto;


        Task Body Camion IS

        Begin
            Admin.accesoCamion;
            //Cruza el puente
            Admin.salirCamion;
        End Auto;
        

        Task Body Admin IS
            pesoTotal: Integer := 0;        
        Begin
            Loop
                SELECT 
                    WHEN((accesoCamion'count = 0) and (pesoTotal < 5)) -> Accept accesoAuto do
                        pesoTotal = pesoTotal + 1;
                    End accesoAuto;
                OR
                    WHEN((accesoCamion'count = 0) and (pesoTotal < 4)) -> Accept accesoCamioneta do
                        pesoTotal = pesoTotal + 2;
                    End accesoCamioneta;
                OR
                    WHEN(pesoTotal < 3) -> Accept accesoCamion do
                        pesoTotal = pesoTotal + 3;
                    End accesoCamion;
                OR
                    Accept Salir(peso: IN integer) -> do 
                        pesoTotal:= pesoTotal - peso;
                    End Salir;
                End SELECT;
            End Loop;
        End Admin;

    Begin
        NULL;
    End ejercicio1;



### 2) A)

    Procedure ejercicio2 IS

        Task Type Cliente;

        Task Empleado;
            Entry Pedido(datos: IN texto; resultado: OUT texto);


        arrayClientes:(1..N) of Cliente;


        Task Body Cliente IS
            datos,res: texto;
        Begin
            Empleado.Pedido(datos,res);
        End Cliente;

        Task Body Empleado IS
        Begin
            Loop
                Accept Pedido(datos: IN texto; resultado: OUT texto) do
                    resultado := //resolverPedido(datos);
                End Pedido;
            End Loop;
        End Empleado;


### 2)B)

    Procedure ejercicio2 IS

        Task Type Cliente;

        Task Empleado;
            Entry Pedido(datos: IN texto; resultado: OUT texto);


        arrayClientes:(1..N) of Cliente;


        Task Body Cliente IS
            datos,res: texto;
        Begin
            SELECT
                Empleado.Pedido(datos,res);
            OR DELAY 600
                NULL;
            End SELECT;
        End Cliente;

        Task Body Empleado IS
        Begin
            Loop
                Accept Pedido(datos: IN texto; resultado: OUT texto) do
                    resultado := //resolverPedido(datos);
                End Pedido;
            End Loop;
        End Empleado;

### 2)C)

    Procedure ejercicio2 IS

        Task Type Cliente;

        Task Empleado;
            Entry Pedido(datos: IN texto; resultado: OUT texto);


        arrayClientes:(1..N) of Cliente;


        Task Body Cliente IS
            datos,res: texto;
        Begin
            SELECT
                Empleado.Pedido(datos,res);
            ELSE
                NULL;
            End SELECT;
        End Cliente;

        Task Body Empleado IS
        Begin
            Loop
                Accept Pedido(datos: IN texto; resultado: OUT texto) do
                    resultado := //resolverPedido(datos);
                End Pedido;
            End Loop;
        End Empleado;

### 2)D)


    Procedure ejercicio2 IS

        Task Type Cliente;

        Task Empleado;
            Entry Pedido(datos: IN texto; resultado: OUT texto);


        arrayClientes:(1..N) of Cliente;


        Task Body Cliente IS
            datos,res: texto;
        Begin
            SELECT
                Empleado.Pedido(datos,res);
            OR DELAY 600
                NULL;
            End SELECT;
            SELECT
                Empleado.Pedido(datos,res);
            ELSE
                NULL;
            End SELECT;
        End Cliente;

        Task Body Empleado IS
        Begin
            Loop
                Accept Pedido(datos: IN texto; resultado: OUT texto) do
                    resultado := //resolverPedido(datos);
                End Pedido;
            End Loop;
        End Empleado;



# Práctica Repaso MD

# ADA

### 1)


    Procedure ejercicio1 IS

        Task Type API IS
            Entry Solicitud(informacion: OUT texto);
        End API;

        arrayAPI: array(1..20) of API; 

        Task Type Programada;  


        Task Body API IS
        Begin
            Loop
                Accept Solicitud(informacion: OUT texto);
                    informacion := //procesarSolicitud();
                End Solicitud;
            End Loop;
        End API;


        Task Body Programada IS
            info:texto;
            arrayCotizaciones:array(1..20) of String;
        Begin
            FOR i IN 1..20 Loop
                SELECT
                    arrayAPI(i).Solicitud(info);
                    arrayCotizaciones(i) := info;
                OR DELAY 5
                    arrayCotizaciones(i) := info;
                END SELECT;
            End Loop;
        End Programada;

    Begin
        NULL;
    End ejercicio1;
            

### 2)

    Procedure ejercicio2 IS

        Task Type Persona;

        arrayPersona(1..P) of Persona;


        Task Empleado;
            Entry PedidoSinPrioridad(boletas: IN texto; dinero: IN float; vuelto: OUT float; recibos: OUT texto);
            Entry PedidoAnciano(boletas: IN texto; dinero: IN float; vuelto: OUT float; recibos: OUT texto);
            Entry PedidoMenosBoletas(boletas: IN texto; dinero: IN float; vuelto: OUT float; recibos: OUT texto);
        End Empleado;



        Task Body Persona IS
            vuelto,dinero: float;
            boletas : float := //obtenerBoletas();
            recibos: texto;
            esAnciano : boolean := //determinarEdad();

        Begin
            IF(esAnciano) THEN
                Empleado.PedidoAnciano(boletas, dinero, vuelto, recibos);
            ELSE IF (boletas < 5) THEN
                Empleado.PedidoMenosBoletas(boletas, dinero, vuelto, recibos);
            ELSE
                Empleado.PedidoSinPrioridad(boletas, dinero, vuelto, recibos);
            END IF;

        End Persona;

        Task Body Empleado IS
            
        Begin
            Loop
                SELECT 
                    Accept PedidoAnciano(boletas: IN texto; dinero: IN float; vuelto: OUT float; recibos: OUT texto) do
                        vuelto := //cobrarMonto(dinero);
                        recibos := //imprimirRecibos(boletas);
                    End PedidoAnciano;
                OR
                    WHEN(PedidoAnciano' count = 0) -> Accept PedidoMenosBoletas(boletas: IN texto; dinero: IN float; vuelto: OUT float; recibos: OUT texto) do 

                        vuelto := //cobrarMonto(dinero);
                        recibos := //imprimirRecibos(boletas);
                    End PedidoMenosBoletas;
                OR
                    WHEN(PedidoAnciano' count = 0) AND (PedidoMenosBoletas'count = 0) -> Accept PedidoSinPrioridad (boletas: IN texto; dinero: IN float; vuelto: OUT float; recibos: OUT texto) do 

                        vuelto := //cobrarMonto(dinero);
                        recibos := //imprimirRecibos(boletas);
                    End PedidoSinPrioridad;
                End SELECT;
            End Loop;
        End Empleado;

        Begin
            NULL;
        End ejercicio2;



### 3)

    Procedure ejercicio3 IS


        Task Type Sucursal IS
            Entry Calcular(IDProducto: IN integer);


        Task Central;
            Entry recibirCantidad(cantidad: IN integer);
            Entry Pedido(IDProducto: OUT integer);  // La sucursal le pide el dato, NO se reparte de manera secuencial, esto maximiza la concurrencia.
            Entry Fin;
        End Central;


        Task Body Sucursal IS
            id: integer;
            cantidad : integer := 0;
        Begin
            Loop
                Accept Calcular(IDProducto: IN Integer) do
                    id := idProducto;
                End Calcular;
                cantidad := //ObtenerVentas(id);
                Central.recibirCantidad(cantidad);
            End Loop;
        End Sucursal;


        Task Body Central IS
            idActual, cantidadActual: Integer;
            vectorContador: array(1..N) of Integer;
        Begin
            LOOP
                idActual := //generarArticulo();
                cantidadActual:= 0;  
                FOR i IN 1.200 Loop
                    SELECT
                        Accept Pedido(IDProducto: OUT integer) do
                            IDProducto := //idActual;
                        End Pedido;
                    OR
                        Accept RecibirCantidad(cantidad: IN integer);
                            cantidadActual += cantidad
                        End RecibirCantidad;
                    End SELECT;
                End Loop;
                FOR i IN 1..100 Loop
                    Accept Fin;
                End Loop;
                write("Producto: ", idActual, " Ventas: ", cantidadVentas);
            End Loop;
        End Central;


        Begin
            NULL;
        End ejercicio3;
        End 


            

# PMA

# Práctica 4:

### 1)A)

    chan Pedido(int, texto);
    chan Respuesta[N](texto);

    Process Cliente [id: 1..N] {
        texto reporte;

        send Pedido(id, reporte);
    }


    Process Empleado {
        texto rep;
        int idC;

        for int i = 1..N {
            receive Pedido(idC,rep);
            rep = //ResolverPedido(rep);
            send Respuesta[idC](rep);
        }
    }


### 1)B)

    chan Pedido(int, texto);
    chan Respuesta[N](texto);

    Process Cliente [id: 1..N] {
        texto reporte;

        send Pedido(id, reporte);
    }


    Process Empleado [id: 1..2] {
        texto rep;
        int idC;

        while(true) {
            receive Pedido(idC,rep);
            rep = //ResolverPedido(rep);
            send Respuesta[idC](rep);
        }
    }


### 1)C)

Se podría resolver sin utilizar procesos adicionales pero se generaría demora innecesaria.

    chan Reportes(int, texto);
    chan Pedido(int);
    chan Respuesta[N](texto);
    chan Siguiente[2](texto);


    Process Cliente [id: 1..N] {
        texto reporte, resp;

        send Reportes(id, reporte);
        receive Respuesta[id](resp);
    }

    Process Administrador {
        int idEmp,idCliente;
        texto respuesta,ped;

        while(true) {
            receive Pedido(idEmp);
            if(empty (Reportes)){
                respuesta := "vacío";
            }else{
                receive Reportes(idCliente,respuesta);
            }
            send Siguiente[idEmp](idCliente,respuesta);
        }
    }

    Process Empleado [id: 1..2] {
        texto rep;
        int idC;

        while(true) {
            send Pedido(id);
            receive Siguiente(idC,rep);
            if(rep = "vacio"){
                delay(900);
            }else{
                rep := //ResolverPedido(rep);
                send Respuesta[idC](rep);
            }
        }
    }


### 2)

    chan colaBanco(int, texto);
    chan colaPago(int);
    chan Pago[5](int);
    chan Comprobante[P](texto);
    chan asignarCaja[P](int);
    chan liberar(int);


    Process Persona [id: 1..P] {
        texto resp,ped;
        int idCaja, monto;

        send colaBanco(id, ped);     //Avisa al admin que llegó
        receive asignarCaja[id](idCaja);    //Espera que le asignen una caja
        send colaPago[idCaja](id);          //Se pone en la cola de espera de la caja
        receive atencion[id];               //Espera que lo atiendan en esa caja
        send pago[idCaja](monto);           //Realiza el pago
        receive Comprobante[id](resp);        //Espera la respuesa/comprobante
        send liberar(idCaja);                 //Avisa que libera la caja
    }


    Process Administrador {
        int idCaja,idCl;
        int cajaMin;
        vectorContador [5] = (vectorContador[5], 0); //Cuenta la cantidad de gente en espera de pago por caja.

        while(true) {
            //IF NO determinístico
            if(not Empty(colaBanco)) && empty(liberar) -->
                receive colaBanco(idCl);                //Espero que llegue un cliente
                cajaMin := //minimo(vectorContador);    //Calcula el mínimo entre las cajas
                vectorContador[cajaMin]++;          //Incremento, ya que voy a tener una persona esperando en esa caja
                send asignarCaja[idCl](cajaMin);
            [] ((not empty liberar)) -->
                receive liberar(idCaja);
                vectorContador[idCaja] --;  //Decremento la cantidad de gente esperando para esa caja, la liberaron.  
        }
    }


    Process Caja [id: 1..5] {
        int idCliente;
        texto compr;

        while(true) {
            receive colaPago[id](idCliente);
            send atencion[idCliente]();
            compr := //Cobrar(compr);
            send comprobante[idCliente](compr);
        }
    }

### 5)A)

    chan Pedido(texto);


    Process Administrativo [id: 1..N] {
        texto doc;

        while(true) {
            doc := //elaborarDocumento();
            send Pedido(doc);
        }
    }

    Process Impresora [id: 1..3] {
        texto docu;

        while(true) {
            receive Pedido(docu);
            //Imprimir(docu);
        }
    }

### 5)B)

    chan Pedido(texto);
    chan PedidoDirector(texto);
    chan aviso();
    chan impresoraLibre(boolean);
    chan impresion(texto,id);

    Process Administrativo [id: 1..N] {
        texto doc;

        while(true) {
            doc := //elaborarDocumento();
            send Pedido(doc);
            send aviso();
        }
    }

    Process Coordinador {
        boolean ok;
        texto doc;
        int idImp;

        while(true) {
            receive impresoraLibre(ok,idImp);
            receive aviso();

            if((not empty PedidoDirector)) --> 
                receive PedidoDirector(doc);
            []((empty PedidoDirector)) && ((not empty Pedido)) --> 
                receive Pedido(doc);

            send impresion[idImp](doc);
        }
    }

    Process Director {
        texto documento;

        while(true){
            //Elaborar(documento);
            send PedidoDirector(documento);
            send aviso();
        }
    }


    Process Impresora [id: 1..3] {
        texto docu;

        while(true) {
            send impresoraLibre(true,id);
            receive impresion(docu);
            //Imprimir(docu);
        }
    }


### 5)C)

    chan Pedido(texto);
    chan tarea(texto);

    Process Administrativo [id: 1..N] {
        texto doc;

        for i IN 1..10 {
            doc := //elaborarDocumento();
            send Pedido(doc);
        }
    }

    Process Coordinador {
        texto docu;

        for i IN N*10 {
            receive Pedido(docu);
            send tarea(docu);
        }

        for i IN 1..3 {
            docu := "Fin";
            send tarea(docu);
        }
    }

    Process Impresora [id: 1..3] {
        texto docu;

        while(true) {
            receive tarea(docu);
            if(docu = "Fin"){
                break;
            }
            //Imprimir(docu);
        }
    }



### 5)D)

    chan Pedido(texto);
    chan PedidoDirector(texto);
    chan aviso();
    chan impresoraLibre(boolean,int);
    chan impresion(texto);

    Process Administrativo [id: 1..N] {
        texto doc;

        FOR i IN 1..10 {
            doc := //elaborarDocumento();
            send Pedido(doc);
            send aviso();
        }
    }

    Process Coordinador {
        boolean ok;
        texto doc;
        int idImp;

        FOR i IN (N+1) * 10 {
            receive impresoraLibre(ok,idImp);
            receive aviso();

            if((not empty PedidoDirector)) --> 
                receive PedidoDirector(doc);
            []((empty PedidoDirector)) && ((not empty Pedido)) --> 
                receive Pedido(doc);

            send impresion[idImp](doc);
        }

        FOR i IN 1..3 {
            send impresion[i]("Fin");
        }
    }

    Process Director {
        texto documento;

        FOR i IN 1..10 {
            //Elaborar(documento);
            send PedidoDirector(documento);
            send aviso();
        }
    }


    Process Impresora [id: 1..3] {
        texto docu;

        while(true) {
            send impresoraLibre(true,id);
            receive impresion[id](docu);
            if(docu = "Fin") {
                break;
            }
            //Imprimir(docu);
        }
    }


# PMS

# Práctica 4


### 1)B)

    Process Examinador[id: 1..R] {
        texto direccion;
        texto res;

        while(true) {
            direccion := //BuscarFallas();
            Analizador!enviar(direccion,id);
            Analizador?respuesta(res);
        }
    }

    Process Analizador {
        texto falla;
        int idEx;

        while(true) {
            Examinador[*]?enviar(falla,idEx);
            falla := //Examinar();
            Examinador[idEx]!respuesta(falla);
        }
    }



### 1)C)

    Process Examinador[id: 1..R] {
        texto direccion;
        texto res;

        while(true) {
            direccion := //BuscarFallas();
            Coordinador!enviar(direccion,id);
            Analizador?respuesta(res);
        }
    }


    Process Coordinador {
        cola Buffer;
        texto falla;
        int idEx;

        do Examinador[*]?enviar(falla,idEx); -> push(buffer,(falla,idEx));
        [] not empty (Buffer); Analizador?pedido() -> pop(buffer,falla,idEx);
                                                    Analizador!Trabajo(falla,idEx);
    }

    Process Analizador {
        texto falla;
        int idEx;

        while(true) {
            Coordinador!Pedido();
            Coordinador?Trabajo(falla,idEx);
            falla := //Examinar();
            Examinador[idEx]!respuesta(falla);
        }
    }


### 1)D)


Me ahorraría una línea de código en el Examinador. 


### 2)


//Creo que debo usar coordinador para que el EmpleadoUno envíe los datos y pueda seguir trabajando. Sino se bloquea en caso de que el EmpleadoDos NO esté disponible para recibir.

    Process EmpleadoUno {
        texto muestras;

        while(true) {
            muestras := //PrepararMuestras();
            Coordinador!enviarMuestras(muestras);
        }
    }

    Process Coordinador {
        cola Buffer;
        texto m;

        do EmpleadoUno?enviarMuestras(m) -> push(buffer,m);
        [] not empty (buffer); EmpleadoDos?Pedido() -> pop(buffer,m);
                                                       EmpleadoDos!envio(m);
    }   

    Process EmpleadoDos {
        texto setAnalisis;
        texto m,res;

        while(true) {
            Coordinador!Pedido();
            Coordinador?envio(m);
            //armarSet(setAnalisis,m);
            EmpleadoTres!enviarSet(setAnalisis);
            EmpleadoTres?resultado(res);
            //Archivar(res);
        }
    }

    Process EmpleadoTres {
        texto a,result;

        while(true) {
            EmpleadoDos?enviarSet(a);
            //RealizarAnalisis(a,result);
            EmpleadoDos!resultado(result);
        }
    }

# Práctica REPASO - PMS

### 1)

    Process Empleado [id: 1..100] {
        texto doc;

        while(true) {
            doc := //Trabajar();
            Coordinador!solicitud(doc);
        }
    }


    Process Coordinador {
        Cola buffer;
        texto s,docu;
        int idImp;

        do Empleado[*]?solicitud(s) -> push(buffer,s);
        [] not empty (buffer); Impresora[*]?Pedido(idImp) -> pop(buffer,docu);
                                                             Impresora[idEmp]!Trabajo(docu);
    }


    Process Impresora [id: 1..5]{
        texto documento;

        while(true){
            Coordinador!Pedido(id);
            Coordinador?Trabajo(documento);
            //Imprimir(documento);
        }
    }


### 2)

    Process Persona[id: 1..P] {
        Terminal!solicitudPaso(id);
        Terminal?Turno[id]();
        //Usa la terminal
        Terminal!Fin();
    }


    Process Terminal {
        boolean libre = true;
        int idPers;
        Cola c;

        do Persona[*]?solicitudPaso(idPers) -> 
                                                if(libre) {
                                                    Persona[idPers]!Turno();
                                                    libre = false;
                                                }else{
                                                    push(c,idPers);
                                                }
        [] Persona[*]?Fin() -> 
                                if(empty(c)){
                                    libre = true;
                                }else{
                                    idPers := pop(c);
                                    Persona[idPers]!Turno();
                                }
    }


# Práctica REPASO - PMA

### 1)

    chan Pedido(int);
    chan Resultado[100](texto);

    Process Empleado [id: 1..100] {
        texto res;

        while(true) {
            send Pedido(id);
            receive resultado(res); 
        }   

    }


    Process Impresora [1..5] {
        int idCl;
        texto resp;

        while(true) {
            receive Pedido(idCl);
            resp := //resolverPedido();
            send resultado[idCl](resp);
        }

    }


### 3)

    chan PedidoSinPrioridad(int,int,int);
    chan PedidoMenosBoletas(int,int,int);
    chan PedidoEmbarazada(int,int,int);
    chan resultados[P](int,texto);
    chan aviso();

    Process Persona [id: 1..P] {
        int edad,dinero,vuelto;
        boolean embarazada;
        int cantidadBoletas;
        texto recibos;

        

        if(embarazada) {
            send PedidoEmbarazada(id,cantidadBoletas,dinero);
        }else if(cantidadBoletas < 5){
                send PedidoMenosBoletas(id,cantidadBoletas,dinero);
        }else{
                send PedidoSinPrioridad(id,cantidadBoletas,dinero);
            }
        
        send aviso();
        receive resultados[id](vuelto,recibos);
        }
        
    

    Process Caja {
        int cantidad, monto,idC;
        texto recibos;

        for i IN 1..P {
            
            receive aviso();

            if(not empty PedidoEmbarazada) --> 
                receive PedidoEmbarazada(idC,cantidad,monto);
            [] (empty PedidoEmbarazada) && (not empty PedidoMenosBoletas) -->
                receive PedidoMenosBoletas(idC,cantidad,monto);
            [] (empty PedidoEmbarazada) && (empty PedidoMenosBoletas) -->
                receive PedidoSinPrioridad(idC,cantidad,monto);

            //Cobrar(cantidad, monto, recibos);
            send respuesta[idC](monto,recibos);
        }
    }


# Parcial 1ra Fecha 2025 MD - Tema 1 - APU/Licenciatura

### 1) PMA)

    chan llegaCliente(int,int);
    chan respuesta[P](texto);


    Process Persona [id: 1..P] {
        int DNI;
        texto entrada;

        DNI := //obtenerDNI();
        send llegaCliente(id,DNI);
        receive respuesta[id](entrada);
    }

    Process Empleado [id: 1..3] {
        int idCl,dniCl;
        texto res;

        while(true) {
            receive llegaCliente(idCl,dniCl);
            res := obtenerEntrada(dniCl);
            send respuesta[idCl](res);
        }
    }


### 2) PMS)
   

    Process Deportista[id: 1..P] {

        Entrenador!solicitud(id);
        Entrenador[id]?Turno();
        //Usa la bicicleta
        Entrenador!Salir();
    }

    Process Entrenador {
        Cola buffer;
        int idDeportista;
        boolean libre = true;


        do Deportista[*]?solicitud(idDeportista) -> if(libre) {
                                                        libre = false;
                                                        Deportista[idDeportista]!Turno();
                                                    }else{
                                                        buffer.push(idDeportista);
                                                    }
        [] Deportista[*]?Fin() -> if(empty buffer){
                                    libre = true;
                                  }else{
                                    idDeportista = buffer.pop();
                                    Deportista[idDeportista]!Turno();
                                  }
        od
    }



### 3) ADA)


    Procedure ejercicio3 IS

        Task Type Persona;

        arrayPersona:array(1..N) of Persona;

        Task Empleado;
            Entry pedidoUrgencia(receta: IN texto; medicamento: OUT texto);
            Entry pedidoGeneral(receta: IN texto; medicamento: OUT texto);
            Entry pedidoAmbulatorio(receta: IN texto; medicamento: OUT texto);
        End Empleado;


        Task Body Persona IS
            prioridad: integer;
            receta,medicamento: texto;
        Begin
            prioridad:= ObtenerPrioridad();

            if(prioridad = 0){
                Empleado.pedidoUrgencia(receta);
            }else if(prioridad = 1){
                Empleado.pedidoGeneral(receta);
            }else
                Empleado.pedidoAmbulatorio(receta);
            End IF;
        End Persona;


        Task Body Empleado IS

        Begin

            for i IN 1..N Loop
                SELECT
                    Accept pedidoUrgencia(receta: IN texto; medicamento: OUT texto); do
                        medicamento := dispensarMedicamento(receta);
                    End pedidoUrgencia;
                OR
                    WHEN(pedidoUrgencia'count = 0) Accept pedidoGeneral(receta: IN texto; medicamento: OUT texto); do
                        medicamento := dispensarMedicamento(receta);
                    End pedidoGeneral; 
                OR
                    WHEN(pedidoUrgencia'count = 0) AND (pedidoGeneral'count = 0) Accept pedidoAmbulatorio(receta: IN texto; medicamento: OUT texto); do
                        medicamento := dispensarMedicamento(receta);
                    End pedidoAmbulatorio;  
                End SELECT;
            End Loop;
        End Empleado;

    Begin  
        NULL;
    End ejercicio3;

# Ejercicio 5 Práctica 4 - PMA

### 5)A)

    chan Reporte(texto);


    Process Administrativo [id: 1..N] {
        texto doc;

        while(true) {
            doc := //ElaborarDocumento();
            send Reporte(doc);
        }
    }

    Process Impresora [id: 1..3] {
        texto docu;

        while(true){
            receive Reporte(docu);
            //Imprimir(docu);
        }
    }


### 5)B)

    chan Reporte(texto);
    chan ReporteDirector(texto);
    chan impresoraLibre(id);
    chan Trabajo[3](texto);
    chan Aviso();

    Process Administrativo [id: 1..N] {
        texto doc;

        while(true) {
            doc := //ElaborarDocumento();
            send Reporte(doc);
            send Aviso();
        }
    }

    Process Director {
        texto d;

        while(true) {
            d := //ElaborarDocumento();
            send ReporteDirector(d);
            send Aviso();
        }
    }

    Process Admin {
        texto docu;
        int idImpresora;

        while(true) {
            receive impresoraLibre(idImpresora);
            receive Aviso();
            if(not empty (ReporteDirector)) -->
                receive ReporteDirector(docu);
            [] (empty ReporteDirector) && ((not empty Reporte)) -->
                receive Reporte(docu);
            
            send Trabajo[idImpresora](docu);
        }
    }

    Process Impresora [id: 1..3] {
        texto docu;

        while(true){
            send impresoraLibre(id);
            receive Trabajo[id](docu);
            //Imprimir(docu);
        }
    }

### 5)C)

    chan Reporte(texto);
    chan Trabajo[3](texto);


    Process Administrativo [id: 1..N] {
        texto doc;

        FOR i IN 1..10 {
            doc := //ElaborarDocumento();
            send Reporte(doc);
        }
    }

    Process Admin {
        int idImpresora;
        texto docu;

        FOR i IN N*10 {
            receive impresoraLibre(idImpresora);
            receive Reporte(docu);
            send impresoraLibre[idImpresora](docu);
        }
        
        FOR i IN 1..3 {
            texto fin = "Fin"; 
            send Trabajo[i](fin);
        }
    }


    Process Impresora [id: 1..3] {
        texto docu;

        while(true){
            send impresoraLibre(id);
            receive Trabajo[id](docu);
            if(docu == "Fin"){
                break;
            }else{
                //Imprimir(docu);    
            }
        }
    }

### 5)D)

    chan Reporte(texto);
    chan ReporteDirector(texto);
    chan impresoraLibre(id);
    chan Trabajo[3](texto);
    chan Aviso();

    Process Administrativo [id: 1..N] {
        texto doc;

        FOR i IN 1..10 {
            doc := //ElaborarDocumento();
            send Reporte(doc);
            send Aviso();
        }
    }

    Process Director {
        texto d;

        FOR i IN 1..10 {
            d := //ElaborarDocumento();
            send ReporteDirector(d);
            send Aviso();
        }
    }

    Process Admin {
        texto docu;
        int idImpresora;

        FOR i IN (N+1) * 10 {
            receive impresoraLibre(idImpresora);
            receive Aviso();
            if(not empty (ReporteDirector)) -->
                receive ReporteDirector(docu);
            [] (empty ReporteDirector) && ((not empty Reporte)) -->
                receive Reporte(docu);
            
            send Trabajo[idImpresora](docu);
        }

        FOR i IN 1..3 {
            texto fin = "Fin";
            send Trabajo[i](fin);
        }
    }

    Process Impresora [id: 1..3] {
        texto docu;

        while(true){
            send impresoraLibre(id);
            receive Trabajo[id](docu);
            if(docu == "Fin"){
                break;
            }else{
                //Imprimir(docu);
            }
        }
    }


# Parcial 1ra Fecha 2025 MD - Tema 2 - APU/Licenciatura


### 1) 


    chan llegaCliente(int,int);
    chan respuesta[P](texto);
    chan Pedido(int);
    chan Trabajo[3](int,int);

    Process Persona[id: 1..P] {
        texto entrada;
        int DNI;

        DNI := obtenerDni();
        send llegaCliente(id,DNI);
        receive respuesta[id](entrada);
    }

    Process Admin {
        int idCliente,dniCl;
        int idEmpleado;

        for i IN 1..P {
            receive Pedido(idEmpleado);
            receive llegaCliente(idCliente,dniCl);
            send Trabajo[idEmpleado](idCliente,dniCl);
        }

        for i IN 1..3 {
            send Trabajo[i](-1,-1);
        }
    }

    Process Empleado [id: 1..3] {
        int idCl,dniCl;
        texto resp;

        while(true) {
            send Pedido(id);
            receive Trabajo[id](idCl,dniCl);
            if(idCl == -1) && (dniCl == -1) {
                break;
            }else{
                resp := obtenerEntrada(dniCl);
                send respuesta[idCl](resp);
            }
        }
    }


### 2)

//En el orden del ID

    Process Deportista [id: 1..P] {

        Entrenador!Solicitud();
        //Usa la bicicleta 
        Entrenador!Salir();
    }

    Process Entrenador {
        int idCl;

        for i IN 1.. P {
            Deportista[i]?Solicitud();
            Deportista[i]?Salir();
        }
    }



### 3)

// Es igual al del Tema 1.

    Task Type Pasajero IS
        

    Task Empleado IS
        Entry pedido(codigo: IN integer; )



# Parcial 2025 Primera Fecha MD - Tema 1

# PMA

### 1)

    chan pedido(int,int);
    chan respuesta(texto);

    Process Persona [id: 1..P] {
        int DNI;
        texto entrada;

        DNI := obtenerDni();
        send Pedido(id,DNI);
        receive respuesta[id](entrada);
    }

    Process Empleado [id: 1..3] {
        int idCl,dniCl;
        texto resp;

        while(true) {
            receive Pedido(idCl,dniCl);
            resp := //obtenerEntrada(dniCl);
            send respuesta[idCl](resp);
        }
    }



### 2) PMS)


    Process Deportista [id: 1..P] {

        Entrenador!llegue(id);
        Entrenador[id]?Turno();
        //Usa la bicicleta
        Entrenador!Salir();
    }

    Process Entrenador {
        int idCl;
        Cola c;
        boolean libre = true;

        do Deportista[*]?llegue(idCl) -> if(libre){
                                            Deportista[idCl]!Turno();
                                            libre = false;
                                        }else{
                                            c.push(idCl);
                                        }
        [] Deportista[*]?Salir() -> if(c.isEmpty){
                                        libre = true;
                                    }else{
                                        idCl := c.pop();
                                        Deportista[idCl]!Turno();
                                    }
    }


### 3)

    Procedure ejercicio3 IS

        Task Type Pasajero;

        arrayPasajeros: array(1..P) of Pasajero


        Task Empleado IS
            Entry pedidoMovilidad(codigo: IN integer; puerta: OUT string; horaSalida: OUT time);
            Entry pedidoInmediato(codigo: IN integer; puerta: OUT string; horaSalida: OUT time);
            Entry pedidoSinPrioridad(codigo: IN integer; puerta: OUT string; horaSalida: OUT time);
        End Empleado;


        Task Body Pasajero IS
            prioridad: integer;
            codigoVuelo:integer;
            puerta: string;
            horaSalida: time;

        Begin
            prioridad := obtenerPrioridad();
            codigoVuelo := obtenerVuelo();

            IF(prioridad = 0) THEN
                Empleado.pedidoMovilidad(codigoVuelo,puerta,horaSalida);
            ELSE IF(prioridad = 1) THEN
                Empleado.pedidoInmediato(codigoVuelo,puerta,horaSalida);
            ELSE
                Empleado.pedidoSinPrioridad(codigoVuelo,puerta,horaSalida);
            End IF;
        End Pasajero;

        Task Body Empleado IS

        Begin
            FOR i IN 1..P Loop
                SELECT
                    Accept pedidoMovilidad(codigo: IN integer; puerta: OUT string; horaSalida: OUT time) do
                        puerta := obtenerPuerta(codigo);
                        horaSalida := obtenerHora(codigo);
                    End pedidoMovilidad;
                OR
                    WHEN(pedidoMovilidad'count = 0) -> Accept pedidoInmediato(codigo: IN integer; puerta: OUT string; horaSalida: OUT time) do
                        puerta := obtenerPuerta(codigo);
                        horaSalida := obtenerHora(codigo);
                    End pedidoInmediato;
                OR
                    WHEN(pedidoMovilidad'count = 0) AND (pedidoInmediato'count = 0) -> Accept pedidoSinPrioridad(codigo: IN integer; puerta: OUT string; horaSalida: OUT time) do
                        puerta := obtenerPuerta(codigo);
                        horaSalida := obtenerHora(codigo);
                    End pedidoSinPrioridad;
                End SELECT;
            End Loop;
        End Empleado;

    Begin
        NULL;
    End ejercicio3;