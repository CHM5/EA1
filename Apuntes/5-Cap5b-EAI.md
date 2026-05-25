                                                    V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




         A partir de dicho circuito surge que la resistencia de entrada corresponde a la de un emisor común, es decir:

          Vbe
   Ri = -------       (II.14’.) con lo que para esta configuración:            Ri = hie          (II.31.)   cuyo valor es   Ri = 10 KOhm
          Ib

Además, en esta etapa emisor común del amplificador, considerando que RBT = R2 //R3 = 20,76 KOhm


         Vbe                                                                                             10 . 20,76 . 103
 RiA = -------      (II.17’.), por (II.18.) en este caso:        RiA = hie // RBT                RiA = ----------------------- = 6,75 KOhm
         Ii                                                                                                10 + 20,76

         Con este tipo de fuente de excitación la resistencia de entrada del sistema amplificador resulta ser:

         Vbe                                                                                                  6,75 . 1 . 103
 Ris = -------    (II.32.), y en este caso: Ris = RiA //Rs = hie // RBT//Rs               (II.33.)     Ris = -------------------- = 870 Ohm
          Is                                                                                                      6,75 + 1

en cambio la resistencia de salida se encuentra dispuesta por la etapa de base común, o sea:

                                               I         hoe                                  1
                                      hob = ------ = -----------        o bien              ----- = ro . (hfe + 1)      (II.54)
                                              V       hfe + 1                               hob
cuyo valor es:
                   ro = 80 KOhm               y        Ro = (1/hob ) = 80 . 390 . 103 = 31 MOhm

como vemos muy grande, con lo que:

                                   RoA = Ro//RC2 = RC2 = 3,8 KOhm                 -       Ros = RoA//RL = Rd = 2,16 KOhm

         Finalmente la ganancia de corriente o la de tensión resultan:

        Io                RC2                    ro                               3,8                80
 AI = ------- = hfb . -------------- . ----------------------- . hfe . = 1 . ---------------- . ---------------- . 390 = 166,2
        Ib             RC2 + RL         (RC1 + hib ) + ro                     3,8 + 5          1,025 + 80

                      Io                                         RBT                                                   20,76
en tanto que: AIA = -------        (II.36.)       AIA = AI . --------------       (II.37.)          AIA = 166,2 . ------------------ = 142,2
                      Ii                                       RBT + Ri                                            20,76 + 3,5

y la ganancia de corriente del sistema será:

                      Io                                           Rs                                                      1
en tanto que: AIs = -------       (II.38.)        AIs = AIA . --------------          (II.39.)        AIs =    142,2 . ---------- = 35,5
                      Is                                        Rs + RiA                                                1+ 3

                                                                    182
                                               V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional



                                     3,8 . 5 . 103
En este circuito: Rd = RC2 // RL = -------------------- = 2,16 KOhm   y dado el valor de (1/hob ) , se verifica que Rd’ = Rd
                                      3,8 + 5

         La ganancia de tensión de la etapa amplificadora es:

                           Vo         - Io . RL               RL                      5
                    AVA = ------- = -------------- = - AI . -------- = - 166,2   . -------- = -83,1
                           Vbe         Ib . hie               hie                    10

V.5.3.- La configuración Cascode como etapa de desplazamiento de nivel de C.C.:

         En los sistemas amplificadores de acoplamiento directo cuando los mismos se encuentran constituidos por
una cascada de etapas es común que a la par de la señal se amplifiquen también las componentes de C.C. que definen
la polarización de los elementos activos utilizados, y puede darse el caso que dichos niveles de C.C. en algún punto
de la cascada pueden llegar a ser inconvenientes para un funcionamiento lineal.

          Para producir una modificación en tales niveles de C.C. se hace preciso incorporar algún sistema apropiado.
En el desarrollo del Capítulo IV, particularmente en la resolución del problema de proyecto de un sistema
amplificador sin acoplamiento capacitivo, tratado en párrafo IV.5.2. se planteó la solución ante el requerimiento de
obtener un punto de conexión de la carga con nivel de C.C. nulo. La solución adoptada allí, ya se anticipaba era un
tanto elemental y como pudo comprobarse, introdujo una serie de cambios en el comportamiento dinámico del
circuito, que fueron denotados como inconvenientes.

        Otra alternativa que podría implementarse para desplazar el nivel de C.C. en base a la configuración
Cascode, se presenta en la figura V.25.

         Si se requiere que el punto de conexión de la carga R, es decir el colector de T disponga de nivel de C.C.
nulo, se deben considerar las siguientes condiciones de trabajo estático:

                   R2                    56
