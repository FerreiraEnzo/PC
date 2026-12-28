

### 1)A)

    Procedure Puente is

        Task Type Auto;
            arrAutos: array(1..A) of Auto;

        Task Body Auto IS
        Begin
            Coordinador.PedidoAuto();
            //Cruza el puente
            Coordinador.Salir(1);
        End Auto;


        Task Type Camioneta;
            arrCamionetas: array(1..B) of Camioneta;

        Task Body Camioneta IS
        Begin
            Coordinador.accesoCamioneta();
            //Cruza el puente
            Coordinador.salir(2);
        End Camioneta;


        Task Type Camion;
            arrCamiones: array(1..C) of Camion;
        
        Task Body Camion IS
        Begin
            Coordinador.accesoCamion();
            //Cruza el puente
            Coordinador.salir(3);
        End Camion;


        Task Coordinador IS
            Entry AccesoAuto;
            Entry AccesoCamioneta;
            Entry AccesoCamion;
            Entry Salir(peso: IN integer);

        Task Body Coordinador IS
            pesoTotal: integer := 0;
        Begin
            Loop
                SELECT 
                    WHEN(pesoTotal < 5) -> 
                        accept AccesoAuto() do
                            pesoTotal += 1;
                        end AccesoAuto;
                OR
                    WHEN(pesoTotal < 4) -> 
                        accept AccesoCamioneta() do
                            pesoTotal += 2;
                        end AccesoCamioneta;
                OR
                    WHEN(pesoTotal < 3) -> 
                        accept AccesoCamion() do
                            pesoTotal += 3;
                        end AccesoCamio;
                OR
                    Accept Salir(peso: IN integer) do 
                        pesoTotal -= peso;
                    End Salir;
                End SELECT;
            End Loop;
        End Coordinador,
    Begin
        NULL;
    end Puente;

// Cuando no tengo SELECT y tengo un accept si me voy a quedar clavado ahi, porque no me garantiza que haya alguien del otro lado mandandome algo en un entry call. En cambio, cuando tengo un SELECT sin WHEN puede entrar a cualquier ACCEPT, en cambio cuando tengo un WHEN esa condición va a tener que ser verdadera. 
El SELECT me garantiza que cuando entre a un accept voy a tener a alguien del otro lado mandandome algo en un entry Call


