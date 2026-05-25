                                      IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

resistencias de emisor Re y tal como la expresión (IV.23.) lo indica, debe esperarse una reducción del Rechazo al Modo
Común toda vez que las mismas se utilicen.

         Por último verificaremos que las resistencias Re también modifican los niveles de resistencia de entrada:

                  Rid = 2 . ( hie1-2 + hfe1-2 . Re ) = 2 . (3,5 . 103 + 104 ) = 27 KOhm         (IV.24.)

         Ric = hie1-2 + hfe1-2 . (Re + 2 . Ro3 ) = 3,5 . 103 + 100 . (100 + 2 . 473 103 ) = varios Mohm              (IV.25.)

con la aclaración de que en este caso, dado los valores resultantes esta resistencia de salida quedaría limitada por la
presencia de las resistencias rµ que en los modelos del transistor bipolar no se han considerado por simplificación.

IV.3.4.- Máxima Excitación de Modo Común:

          Esta característica suele ser una especificación bastante frecuente en la mayoría de los circuitos integrados
lineales. Para su interpretación consideraremos el caso de un amplificador diferencial polarizado por una fuente de
polarización activa tal como se estudiara en el ejemplo anterior. En su funcionamiento normal, dada la característica de
amplificador de C.C., suele presentarse el caso en que sobre una de las bases de la etapa diferencial se encuentre aplicada
una tensión continua de polaridad positiva respecto de masa. En tal caso dicha tensión debe ser considerada como una
excitación de modo común y la situación puede representarse como lo indica la figura IV.19.




          Para que, en este caso los transistores NPN ya sea T1 como T2 , no incursionen en la zona de saturación es preciso
que el valor máximo de la tensión continua positiva aplicada en su base no alcance el nivel de tensión VCT que dispone el
circuito de polarización del par diferencial. Por lo tanto la máxima excitación de Modo Común de polaridad Positiva se
hallará limitada por:
                                                         VM+ < VCT1-2       (IV.26.)

          Por otro lado, para el caso en que la polaridad de dicha tensión continua aplicada entre alguna base del par
diferencial y masa sea negativa, situación que se representa en la figura IV.20., deberá tomarse la precaución de que el
transistor que desempeñe las funciones de fuente de corriente activa, en el ejemplo citado llamado T3 , opere fuera de su

                                                            121
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

zona de saturación de modo que su resistencia de salida (1/hoe3 ) no se minimice por efecto de una incursión en dicha zona
inconveniente. Es decir que T3 siempre deberá mantener:

                                                         VCT3 > VBT3

y dado que en el circuito considerado ante la presencia de tal excitación, en la malla de entrada de T1 o de T2 se tiene:

                  VCT3 + VBEu1-2 + VM- = 0             por lo que en el límite       VBT3 < - VM- - VBEu1-2
y en consecuencia:
                                                  VM- < (-VBT3 - VBEu1-2 )         (IV.27.)

         En el ejemplo anterior los valores numéricos que correspondería especificar para este Máximo Modo Común de
Entrada serían:
                                     VM+ < 6,7 V        y       VM- < ( 5 - 0,6) = 4,4 V

          Debe apreciarse que las expresiones (IV.26.) y (IV.27.) se han obtenido a partir del estudio de un circuito
conformado por transistores NPN. De tratarse de transistores PNP el cambio consistirá en intercambiar los resultados
numéricos obtenidos y lo que para los NPN corresponde al máximo pico positivo en los PNP corresponderá al máximo pico
negativo y viceversa.
IV.3.5.- Circuito Amplificador Diferencial con fuente de corriente compensada:




        El problema consiste ahora en analizar el comportamiento del circuito amplificador diferencial que responde al
esquema circuital mas arriba indicado. Cabe aclarar que dicha topologia es comercialmente conocida como un producto de
RCA y se la identifica como CA3000.

         En nuestro caso tomaremos para un ejemplo numérico, los siguientes valores de los componentes de circuito:

RC1 = RC2 = 12 KOhm - VCC = VEE = 6 Volt - R1 = R2 = 8,2 Kohm - RE3 = 5,6 KOhm - RE4 = RE5 = 22 KOhm

T1 .......T5 : hFE = hfe = 100 - VEARLY = 100 Volt - Re = 50 Ohm - RL = 150 KOhm .


                                                             122
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

         Comenzaremos con la resolución de la polarización. Para tal fin, en el circuito de la derecha se ha reproducido la
fuente de corriente de polarización que como puede comprobarse se encuentra estabilizada con resistencia en el emisor y
divisor de polarización en base y además posee incorporada la técnica de compensación térmica de las variaciones de la
tensión de umbral de la juntura B-E mediante la conexión de sendos diodos (D1 y D2 ) en serie dentro de malla de
polarización de la unión B-E del transistor T3 .

         En consecuencia para una buena estabilización, la corriente I >> IB3 y en consecuencia:

                                               VEE - 2 Vu            6 - 1,2
                                        I = ------------------- = --------------- = 0,29 mA
                                                R1 + R2              16400

                                                     VEE . R2          2 .Vu . R2        2 .Vu . (R1 + R2)
         VR2 = I . R2     por lo que   VR2 + 2 Vu = --------------- - --------------- + ------------------------
                                                     (R1 + R2)         (R1 + R2)             (R1 + R2)

Así la segunda Ley de Kirchoff en la malla de entrada resulta:
                                                                        VR2 + 2 Vu - VBEu
         VR2 + 2 Vu - VBEu - ICQ3 . RE3 = 0 luego         -     ICQ3 = ---------------------------
                                                                                  RE3

                                                VEE . R2          2 .Vu . R1
En esta ultima ecuación    VR2 + 2 Vu - VBEu = --------------- + --------------- - VBEu
                                                 (R1 + R2)        (R1 + R2)

se puede observar el mecanismo de compensación térmica apropiado para el caso de semiconductores de Silicio en donde
la mayor influencia se registra a través de las variaciones de la tensión VBEu . Efectivamente si como ocurre en nuestro
ejemplo numérico se cumple que R1 = R2 entonces los dos últimos términos de esta ecuación se cancelan y la corriente
de polarización de T3 queda:
                                                     VEE             6
                                          ICQ3 = ------------ = ------------ = 0,5 mA
                                                    2 . RE3      2 . 5600

que como se vé, solo depende de la fuente de alimentación y de la resistencia de emisor de dicho transistor, sin hallarse
comprometida por las variaciones de hFE ya sea térmicas o de dispersión ni de las correspondientes a la tensión de umbral
B-E (y por tratarse de silicio tampoco dependientes de las variaciones de ICBo ). Notar que al ser hFE = 100 la corriente de
base de T3 resulta ser de solo 5 µA , es decir que se cumple con la desigualdad supuesta al inicio del presente análisis   (I
= 290 µA)

         En consecuencia las corrientes de reposo de los transistores T1 y T2 , por simetría de circuitos:

                                                      ICQ3      0,5 mA
                                            ICQ1-2 = -------- = ------------ = 0,25 mA
                                                        2           2

         En cuanto a los transistores T4 y T5 , tomando como potencial de masa al de sus bases y considerando que las
corrientes de base de T1 y T2 despreciables frente a las de emisor de los primeros, las mismas se pueden calcular como:

                                                      VEE - VBEu           6 - 0,6
                                            ICQ4-5 = ----------------- = -------------- = 0,245 mA
                                                           RE4-5            22000

         En cuanto a las tensiones de reposo y ya que:

         VET1-2 = - 2 . VBEu = - 1,2 Volt       y    VCT1-2 = VCC - ICQ1-2 . RC1-2 = 6 - 0,25 12 = 3 Volt

                  VCEQ1-2 = VCT1-2 - VET1-2      = 3 - (- 1,2) = 3 + 1,2 = 4,2 Volt

                  VCEQ4-5 = VCC - VBEu       = 6 - (- 0,6) = 6 + 0,6 = 6,6 Volt

         Asimismo y despreciando las pequeñas caídas en los resistores Re la tensión de reposo de T3 resulta ser:
                                                              123
                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


                   VCEQ3 = VET1-2 - (-VEE + ICQ3 . RE3 ) = (- 1,2) – (-6 + 0,5 . 5,6) = 2 Volt