VB3T = - VEE . ------------- = - 12 . -------------- = - 7,6 V              VE3T = VB3T - VBE3 = -7,6 - 0,6 = -8,2 V
                R1 + R2               56 + 33


                                     VE3T - (-VEE )        -8,2 + 12
                             ICQ3 = ------------------- = ---------------- = 1 mA = ICQ2
                                            RE              3,9 . 103


         Para que     VC3T = 0 V        debe hacerse:


                             VCEQ3 = VC3T - VE3T = 0 + 8,2 V = 8,2 V

                             VCEQ2 = VCC - ICQ3 . RC3 - VC3T = 12 - 10-3 . 8,2 . 103 - 0 = 3,8 V

y para tal fin:

                             VE2T = ICQ3 . RC3 = 10-3 . 8,2 . 103 = 8,2 V




                                                             183
                                            V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




                           VB2T = VE2T - VBE2 = 8,2 + 0,6 V = 8,8 V

                                  VCC - VB2T             12 - 8,8                               ICQ1
y en consecuencia:         ICQ3 = ------------------- = ---------------- = 1 mA    e    IB1 = --------
                                         RC1              3,3 . 103                              hFE1

debiéndose disponer el resistor Rb en el circuito de base de T1 de modo de imponer dicho valor de corriente de base
de T1.

        La figura V.26. presenta el circuito equivalente dinámico de esta configuración cascode y del mismo se
puede obtener que si Rb es del orden de (1/hob3 ) en el mismo se cumple que:

                                          hfe2
                           hfe2 . Ro3 = --------- >> ( hie2 + 8200 . hfe2 )
                                          hob3

con lo que la ganancia de tensión de la etapa resulta:
                                                                 vL
                                                         AV = -------- = 1
                                                                vc1

                Luego comprobamos que la configuración cascode nos permite desplazar la tensión continua desde
el valor VC1T = 8,8 V a una tensión VC3T = 0 V sin pérdida apreciable de ganancia.


V.6.- ESTUDIO DE LA SEGUNDA ETAPA DEL AMPLIFICADOR OPERACIONAL 741

        En la figura V.27. se ilustra el circuito correspondiente a la segunda etapa de este amplificador operacional,
habiéndose agregado asimismo la parte de salida ya que se comporta como carga de esta segunda etapa. Desde el
punto de vista estático y como ya se vio en el estudio de la primera etapa, para la misma tensión de alimentación se
tiene:

                                                         184
                                              V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

                                            VCC + VEE - 2 . VBEu               30 - 1,2
                            ICQ11 = ICQ12 = -------------------------------- = -------------- = 0,739 mA
                                                       R5                     39 . 103

como se ve ahora, el transistor T12 en conjunto con el transistor T13 forman una nueva fuente de corriente, tipo
espejo, de modo que la corriente de emisor de T13 se ve obligada a seguir a la de T12 por lo que:

                                               IEQ13 = ICQ12 = 0,739 mA

         Este transistor T13 es un transistor multicolector, en el cual, la superficie semiconductora del colector se
subdivide en dos partes de modo que las tres cuartas partes se unen al colector denominado “A”, mientras que el área
restante se conecta como colector “B”. Al respecto es de destacar que la corriente total de emisor entonces se
subdivide en dos corrientes de colector, la correspondiente al terminal A ( ICQ13A ) y la correspondiente al terminal
“B” ( ICQ13B ) en forma proporcional al área de semiconductor a la que se encuentre conectado cada terminal de
colector y en consecuencia:
                              3                                                             1
                  ICQ13A = ------ . IEQ13 = 554 µA                              ICQ13B = ------ . IEQ13 = 185 µA
                              4                                                             4

           Considerando despreciable a la corriente de base de T23, por conexión directa de colectores de T13A y T17,
resulta:

  ICQ17 = ICQ13A = 554 µA       y en consecuencia         VR9 = VBEu17 + ICQ17 . R8 = 0,6 + 0,554 .10-3 . 100 = 0,65 V

         VR9         0,65 V                                 ICQ17
IR9 = --------- = -------------- = 13 µA   mientras que     IB17 = ---------- = 2 µA    y    ICQ16 = IR9 + IB17 = 15 µA
         R9         50 . 103                                         hfe17

         En lo que respecta a las tensiones, por una parte la tensión base-tierra de T16 es coincidente con la de la
unión de los colectores de T4 y T6 de la primera etapa, o sea que era el dato que faltaba para completar la
verificación estática de la primera etapa.

-VBT16 = VEE - VR9 - VBEu16 = 15 -0,65 - 0,6 = 13,75 V por lo que despreciando VR2 : VCEQ6 = VR9 + VBEu16 = 1,25 V