### 1)B)

    Procedure Puente is

        Task Type Auto;
            arrAutos: array(1..A) of Auto;

        Task Body Auto IS
        Begin
            Coordinador.PedidoAuto();
            //Cruza el puente
            Coordinador.Salir(1)
        End Auto;


        Task Type Camioneta;
            arrCamionetas: array(1..B) of Camioneta;

        Task Body Camioneta IS
        Begin
            Coordinador.accesoCamioneta();
            //Cruza el puente
            Coordinador.salir(2);
        End Camioneta;


        Task Type Camion;
            arrCamiones: array(1..C) of Camion;
        
        Task Body Camion IS
        Begin
            Coordinador.accesoCamion();
            //Cruza el puente
            Coordinador.salir(3);
        End Camion;


        Task Coordinador IS
            Entry AccesoAuto;
            Entry AccesoCamioneta;
            Entry AccesoCamion;
            Entry Salir(peso: IN integer);

        Task Body Coordinador IS
            pesoTotal: integer := 0;
        Begin
            Loop
                SELECT 
                    WHEN(pesoTotal < 5) and (AccesoCamion'count = 0) -> 
                        accept AccesoAuto() do
                            pesoTotal += 1;
                        end AccesoAuto;
                OR
                    WHEN(pesoTotal < 4) and (AccesoCamion'count = 0) -> 
                        accept AccesoCamioneta() do
                            pesoTotal += 2;
                        end AccesoCamioneta;
                OR
                    WHEN(pesoTotal < 3) -> 
                        accept AccesoCamion() do
                            pesoTotal += 3;
                        end AccesoCamio;
                OR
                    accept Salir(peso: IN integer) do 
                        pesoTotal -= peso;
                    end Salir;
                end SELECT;
            end Loop;
        end Coordinador,
    Begin
        NULL;
    end Puente;



### 2)A)


    Procedure Banco is
        Task Type Cliente;
            entry Respuesta(Res: IN texto);

        End Cliente;

        arrClientes: array(1..N) of Cliente;
        

        Task Empleado is
            entry Pedido(ped: IN texto; resp: OUT texto);
            

        Task Body Cliente is
            Resp:texto;

        Begin
            Empleado.Pedido("Pago",res);
        End Cliente;


        Task Body Empleado is
        Begin
            Loop
                accept Pedido(ped: IN texto; resp: OUT texto) do
                    resp:= //Cobrar(ped);
                End Pedido;
            End Loop;
        End Empleado;
    Begin
        null;
    End ;


### 2)B)

    Procedure Banco is
        Task Type Cliente;
            entry Respuesta(Res: IN texto);

        End Cliente;

        arrClientes: array(1..N) of Cliente;
        

        Task Empleado is
            entry Pedido(ped: IN texto; resp: OUT texto);
            

        Task Body Cliente is
            Resp:texto;

        Begin
            SELECT
                Empleado.Pedido("Pago",res);
            OR DELAY 600
                NULL;
            End SELECT;
        End Cliente;



        Task Body Empleado is
        Begin
            Loop
                accept Pedido(ped: IN texto; resp: OUT texto) do
                    resp:= //Cobrar(ped);
                End Pedido;
            End Loop;
        End Empleado;
    Begin
        null;
    End ;


### 2)C)


    Procedure Banco is
        Task Type Cliente;
            entry Respuesta(Res: IN texto);

        End Cliente;

        arrClientes: array(1..N) of Cliente;
        

        Task Empleado is
            entry Pedido(ped: IN texto; resp: OUT texto);
            

        Task Body Cliente is
            Resp:texto;

        Begin
            SELECT
                Empleado.Pedido("Pago",res);
            ELSE
                NULL;
            End SELECT;
        End Cliente;



        Task Body Empleado is
        Begin
            Loop
                accept Pedido(ped: IN texto; resp: OUT texto) do
                    resp:= //Cobrar(ped);
                End Pedido;
            End Loop;
        End Empleado;
    Begin
        null;
    End ;


### 2)D)


    Procedure Banco is
        Task Type Cliente;
            entry Respuesta(Res: IN texto);

        End Cliente;

        arrClientes: array(1..N) of Cliente;
        

        Task Empleado is
            entry Pedido(ped: IN texto; resp: OUT texto);
            

        Task Body Cliente is
            Resp:texto;

        Begin
            SELECT
                Empleado.Pedido("Pago",res);
            OR DELAY 600
                SELECT
                Empleado.Pedido("Pago",res);
            ELSE
                NULL;
                End SELECT;
            End SELECT;

        End Cliente;



        Task Body Empleado is
        Begin
            Loop
                accept Pedido(ped: IN texto; resp: OUT texto) do
                    resp:= //Cobrar(ped);
                End Pedido;
            End Loop;
        End Empleado;
    Begin
        null;
    End ;


### 3)

    Procedure ejercicio3a is 

        Task Central is

            Entry Pedido1(s: IN texto);    
            Entry Pedido2(s: IN texto);
            Entry finTimer;
        End Central;

        Task Body Central is 
            fin:boolean;
            s:texto;
        Begin
            accept Pedido1(s: IN texto);
            Loop
                SELECT 
                    accept Pedido1(s);
                OR
                    accept Pedido2(s);
                    Timer.iniciarTimer();
                    fin:=false;
            While(not fin) Loop
                SELECT 
                    WHEN(finTimer'count = 0) ->
                        accept Pedido2(s);
                OR
                    accept finTimer do
                        fin:=True;
                    End finTimer;
                End SELECT;
            End Loop;
        End Central;
    Begin
        NULL;
    End ejercicio3a;


        Task Timer is
            Entry iniciarTimer();
        End Timer;

        Task Body Timer is
        Begin
            Loop
                accept iniciarTimer();
                DELAY 180;
                Central.finTimer();
            End Loop;
        End Timer;


        Task Proceso1 is
            senial: texto;

        Task Body Proceso1 is
        Begin
            Loop
                senial:= //crear();
                SELECT    
                    Central.Pedido1();
                OR DELAY 120
                    NULL;
                End SELECT;
            End Loop;
        End Proceso1;
          
                
        Task Proceso2 is
           senial: texto;

        Task Body Proceso2 is
        Begin
            senial:= //crear();
            Loop
                SELECT      
                    Central.Pedido1();          //La vuelve a mandar más de una vez?
                    senial:= //crear();
                ELSE
                    DELAY 60;       // Por qué NO un OR DELAY?
                End SELECT;
            End Loop;
        End Proceso2;

        //Or delay espero cierto tiempo a que se lleve a cabo la comunicación, en cambio, select else es inmediatamente si no me puedo comunicar y debo hacer otra cosa.

### 4)

    Procedure ejercicio4 is 


        Task type Persona;
        Task type Enfermera;

            arrPersonas: array(1..N) of Persona;
            arrEnfermeras: array(1..E) of Enfermera;

        Task Medico;
            Entry atencionEnfermera(p: IN texto);
            Entry atencionPersona(p: IN texto);
        End Medico;

        
        Task Escritorio;
            Entry dejarNota(n: IN texto);
            Entry revisar(n: IN OUT texto);
        End Escritorio;


        Task Body Persona is
            intentos: integer := 0;
            continuar: boolean := true;
            pedido:text;
        Begin
            pedido:= //Generar();
            while(intentos < 3) and (continuar) Loop
                SELECT 
                    Medico.atencionPersona(pedido);
                    continuar:=false;
                OR DELAY 300
                    intentos += 1;
                    if(intentos < 3) then
                        DELAY 600
                    End IF;
                End SELECT;
            End Loop;
        End Persona;

        
        Task Body Enfermera is
            pedido:texto;
        Begin
            Loop
                pedido:=//Generar();
                SELECT
                    Medico.atencionEnfermera(pedido);
                ELSE
                    Escritorio.dejarNota(pedido);
                End SELECT;
            End Loop;
        End Enfermera;


        Task Body Medico is
            tarea:texto;
        Begin
            Loop
                accept atencionPersona(p: IN texto) do //Recibo en mi variable local????
                    tarea:=atender(p);
                End atencionPersona;
            OR
                when(atencionPersona'count = 0) -> 
                    accept atencionEnfermera(p);
                End atencionEnfermera;
            ELSE
                SELECT
                    Escritorio.revisarNotas(tarea);
                ELSE
                    NULL;
                End SELECT;
            End Loop;
        End Medico;


        Task Body Escritorio is
            trabajos: cola
        Begin
            Loop
                SELECT
                    accept dejarNota(n) do 
                        c.push(n);
                End dejarNota;
                OR
                    when(not c.isEmpty()) ->
                        accept revisar(n: IN OUT texto) do
                            c.pop(n);
                    End revisar;
                End SELECT;
            End Loop;
        End Escritorio;
    Begin
        NULL;
    End ejercicio4;




//Escritorio actua como coordinador, lo necesitaré, cuando tenga que recibir peticiones mientras tengo que hacer otra cosa (el médico)




### 5)


    Procedure ejercicio5 is 

    Task Servidor;
        Entry Pedido(p: IN texto, hayError: OUT texto);


    Task type Usuario;

        arrUsuarios: array(1..U) of Usuario;


    Task Body Usuario is
        documento: texto;
        hayError:boolean;
    Begin
        hayError:true;
        documento:= //Trabajar();
        while(hayError) Loop
            SELECT 
                Servidor.Pedido(documento,hayError)
                if(hayError) then
                    documento:= //Trabajar();
            OR DELAY 120
            DELAY 60
            End SELECT;
        End Loop;
    End Usuario;


    Task Body Servidor is
    Begin
        Loop
            accept Pedido(documento: IN texto; hayError: OUT boolean) do 
                hayError:= Analizar(documento);
            End Pedido;
        End Loop;
    End Servidor;

    Begin
        NULL;
    End ejercicio5;


### 5)


    Procedure ejercicio5 is

    Task Servidor;
        Entry Pedido(documento: IN texto; hayError: OUT boolean);
    End Servidor;

    Task Type Usuario;

    arrUsuarios: array(1..U) of Usuario;
    
    Task Body Usuario is
        hayError:boolean;
        documento:texto;
    Begin
        hayError:=true;
        documento:= //Trabajar();
        while(hayError) Loop
            SELECT
                Servidor.Pedido(documento,hayError);
                IF(hayError) then
                    documento = //Trabajar();
                End IF;
            OR DELAY 120
            DELAY 60
            End SELECT;
        End Loop;
    End Usuario;

    Task Body Servidor is
    Begin
        Loop
            accept Pedido(documento: IN texto; hayError: OUT boolean) do 
                hayError:=Analizar(documento);
            End Pedido;
        End Loop;
    End Servidor;


    Begin
        NULL;
    End ejercicio5;

        
### 6)


    Procedure ejercicio6 IS

        Task Type Persona;
            arrPersona: array(1..20) of Persona;
        End Persona;

        Task Type Administrador IS
            Entry calcularGanador(idEquipo: IN integer; monto: IN integer);
            Entry identificarGanador(ganador: OUT integer);
        End Administrador;


        Task Type Equipo IS
            Entry recibirID(id: IN integer);
            Entry Llegada;
            Entry Comenzar;
            Entry SumarMonedas(monto: IN integer);
        End Equipo;

        vecEquipos(1..5) of Equipo;

        Task Body Equipo IS
            total: integer := 0;
            idEquipo: integer;
            i: integer;
        Begin
            Accept recibirID(id: IN integer) do
                idEquipo:= id;
            End recibirID;

            FOR i IN 1..4 Loop          //Espero que lleguen 4 integrantes
                Accept Llegada;
            End Loop;

            FOR i IN 1..4 Loop          //Dejo comenzar a los 4 integrantes
                Accept Comenzar;
            End Loop;

            FOR i IN 1..4 Loop
                Accept sumarMonedas(monto: IN integer) do  
                    montoTotal := montoTotal +  monto;
                End sumarMonedas;
            End Loop;

            Administrador.calcularGanador(idEquipo,montoTotal);
        End Equipo;

        Task Body Administrador IS
            maximo: integer := -1;
            maxEquipo: integer;
        Begin   
            FOR i IN 1..5 Loop
                Accept calcularGanador(idEquipo: IN integer; monto: IN integer) do 
                    IF(monto > maximo) then
                        maximo := monto;
                        maxEquipo := idEquipo;
                    End IF;
                End calcularGanador;
            End Loop;

            FOR i IN 1..20 Loop
                Accept identificarGanador(ganador: OUT integer) do
                    ganador := maxEquipo;
                End identificarGanador;
            End Loop;
        End Administrador;
    

        Task Body Persona IS
            equipo: integer;
            monto: integer := 0;
            ganador: integer;
        Begin
            equipo := ObtenerEquipo();
            Equipo(equipo).Llegada;
            Equipo(equipo).Comenzar;
            
            FOR i IN 1..15 Loop             // Va a agarrar 15 monedas
                monto := monto + //Moneda();
            End Loop;

            Equipo(equipo).sumarMonedas(monto);
            Administrador.identificarGanador(ganador);
        End Persona;


    Begin
        FOR i IN 1..5 Loop
            vecEquipos(i).recibirID(i);
        End Loop;
    End ejercicio6;


### 7)


    Procedure ejercicio7 IS

    Task Admin is
        Entry Resultado(res: IN integer);
    End Admin;

    Task Type Worker is
        Entry Comenzar();
    End Worker;

    arrayWorkers: array(1..10) of Worker;

    Task Body Admin is
        total: integer := 0;
        promedio:float;
    Begin
        for accept llegue

        for i IN 1..10 Loop
            arrayWorkers(i).comenzar();
        End Loop;

        for i IN 1..10 Loop
            Accept Resultado(res: IN integer) do 
                total := total + res;
            End Resultado;
        End Loop;

        promedio := (total / 1000000);
    End Admin;

    Task Body Worker IS
        vector: array(1..100000) of integer := inicializarVector();
        suma: integer := 0;
    Begin
        admin.llegue

        admin.comenzar

        Accept comenzar();
        End Comenzar();

        FOR i IN 1..100000 Loop
            suma := suma + vector(i);
        End Loop;

        Admin.Resultado(suma);
    End Worker;

    Begin 
        NULL;
    End ejercicio7;


### 8)

    Procedure ejercicio8 IS

        Task Type Servidor IS
            Entry Identificador(id: IN integer);
        End Servidor;

        vectorServidores: array(1..8) of Servidor;

        Task Especialista IS
            Entry enviarHuella(res: OUT texto);
            Entry resultado(codigo: IN integer; valor: IN float);
            Entry fin;
        End Especialista;

        Task Body Servidor is
            codigo,idServidor: integer;
            test: texto;
            valor: float;
        Begin
            Accept Identificador(id: IN integer);
                idServidor := id;
            End Identificador;

            Loop
                Especialista.enviarHuella(test); //El servidor no debería tener el accept de enviarHuella? Si la está manda elesp
                Buscar(test,codigo,valor);
                Especialista.resultado(codigo,valor);
                Especialista.fin;
            End Loop;
        End Servidor;

        Task Body Especialista is
            huella:texto;
            maximo:float;
            idMaximo:integer;
        Begin
            Loop
                huella:=//TomarHuella();
                maximo := -1;
                FOR i IN 1..16 Loop
                    SELECT 
                        Accept enviarHuella(test: OUT texto) do
                            test:=huella;
                        End enviarHuella;
                    OR
                        Accept resultado(codigo: IN integer; valor IN float) do     
                            IF(valor > max) then
                                maximo:=valor;
                                idMaximo:=codigo;
                            End IF;
                        End resultado;
                    End SELECT;
                End Loop;
                
                FOR i IN 1..8 Loop
                    Accept Fin;
                End Loop;
            End Loop;
        End Especialista;
    
    Begin
        FOR i IN 1..8 Loop
            vectorServidores(i).Identificador(i);
        End Loop;
    End ejercicio8;

            // El servidor le avisa al especialista que está listo para recibir una señal.


### 9)

    Procedure ejercicio9 IS

        Task Type Persona IS
            Entry Identificador(id: IN integer);
            Entry LlegadaCamion;
        End Persona;
            arrayPersonas: array(1..P) of Persona;
        
        Task Type Camion IS
            arrayCamiones:array(1..3) of Camion;
        End Camion;

        Task Empresa IS
            Entry Pedido(id: IN integer);
            Entry AtenderReclamo(id: OUT integer);
        End Empresa;

        Task Body Camion IS
            idPersona:integer;
            Loop
                Empresa.AtenderReclamo(idPersona);
                arrayPersonas(idPersona).LlegadaCamion;
            End Loop;
        End Camion;

        Task Body Persona IS
            seguir: boolean := True;
            idPersona: integer;

        Begin
            Accept Identificador(id: IN integer);
                idPersona(id);
            End Identificador;

            WHILE(seguir) Loop
                Empresa.Pedido(idPersona);      //Está bien???????
                SELECT
                    Accept LlegadaCamion do
                        seguir:=false;
                    End LlegadaCamion;
                OR DELAY 900
                    NULL;
                End SELECT;
            End Loop;
        End Persona;

        Task Body Empresa IS
            idMaximo: integer;
            maximo: integer := -1;
            totalReclamos: integer := 0;
            vectorContador: array(1..P) of integer := inicializarVector();  //Inicializa en 0, vectorContador de reclamos
        Begin
            Loop
                SELECT
                    Accept Pedido(id: IN integer) do 
                        IF(vectorContador(id) != -1) THEN   // -1 significa que ya fue atendido
                            vectorContador(id) = vectorContador(id) + 1;
                            totalReclamos += 1;
                        End IF;
                    End Pedido;
                    //Actualizo el maximo
                    FOR i IN 1..P Loop
                        IF(vectorContador(i) > maximo) THEN
                            maximo := vectorContador(i);
                            idMaximo:= i;
                        End IF;

                  OR WHEN (totalReclamos > 0) // Si me llego un pedido del camion y hay reclamos pendientes
                    Accept AtenderReclamo(id: OUT integer) do 
                        id:= idMaximo;  //Le digo al camion a donde ir

                        totalReclamos := totalReclamos - vectorContador(idMaximo); //Decremento los reclamos de la persona atendida del total

                        vectorContador(idMaximo) := -1; //Marco que la persona ya fue atendida
                        
                        idMaximo := -1;     //Reseteo el maximo
                        maximo:= -1;        //Iría esto también?????

                    End AtenderReclamo;
                End SELECT;
            End Empresa;

            Begin 
                FOR i IN 1..P Loop
                    arrayPersonas(i).Identificador(i);
                End Loop;
            End ejercicio9;