y por lo tanto suficiente para sacarlo de la zona de saturación, de modo que su resistencia de salida (1/hoe ) sea elevada.

         En cuanto a las condiciones dinámicas de funcionamiento se puede considerar el acoplamiento directo de sendas
etapas colector común, conformadas por los transistores T4 y T5 conectadas a la entrada de la etapa diferencial realizada
con T1 y T2 ambos con una pequeña resistencia de emisor y cargados en la salida por colector en forma simétrica o
diferencial.

         Así, las resistencias de entrada de los colectores comunes pero considerada en forma diferencial, es decir entre sus
dos bases es:

         Rid4-5 = 2 . hie4-5 + hfe4-5 . ( Rid1-2 //2.RE4-5)     con             Rid1-2 = 2. hie1-2 + 2 . hfe1-2 . Re

                                                                                                       hfe
En consecuencia como para todos los transistores: gm = 40 . ICQ = 10 mA/V                 y    hie = ------- = 10 KOhm
                                                                                                       gm

         Rid1-2 = 30 KOhm        -   Rid1-2 //2.RE4-5 = 17,8 KOhm          y      Rid4-5 = 1,8 MOhm

         Asimismo, dados los valores resultantes precedente, en ambas etapas C.C. se cumple ampliamente la condición
seguidora, de modo que las transferencias de tensiones de las mismas son prácticamente unitarias y la ganancia de tensión
de todo el sistema puede considerarse solo a la ganancia del diferencial cargado en forma diferencial, es decir
AVdd = 2 . AVd.

         En consecuencia dado el circuito equivalente indicado en la figura IV.18:

                vod2                     -RC2                                 -12000
         Avd = -------- = ------------------------------------------- = -------------------------- = - 40
                  vd        2 . [ hib1-2 +(RB1-2 / hfe1-2) + Re]        2 . ( 100 + 0 + 50)

y definiendo ahora, a la Ganancia de Tensión Diferencial con Salida Diferencial a:

                           vodd                  -2 . Ied1-2 . RC1-2
                   Avdd = -------- = -------------------------------------------------- = 2 . Avd = - 80          (IV.22.)
                            vd       2 . Ied1-2 . [ hib1-2 +(RB1-2 / hfe1-2) + Re]

          En cuanto al rechazo al modo común, dada la carga conectada entre los dos colectores, si el circuito diferencial
posee ambas ramas perfectamente simétricas, la salidas por ambos colectores debido al modo común es exactamente la
misma de forma tal que la diferencia de potencial de salida, sobre la carga para este modo resultaría nula. Si tal simetría no
resultara perfecta, el modo común remanente sería rechazado en forma proporcional a la resistencia de salida de la fuente
de corriente de polarización, es decir:
                                                                   RE3
                              Ro3 = hoe3-1 . (1 + hfe3 . ----------------------- ) con RB3 = R1 // R2 = 4,1 KOhm , así
                                                         RE3 + RB3 + hie3

                                                            5,6
                   Ro3 = 200 . 103 . ( 1 + 100 . ----------------------- ) = 200000 . 382 = 76,4 MOhm
                                                    5,6 + 4,1 + 5

y en consecuencia:

                                                   Ro3                         76,4 . 106
                     C.M.R.R. = ρ = ------------------------------------ = ----------------------- = 5,1 . 105
                                      hib1-2 + (RB1-2 /hfe1-2 ) + Re        100 + 0 + 50

IV.4.- FUENTES DE CORRIENTE ACTIVAS:

        La anterior exposición acerca del funcionamiento de los amplificadores diferenciales, en su configuración básica,
así como los resultados obtenidos en los ejemplos considerados precedentemente nos permiten aceptar la necesidad de una
                                                                124
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

fuente de corriente constante para asegurar la "constancia" de la suma de las corrientes de emisor del par de transistores de
las ramas diferenciales.

         En el desarrollo de las ecuaciones básicas se impuso esta condición mediante el empleo de la fuente ICQ3 - Ro3 y
posteriormente se demostró que resultaba necesaria, para la obtención de un buen rechazo de señales de modo común, una
fuente de corriente constante ideal que presentara precisamente una Ro3 infinita.

          Los cálculos numéricos realizados en los ejemplos antes mencionados por si solo expresan las limitaciones que en
la práctica se presentan para lograr tal objetivo, sobre todo con un circuito de polarización pasivo y hasta con fuentes de
corriente conformadas por un tercer transistor.

          Paralelamente a lo expuesto, la orientación de la especialidad, dirigida hacia el empleo y estudio de los circuitos
integrados lineales o analógicos, nos obliga a adelantar que entre las técnicas específicas que se emplean, resulta muy
frecuente la utilización de un mayor número de componentes activos en reemplazo de los pasivos que en general son más
difíciles de integrar. Asimismo recurrentemente puede observarse que la polarización de todo el circuito integrado se
extraiga o dependa de la fuente de corriente constante destinada inicialmente a polarizar al amplificador diferencial y que
en otras ocasiones, las mismas configuraciones circuitales de dichas fuentes de corriente se empleen como cargas activas de
otras partes de circuito.

        Esta circunstancia nos obliga a llevar a cabo un estudio particular de los diferentes tipos o configuraciones que se
observan más frecuentemente en los circuitos integrados lineales.

IV.4.1.- Fuente de Corriente Espejo (Mirror):

          El esquema circuital de esta fuente de corriente se representa en la figura IV.21. , en donde puede observarse la
sencillez del circuito constituido por dos transistores, uno de ellos operando como diodo. En este caso en que se emplean
transistores NPN una fuente de alimentación de polaridad positiva se conecta entre el extremo del resistor R y masa, en
cambio si se dispusiese de una fuente de polaridad negativa la misma podría ser utilizada en reemplazo de la anterior,
conectándola entre la unión de los emisores y masa.

          El punto (A) de colector del transistor T2 lo interpretamos como el punto de utilización de la fuente, vale decir
que los circuitos a polarizar por ejemplo, se deberán conectar a dicho punto (A). El principio de funcionamiento requiere
una exacta simetría entre ambos transistores característica que hace a este esquema específicamente apropiado a incorporar
en los circuitos integrados.

         Dada la polaridad de la fuente de alimentación ambos transistores disponen sus uniones base-emisor polarizadas
en forma directa por lo que es apropiado admitir que en el circuito se establezcan las corrientes y tensiones cuyos sentidos
de referencia se han marcado en la misma figura. Entonces la corriente por el resistor R se encuentra vinculada con la de
colector de T1 y las dos corrientes de base IB1 e IB2 según la ecuación de la primera Ley de Kirchoff aplicada al nodo
unión de ambas bases, es decir:
                                                       IR = IC1 + IB1 + IB2           (IV.28.)

        La característica topológica de este arreglo es que ambas uniones base-emisor, al ser espejo una de la otra,
comparten la misma tensión de polarización VBE1 = VBE2 por lo que dada la simetría de transistores en ambas ramas se
tendrá:
                                   IB1 = IB2      -     hFE1 = hFE2    -     IC1 = IC2       (IV.29.)

         Por otra parte, al considerar la 2da. Ley de Kirchoff en la malla constituida por el transistor T1 :

                                                                                            VCC - VBEu1
                            VCC - IR . R - VBEu1 = 0               por lo que:        IR = ------------------   (IV.30.)
                                                                                                  R




                                                             125