con lo que:                                 VCEQ4 = VBT16 + VBEu2 = -13,75 + 0,6 = -13,15 V

Por otro lado, en esta segunda etapa:
                                           VCEQ16 = VCC - (-VEE + VR9 ) = 15 - (-15 + 0,65) = 29,35 V

y aceptando que el potencial absoluto del terminal de salida del amplificador operacional es nulo así como que las
caídas en las pequeños resistores R6 y R7 son despreciables:

                                              VCT17 = - VEBu20 - VEBu23 = -1,2 V        y despreciando VR8

                                                  VCEQ17 = VCT17 + VEE = -1,2 + 15 = 13,8 V

                                                 VCEQ13A = VCT17 - VCC = -1,2 - 15 = - 16,2 V

          En relación con el comportamiento dinámico de esta segunda etapa, se desea hallar el circuito equivalente,
en base al parámetro transconductancia que se observa en la figura V.28. y en primer lugar, del mismo verificaremos
la resistencia de entrada Ri2, cuyo valor fue estimado para el estudio de la primera etapa en 5,5 MOhm. Para tal fin
consideramos:

                             hfe17                         240
Ri17 = hi17 + hfe17 . R8 = -------- + hfe17 . R8 = ----------------------- + 240 . 100 = 12,2 . 103 + 24 . 103 = 36,2 KOhm
                            gm17                     40 . 490 . 10-6


                                                             185
                                             V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




                                              Ri17 . R9          36,2 . 50 . 103
                                     Rd16   = --------------- = ----------------------- = 21 KOhm
                                              Ri17 + R9             36,2 + 50
y nuevamente:
                                   hfe16                         240
Ri2 = Ri16 = hi16 +hfe16 . Rd16 = ------ + hfe16 . Rd16 = ----------------- +240 . 21.103 = 0,4 . 106 +5,04.106 = 5,4 MOhm
                                   gm16                    40 . 15 . 10-6

valor este último que se compatibiliza con el estimado para el análisis precedente.

        En segundo lugar, el parámetro Gm2 corresponde a una configuración “Re sin puentear” por lo que de
acuerdo con la expresión (V.13.)

              1                     gm17                 40 . 554 . 10-6                22,16 . 10-3
Gm2 = -------------------- = --------------------- = ------------------------------- = ---------------------- = 6,9 mA/V
       (1/gm17) + R8         1 + gm17 . R8           1 + 40 . 554 . 10-6 . 102        1 + 2,216

en tanto que la resistencia de salida de dicho modelo se halla constituida por la asociación paralelo de la resistencia
de salida de T13A (emisor común) es decir “ro13A” y la correspondiente de salida de T17 (Re sin puentear), por lo que:
                                          1                        1
                           ro13A = ----------------- = ------------------------------ = 90,2 KOhm
                                     ηP . gm13A         5 . 10-4 . 40 . 554 . 10-6

                                                      hfe17 . R8
                            Ro17 = ro17 . ( 1 + ----------------------- )        con       RT = R9 // Ro16
                                                  R8 + hie17 + RT



                                                            186
                                           V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




y en donde:

                     Ro1                 1                 6,5 . 106
   R016 = hib16 + ----------- = --------------------- + ---------------- = 1,67 . 103 + 27,08 . 103 = 28,75 KOhm
                     hfe16        40 . 15 . 10-6              240

                                  R9 . Ro16          50 . 28,75 . 103
                          RT = ----------------- = ------------------------ = 18,3 KOhm
                                 R9 + Ro16             50 + 28,75

                                       1                       1
                          ro17 = ---------------- = ------------------------------ = 225 KOhm
                                  ηN . gm17          2 . 10-4 . 40 . 554 . 10-6

                                                          240 . 102
                                           3
                          Ro17 = 225 . 10 . [ 1 + -------------------------------- ] = 415 KOhm
                                                 (0,1 + 12,2 + 18,3) . 103
finalmente:
                                  ro13A . Ro17         90,2 . 415 . 103
                          Ro2 = ----------------- = ------------------------ = 74 KOhm
                                 ro13A + Ro17             90,2 + 415

         Tal como se puede apreciar en el circuito de la figura V.27., la tercera etapa o etapa de salida de este
amplificador operacional, se halla constituida por el transistor T23 operando en una configuración de seguidor por
emisor, cargada a su vez por una etapa de gran señal del tipo simétrica y de clase B práctica (que se estudia en el
Capítulo XI) y desde el punto de vista dinámico también se configura como colector común de modo tal que es de
esperar que su resistencia de entrada (Ri23 ) sea de valor mucho mayor que el valor de la resistencia de salida de la
segunda etapa recién verificada. En consecuencia la resistencia de carga dinámica de la segunda etapa es unicamente
su propia resistencia de salida Ro2 .

        De este modo la ganancia de tensión de esta segunda etapa puede determinarse a partir del circuito
equivalente de la figura V.28., determinando:

               Vo2       V’i2                    hfe16 . Rd16                       5,04
        AV2 = ------ . ------- = - Gm2 . Ro2 . ------------------ = - 6,62 . 74 . ------------ = -454 = 53,14 dB
               V’i2      Vi2                          Ri2                           5,44

         Considerando que la tercera etapa contribuye con una ganancia seguidora cercana a la unidad, que al
tenerse una cascada de dos etapas la ganancia del conjunto resulta ser el producto (o la suma en dB) de las ganancias


                                                         187
                                               V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

de cada etapa en forma individual, la ganancia de tensión del amplificador operacional o Ganancia en Lazo Abierto,
sin considerar la fase ya que cada terminal de entrada tiene definida su característica en tal sentido, resulta ser:

                            AOL = AVd . AV2 = 570 . 454 = 258.780 (108,2 dB)

que al compararse con los valores típicos especificados por los fabricantes de 200 V/mV ( ó 200.000 ó 106 dB)
arroja una diferencia que podemos atribuir, además de la dispersión y el factor de seguridad en la especificación, a
las estimaciones de los valores de los parámetros semiconductores que hemos adoptado al no disponerse de los
correspondientes a los parámetros híbridos de los transistores que conforman dicho amplificador operacional.

V.7.- CONSIDERACIONES SOBRE LA TERCERA ETAPA DEL AMP. OPER. 741 - PROTECCIONES:

         Si bien la etapa final del amplificador operacional 741 se estudia con detalle en el Capítulo X del presente
trabajo, en donde se justifica su topología, realizaremos ahora algunas consideraciones respecto a sus características
de funcionamiento.

        En lo que respecta a la parte estática, según lo analizado precedentemente, para la tensión de alimentación
de VCC = VEE = 15 V la corriente en el terminal B de emisor de T13 resultó ser:

                                                  ICQ13B = 185 µA

ahora considerando IB19 despreciable, la corriente en el emisor o en el colector del transistor T18 cuya juntura base-
colector se encuentra cortocircuitada, es:

                                              VBEu19         0,6 V
                                      ICQ18 = --------- = ------------- = 15 µA
                                                R10         40 . 103

       El transistor T15 normalmente se encuentra cortado. Su función de protección la describiremos más tarde.
Suponiendo nuevamente que la corriente de base de T14 es despreciable:

                            ICQ19 = ICQ13B - ICQ18 = 185 µA - 15 µA = 170 µA

          Planteando la ecuación de malla alrededor de las uniones base-emisor de los transistores T19 , T18 , T14 y
T20 se tiene:

                                      VBEu19 + VBEu18 - VBEu14 - VEBu20 = 0

por lo que expresando las mismas a partir de la ecuación exponencial del diodo y llamando Io a la pequeña corriente
de polarización de los transistores T14 y T20 de salida:

                                     ICQ18             ICQ19              Io               Io
                            VT . ln ------- + VT . ln ------- = VT . ln ------- + VT . ln -------
                                      IS18              IS19            IS14              IS20

simplificando y por propiedad de logaritmos:

              ICq18 . ICQ19              Io2                                                         (IS14 . IS20)1/2
                                                                                             1/2
            -------------------- = -----------------    por lo que:      Io = (ICQ18 . ICQ19) . -----------------------
                IS18 . IS19         IS14 . IS20                                              (IS18 . IS19 )1/2

tomando nuevamente valores sugeridos en las notas de aplicación (ver GRAY - MEYER):

            IS18 = IS19 = 2 . 10-15 A             -     IS14 = 8 . 10-15 A         e         IS20 = 4 . 10-15 A

resulta:


                                                            188
                                                V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

                                                              8 . 10-15 . 4 . 10-15
                                    -6         -6 1/2
                   Io = (15 . 10 . 170 . 10 )           . ( ------------------------- )1/2 = ( 2550 . 10-12 . 8 )1/2 = 143 µA
                                                               2 . 10-15 . 2 . 10-15

que es la pequeña corriente de polarización para la etapa de gran señal o de salida del operacional, cuyos
transistores, tal como veremos oportunamente, funcionan en un Clase B práctico o Clase AB a fin de conferir a la
etapa un adecuado Rendimiento de Conversión de Potencia (η ), una reducida Distorsión Armónica (D) , reduciendo
o anulando la Distorsión de Cruce.

         Atento a ello las corrientes de base de los transistores T14 y T20 resultarán despreciables con lo que la de
emisor de T23 vuelve a ser ICQ23 = ICQ13B = 185 µA, por lo que dada su configuración colector común, presentará
una resistencia de salida de valor:

                                                 Ro2               1              83,3 . 103
                                Ro23 = hib23 + -------- = --------------------- + --------------- = 1800 Ohm
                                                hfe23       40 . 185 . 10-6            50

                                                                                       1                       1
Por otra parte la resistencia de salida de colector B de T13 resulta: ro13B = --------------- = ----------------- =270 KOhm
                                                                                ηPNP . gm13B 5.40.185.10-10

y debido al circuito compuesto por los transistores T18 y T19 , entre las bases de los transistores de salida T14 y T20 se
tiene una resistencia equivalente que resulta:

               R10 . hie19                                1                                            240
RBB = hib18 + ---------------     con    hib18 = ----------------- = 1667 Ohm       y   hie19 = ------------------ = 35,3 KOhm
              R10 + hie19                        40 . 15 . 10-6                                   40 . 170 . 10-6

en consecuencia:                                         40 . 35,3 . 103
                                          RBB = 1667 + --------------------- = 20,42 KOhm
                                                          40 + 35,3

         Cuando conduce T14 la resistencia equivalente conectada entre su terminal de base y tierra, que llamaremos
RBT14 resulta ser:

                                RBT14 = ( Ro23 + RBB ) // ro13B = ( 1800 + 20420 ) // 270000 = 20,5 KOhm

con lo que la resistencia de salida del amplificador operacional 741 durante el período en que conduce T14 es:

                            RBT14                  1                 20,5 . 103
         Ro = R6 + hib14 + --------- = 27 + --------------------- + -------------- = 27 + 175 + 85 = 287 Ohm
                             hfe14           40 . 143 . 10-6          240

en cambio cuando conduce T20 se tiene:

                                RBT20 = Ro23 // (RBB + ro13B ) = 1800 // ( 20420 + 270000 ) = 1,79 KOhm

y en este período, la resistencia de salida del amplificador operacional es:

                            RBT20                  1                 1,79 . 103
         Ro = R7 + hib20 + --------- = 22 + --------------------- + -------------- = 22 + 175 + 35 = 232 Ohm
                             hfe20           40 . 143 . 10-6          50

en tanto que la especificación de los fabricantes se refieren a un valor típico de 75 Ohm.

        Tal como ya se adelantó los transistores T15 y T23 en condiciones normales de operación funcionan al corte.
Para una operación normal el fabricante indica que la resistencia de carga mínima es de 2 KOhm. Ambos transistores

                                                                 189
                                           V - Mulltietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

conforman circuitos de protección contra corto circuito en la carga ya que si por alguna razón la corriente en la
carga o en el terminal de salida del amplificador operacional aumenta, la corriente de salida por T14 aumentaría hasta
alcanzar un valor tal que la diferencia de potencial en extremos de R6 supere el valor de la tensión de umbral base-
emisor del transistor T15, en cuyo caso éste pasa a conducción limitando la corriente de base y por lo tanto la de
colector o de salida de T14:

                                     VBEu15          0,6 á 0,7 V
                          Ilímite = ----------- = ------------------ = 22 á 26 mA = IC14max
                                        R6             27 Ohm

       De igual forma, la protección del par D’Arlington T16 /T17 se cumple a través de T22 , ya que siguiendo un
razonamiento similar a lo dicho para T15 , la corriente limite de T17 será:

                                     VBEu22          0,6 á 0,7 V
                          Ilímite = ----------- = ------------------ = 6 á 7 mA = IC17max
                                        R8             100 Ohm

         Entonces si por alguna causa la corriente en emisor de T17 sobrepasa dicho límite, el transistor T22 sale del
corte limitando la corriente de base de T16 y por lo tanto la de colector de T17 .

V.8.- EJEMPLO DE UN AMPLIFICADOR OPERACIONAL BIFET:

        Como ejemplo de la combinación de las técnicas bipolar y efecto de campo presentamos a continuación el
diagrama esquemático el amplificador operacional tipo TL082:




                                                               Fig. V.29.

        Es posible realizar un ejercicio de verificación considerando VCC = +/- 15 Volt y suponiendo que los Jfets
poseen IDSS = 5 mA y Vp = -2 Volt con el objeto de determinar la ganancia diferencial de la primera etapa, la
ganancia de la segunda etapa operando con los mismos datos bipolares que se han utilizado en los análisis
precedentes.



                                                         190
