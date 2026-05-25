                                                                 III - Transistores Unipolares - Polarización y Bajo Nivel

calcularemos los restantes componentes del circuito de modo que se opere con una corriente de reposo IDQ = 5 mA, es
decir en modo de vaciamiento. Para tal fin y con el objeto de introducir la característica del MOSFET consideramos aplicar
la ecuación (III.8.) despejando de ella la tensión VGS
                                                                         IDQ
                                                 VGSQ = VP . [ 1 - ( -------- )1/2 ]    (III.16.)
                                                                         IDSS
reemplazando los valores numéricos se tendrá:
                                                                         5
                                                 VGSQ = -4 . [ 1 - ( ------- )1/2 ] = -1,2 V
                                                                        10
         Luego, a partir de la ecuación (III.15.), la resistencia de autopolarización resulta:

                                                    VGSQ             -1,2
                                              R = ----------- = ------------------ = 0,24 . 103 Ohm
                                                     -IDQ          -5 . 10-3

          Seleccionamos el valor comercial más cercano, es decir: R = 220 Ohm. Y como en todo proyecto es preciso
realizar ahora la correspondiente verificación, cos     Se verifica que el resultado podrá ubicarse entre un valor IDQMAX y
otro IDQmin , es decir que habrá una indeterminación ∆IDQ . Dicha indeterminación es tan importante como la oportunamente
estudiada para el caso de los bipolares y podrá producir similares efectos negativos, tal como los observados en aquella
oportunidad (distorsión de la señal).

         Si mas tarde consideramos la misma característica pero ahora correspondiente al circuito de autopolarización
representado en la figura III.24. , para el mismo la ecuación de su malla de entrada resultó ser la expresión III.15. que
seguidamente se reproduce:

                                                       VGSQ = - IDQ . R

y que representada gráficamente en la figura III.24. arroja como resultado una nueva recta, que pasa ahora por el orígen de
coordenadas (VGS = 0 ; ID = 0 ) y posee una pendiente negativa e inversamente proporcional a R, tal como la identificada
Recta de Polarización (1) en dicha figura.

         Para una situación genérica, tal como la considerada, se observa que el solo hecho de disponer una inclinación de
la Recta de Polarización (en este caso recta de autopolarización) produce que el circuito presente una menor
indeterminación en el valor de IDQ (∆IDQ1 ) frente a la misma dispersión de fabricación del FET en comparación a la que se
daba en la figura III.23.




                                                           136
                                                                  III - Transistores Unipolares - Polarización y Bajo Nivel




         Quiere decir que otra recta de polarización del tipo de la que en la misma figura III.24. hemos llamada Recta de
Polarización (2), es decir mas acostada respecto a la (1) (que implica una mayor resistencia de autopolarización R),
presenta una ventaja aún superior, ya que como allí se observa, el correspondiente ∆IDQ3 es todavía menor. El
inconveniente de esta última recta (2) es que nos obligaría a trabajar con una reducida corriente IDQ que puede resultar
inconveniente para el caso que nos ocupa.

         Si bien las dispersiones relativas en ambos casos analizados no presentan significativa diferencia, lo interesante es
que el principio de disminución del ∆IDQ puede ser aprovechado y extendido, introduciendo una modificación en la malla
de polarización de entrada, de modo de que simultáneamente esta disminución del ∆IDQ no signifique una reducción en el
valor absoluto de IDQ . Frente al mismo transistor disperso ya estudiado y tal como se observa en la figura III.25 dicha
solución se presenta al considerar el caso de una Recta de Polarización señalada con (3) con la que, puede constatarse, con
el mismo nivel de IDQ se consigue el menor ∆IDQ3

          Matemáticamente ya que la ecuación correspondiente a dicha nueva Recta de Polarización (3) responde a la
forma:.

                                                VGS = VGG - ID . R           (III.17.)

la malla de entrada que la satisface vuelve a contener una adicional fuente de alimentación VGG con una polaridad tal que
para el caso de los canales N haga positiva a la compuerta G respecto de su fuente S, tal como se indica en el circuito de la
figura III.26.

         La solución práctica como respuesta a la necesidad de utilizar solo una fuente de alimentación, surge de
considerar a la rama compuesta por VGG y RG como el equivalente Thevenin de un circuito divisor resistivo de tensión
conectado entre la misma fuente VDD y el terminal de compuerta G, es decir de una topología totalmente idéntica a la ya
ampliamente estudiada para los circuitos con transistores bipolares, tal como se observa en el circuito de la figura III.27.




                                                            137
                                                                  III - Transistores Unipolares - Polarización y Bajo Nivel

          En dicho circuito, lo dicho precedentemente puede verificarse fácilmente, aplicando el Teorema de Thevenin
entre los terminales de compuerta G y tierra T, a lo largo de la malla integrada por la fuente VDD y los resistores R1 y R2 ,
ya que se obtendría:




                                    R2                                              R1 . R2
                  VGT = VGG . -------------         (III.18.)        y       RGT = --------------      (III.19.)
                               R1 + R2                                              R1 + R2

con lo que la nueva ecuación de la malla de entrada del circuito equivalente al de la figura III.27. o ecuación de
autopolarización resulta equivalente a la propuesta (III.17), es decir:

                                               VGS = VGT - ID . R            (III.17'.)

        Por otra parte, esta misma ecuación indica que el circuito se encuentra capacitado para polarizar tanto a un canal
N como a un canal P (adaptando la polaridad de la fuente de alimentación VDD ) y para ambos casos ya sea en modo de
vaciamiento [VGT < ( ID . R ) y por lo tanto VGS < 0 ] o bien en modo de refuerzo [VGT > ( ID . R ) y por lo tanto
VGS > 0 ] con solo ajustar los valores de los componentes y así obtener la IDQ requerida.

         Todavía más, con el mismo circuito puede imponerse un VGS superior a una tensión de arranque VT de un
eventual MOSFET de canal inducido por lo que el mismo circuito puede utilizarse para cualquier tipo de FET.

III.6.- VERIFICACIÓN DE UN CIRCUITO AMPLIFICADOR UNIPOLAR CON SEÑALES FUERTES:

        A modo de ejemplo consideremos un circuito amplificador como el de la figura III.27. en donde sus componentes
responden a las siguientes características:

         VDD = 20 V ;     R = 8,2 KOhm ;       R1 = R2 = 1 MOhm ;         RD = 2,7 KOhm       ;     Tamb = 70 ºC

         Transistor Unipolar (T.U.) tipo 2N3967 del que por medición se conocen: VP = -2 V             e IDSS = 6 mA.
(Notar que se trata de un efecto de campo de canal N tal que por efectos de la dispersión en el manual se proporcionan los
valores: VPmin = -2 y , VPMAX = -5 V así como los valores extremos: IDSSmin =2,5 mA e IDSSMAX = 10 mA).

         En primer lugar verificaremos si el valor de la tensión de la fuente de alimentación es adecuado a la región normal
de trabajo, lo suficientemente alejado de la ruptura de la juntura Compuerta-Canal. Para tal fin del Manual extraemos que
VDSmax = 30 V y ya que en las peores condiciones, cuando el transistor opere al corte, toda la tensión de dicha fuente (VDD )
caerá entre D - S, se verifica que:

                                                            138
                                                                      III - Transistores Unipolares - Polarización y Bajo Nivel




                                                   VDD          20
                                                 ---------- = --------- = 0,66
                                                  VDSmax        30

resultando por consecuencia una condición aceptable ya que para el tipo de carga resistiva pura incluye un adecuado factor
de seguridad.

         Seguidamente pasamos a realizar la verificación de la polarización y en tal sentido a partir del circuito original y
por aplicación del Teorema de Thevenin pasamos a un circuito equivalente idéntico al de la figura III.26. en donde los
parámetros equivalentes se obtienen por aplicación de las ecuaciones (III.18. y (III.19.):


                        R2                   1                                    R1 . R2            1 . 106
   VGT = VGG     . ------------- = 20 . ------------ = 10 V       y        RGT = -------------- = -------------- = 500 KOhm
                    R1 + R2              1 + 1                                    R1 + R2          1 + 1

         En el nuevo circuito equivalente, la ecuación de la malla de entrada esta descripta por la ecuación (III.17'.), es
decir:

                                        VGS = VGT - ID . R = 10 - ID . 8,2 . 103               (III.17")

mientras que la característica de transferencia a canal estrangulado descripta por la ecuación (III.16.) en nuestro caso es:

                                                    ID                             ID
                              VGS = VP . [ 1 - ( -------- )1/2 ] = (-2) . [ 1 - (---------)1/2 ]     (III.16')
                                                   IDSS                          0,006

con lo que adoptando el método de resolución por interpolaciones sucesivas y operando con las ecuaciones (III.17".) y
(III.16'.)se puede confeccionar el cuadro de valores que se presenta en la figura III.28.

          De dicho cuadro surge que el juego de valores VGS e ID que simultáneamente satisface a ambas ecuaciones y que
por lo tanto serán las componentes de reposo buscadas (VGSQ e IDQ ) resultan:

                                       VGSQ = -1,05 V            e        IDQ = 1,35 mA

         Para esta corriente de reposo, a partir de la ecuación de la malla de salida se podrá determinar la tensión drenaje-
fuente (VDS ) de reposo:
                                                               139
                                                                     III - Transistores Unipolares - Polarización y Bajo Nivel


                  VDSQ = VDD - IDQ . ( R + RD ) = 20 - 1,35 . 10-3 . ( 8,2 + 2,7 ) . 103 = 5,3 V

           Con este valor de VDSQ = 5,3 V y con el objeto de comprobar si el procedimiento matemático de cálculo es
apropiado, procedemos a verificar si el FET se encuentra operando a canal estrangulado de modo de validar la ecuación
(III.16.) empleada para su resolución:

a) para que el FET se halle fuera de la zona de corte (VGS - VP ) > 0 y en nuestro caso la situación es:

                                                 VGS - VP = -1,05 - (-2) = 0,95 V
  es decir, dentro de la zona activa.

b) para que el FET se encuentre polarizado con el canal estrangulado VDS > (VGS - VP) , mientras que en nuestro
   problema efectivamente se halla en dicha situación, ya que:

                                        VDSQ = 5,3 V       y    ( VGSQ - VP ) = 0,95 V

  concluyéndose entonces que el procedimiento empleado es correcto y por lo tanto el punto de operación estático es:

                        IDQ = 1,35 mA           -       VDSQ = 5,3 V             -   VGSQ = -1,05 V

         La potencia disipada por el FET será máxima cuando la señal se anule (Clase A), en cuyo caso:

                                   Pdm = VDSQ . IDQ = 5,3 . 1,35 . 10-3 = 7,15 mW

mientras que, a partir del manual se extrae que para una temperatura ambiente de 25 ºC (o debajo) el transistor permite
disipar hasta 300 mW y de acuerdo a la información gráfica, ésta disminuye a razón de 2,4 mW/ºC hasta anularse para 150
ºC de temperatura ambiente. De todo ello deducimos que:

                                                                   1
                            Tjmax = 150 ºC          -      θja = ------- = 0,416 ºC/mW
                                                                  2,4

con lo que para la temperatura ambiente suministrada como dato, el FET puede disipar hasta:

                                                 Tjmax - Tamb            150 - 70
                                        Pdmax = -------------------- = ------------------ = 192 mW
                                                         θja                0,416

verificándose que como en toda etapa de bajo nivel se registran condiciones de trabajo en que Pdm < Pdmax .

          Para condiciones dinámicas de funcionamiento determinaremos la excursión simétrica máxima que puede
obtenerse en la etapa. Consideramos que el FET se halla cargado con una Resistencia de Carga Dinámica que en este
circuito es solo RD por lo que hacia el corte, la excursión máxima posible resulta:

                            Vdsmax = IDQ . RD = 1,35 . 10-3 . 2,7 . 103 = 3,65 V

Para que dicha excursión máxima pueda ser simétrica, el punto de máxima excursión hacia la zona de resistencia controlada
por tensión (punto que llamamos M) y cuyas coordenadas son:

                  vDSM = VDSQ - Vdsmax =5,3 - 3,65 = 1,65 V                  -       iDM = 2 IDQ = 2,70 mA

debe hallarse dentro de la zona activa y lineal del FET, por lo que procedemos a verificar la condición de canal bloqueado
para dicho punto de máxima excursión:
                                                      iDM                          2,70
                             vGSM = VP . [ 1 - ( -------- )1/2 ] = (-2) . [ 1 - (---------)1/2 ] = - 0,66 V
                                                     IDSS                           6


                                        vGSM - VP = -0,66 - (-2) = 1,34 V


                                                               140
                                                                    III - Transistores Unipolares - Polarización y Bajo Nivel

y como vDSM > (vGSM - VP ) se determina que la excursión máxima se encuentra limitada por el corte, es de 3,65 V y se
trata de un punto de reposo que es casi un punto que permite la máxima excursión simétrica (diferencia entre 1,65 V y
1,34 V).

III.7.- EJEMPLO DE APLICACION CON UN MOSFET DE CANAL INDUCIDO:

         Sea el circuito amplificador de la figura III.29. que emplea un MOS de técnica Vertical (VMOS), de potencia, de
canal N inducido, identificado por su fabricante INTERSIL como VN66AF:




         En dicho circuito los componentes conocidos son:

 VDD = 45 V ; R1 = 560 KOhm ; R2 = 120 KOhm ;                 RD = 220 Ohm ;        Rs = 5 KOhm ; RL = 200 Ohm

y se desea que el transistor opere bajo una corriente de reposo de 120 mA. La temperatura de trabajo es Tamb = 25 ºC.

III.7.1.- Cálculo de la Resistencia de Autopolarización:

         Es evidente que para imponer la corriente IDQ = 120 mA se debe terminar el proyecto del circuito hallando el
valor correspondiente a la resistencia de autopolarización R. Para tal fin, en primer lugar buscamos el ciruito equivalente de
C.C., luego de aplicado el Teorema de Thevenin entre los nodos de Compuerta (G) y Tierra (T) sobre el circuito divisor de
tensión conformado por V , R1 y R2 , tal como se presenta en la figura III.30., en donde:

                     R2                   120                                   R1 . R2           560 . 120
   VGT = VDD . -------------- = 45 . --------------- = 7,94 V        y   RGT = --------------- = ---------------- = 99 KOhm
                R1 + R2              560 + 120                                  R1 + R2          560 + 120

         En la malla de entrada de este último circuito se tiene:
                                                                    VGS = VGT - ID . R


que debe satisfacerse para la corriente pedida, es decir:
                                                            VGSQ = 7,94 - 120 . 10-3 . R           (III.18.)

         Por otra parte, de la física de los MOSFET de canal Inducido se vió que:

                                                             141
                                                                      III - Transistores Unipolares - Polarización y Bajo Nivel

                                                                                             ID
                    ID = B . (VGS - VT )2                vale decir que       VGS = VT + ( ------- )1/2        (III.19.)
                                                                                              B

         Asimismo, del manual se obtienen los siguientes datos correspondiente a este MOSFET:

                                                    BVDSS (Ruptura D - S )mínima = 60 V

y para un punto de funcionamiento tipico con VDS = 25 V ; VGS = 10 V                 se obtiene una     ID (on)min = 1 A

mientras que la tensión compuerta-fuente de umbral, denominada en el manual como VGSth (GATE - THERESHOLD
VOLTAGE) y que en nuestra nomenclatura hemos llamado VT , obtenida para una VDS = VGS (a canal estrangulado) e
ID = 1 mA (ID > 0) se especifica en sus valores mínimo VTmín = 0,8 V y típico VTtip = 1,7 V. Con este conjunto
de datos es posible determinar la constante B incluida en las ecuaciones de la física del MOSFET de canal inducido, es
decir:

                           ID (on)                1
                   B = ----------------- = ---------------- = 14,5 mA/V         con lo que la ecuación (III.19.) resulta:
                        (VGS - VT )2       (10 - 1,7)2

                           ID                                                                             0,120
         VGS = 1,7 + ( ---------- )1/2       y para nuestra corriente IDQ se tiene         VGSQ = 1,7 + ( ----------)1/2 = 4,58 V
                        0,0145                                                                            0,0145
                                                             7,94 - 4,58
         Luego, a partir de la (III.18.) se tiene      R = -------------------- = 28 Ohm    por lo que elegimos R = 27 Ohm
                                                                  0,12

III.7.2.- Verificación de la polarización:

         De la malla de salida del circuito equivalente estático de la figura III.30. se plantea:

                   VDSQ = VDD - IDQ . ( RD + R ) = 45 - 120 . 10-3 . ( 0,22 + 0,027 ) . 103 = 15,34 V

por lo que dada la forma operativa requerida es preciso ahora realizar algunas verificaciones, tales como:

a) Protección por operación en zona de ruptura:

                    VDD             45
                 ------------ = ------------ = 0,75         que resulta un factor de seguridad aceptable.
                  BVDSmin           60

b) Operación a canal estrangulado:

        Se determinó precedentemente que para una IDQ = 120 mA se debe polarizar de modo que VGSQ = 4,58 V y
dado que VT = 1,7 V, para que el canal permanezca estrangulado se debe verificar que:

         VDSQ > [ ( VGSQ - VT ) > 0 ]           cosa que en nuestro caso se cumple, ya que:        15,34 > [ ( 4,58 - 1,7) > 0 ]

c) Corriente de Compuerta despreciable:

         Hasta ahora siempre hemos considerado que en los FETs la IG = 0. Ello es factible si la caída de potencial en la
RG o bien RGT debida al valor típico de IGSS (máximo IG posible), resulte despreciable frente al VGSQ del circuito
analizado.

       En nuestro caso, a partir del Manual obtenemos la especificación IGSS = 0,01 µΑ medidos para VGS = 10 V ;
VDS = 0 y temperatura ambiente 25 ºC. Y dado el RGT calculado, surge:

                                          IGSS . RGT = 10--8 . 99 . 103 = 1 mV

que resulta totalmente despreciable frente al valor VGSQ


                                                                142
                                                                    III - Transistores Unipolares - Polarización y Bajo Nivel

d) Disipación de Potencia:

                                       Pdm. = IDQ . VDSQ = 0,12 . 15,34 = 1,84 W

         Para disipar dicha potencia eléctrica, a la temperatura ambiente de trabajo de 25 ºC y para no sobrepasar la
Tjmax = 150 ºC que especifica el fabricante, se requiere una resistencia térmica juntura-ambiente de hasta:

                                              Tjmax - Tamb            150 - 25
                                       θja = -------------------- = ------------------ = 67,9 ºC/W
                                                      Pdm                1,84

y dado que el encapsulado TO-202 al aire libre presenta una resistencia térmica entre la juntura y el ambiente de 104 ºC/W,
se deduce la necesidad de agregar un disipador de modo que considerando θjc = 10,4 ºC/W su resistencia térmica sea
inferior a θda = 50 ºC/W en modo de permitir una θcd = 7,5 ºC/W.

III.7.3.- Verificación de las condiciones dinámicas de funcionamiento:

a) Excursión simétrica máxima:

         La resistencia de carga dinámica para este circuito es:                      220 . 200
                                                                    Rd = RD // RL = ---------------- = 105 Ohm
                                                                                     220 + 200

en consecuencia la máxima excursión hacia el corte resulta:
                                                                    IDQ . Rd = 0,12 . 105 = 12,6 V

para que dicha excursión sea simétrica el punto de excursión límite hacia la zona de resistencia controlada por tensión, que
llamamos punto M, definido por las coordenadas:

                       IDM = 2 . IDQ = 240 mA             -      VDSM = VDSQ - IDQ . Rd = 15,34 - 12,6 = 2,74 V

debe pertenecer a la zona activa y lineal, por lo que procedemos a verificar el funcionamiento del MOSFET en dicho punto
M:

                                                       IDM                     0,24
                                       VGSM = VT + ( -------- )1/2 = 1,7 + ( ---------- )1/2 = 6,17 V
                                                        B                    0,0145

                                                 VGSM - VT = 6,17 - 1,7 = 4,5 V

comprobándose que no se cumple la condición VDSM > (VGSM - VT ) , vale decir que la excursión queda limitada por la
región de resistencia controlada por tensión, en un valor que por interpolación se encuentra muy cercano a 109 mA en
términos de corriente y 11,44 V en términos de tensión ya que recalculando:

                                                       IDM              0,218
                                       VGSM - VT = ( -------- )1/2 = (-----------)1/2 = 3,87 V
                                                        B              0,0145

                                       VDSM = VDSQ - IDQ . Rd = 15,34 - 11,44 = 3,9 V

b) Potencia de salida y rendimiento:

         La potencia de señal de salida se obtiene haciendo:

                                              Vdsmax . Idmax         11,44 . 0,109
                                       Ps = ---------------------- = -------------------- = 0,623 W
                                                      2                     2

mientras que la potencia consumida por el circuito amplificador y entregada por la fuente de alimentación es:

                                         Pcc = VDD . IDQ = 45 . 0,12 = 5,4 W
                                                              143
                                                                    III - Transistores Unipolares - Polarización y Bajo Nivel


con lo que el rendimiento de conversión de potencia es:

                                             Ps             0,623
                                      η = −−−−−−− . 100 = −−−−−−− . 100 = 11,54 %
                                             Pcc             5,4

constituyendo éste un valor típico de los amplificadores de clase A.

III.8.- MODELOS DE BAJO NIVEL PARA EL TRANSISTOR UNIPOLAR EN BAJAS FRECUENCIAS:

         Si bien, tal como se vio en la revisión de sus características, el transistor efecto de campo desarrolla un
comportamiento netamente alineal, cuando se halla convenientemente polarizando, operando a canal estrangulado y
simultáneamente es excitado con una pequeña señal, con cierto error generalmente bien tolerado, el mismo puede ser
considerado como un cuadripolo lineal. El orden de aproximación que se consigue con este método de estudio es el mismo
con el que se operó en el caso de los transistores bipolares.

         Para describir el comportamiento de bajo nivel de este dispositivo (visto desde sus pares de terminales de entrada
y salida) suelen tomarse en bajas frecuencias ( 1 Khz. como en los bipolares), a las dos tensiones presentes en los
terminales de dicho cuadripolo como variables independientes, con lo que es posible plantear el siguiente sistema de
ecuaciones:
                                                      iG = 0                     (III.20.)

                                                          iD = f (vGS ; vDS )       (III.21.)

         Mientras la ecuación (III.20.) describe al dispositivo desde el punto de vista de la entrada (dada su alta resistencia
de entrada el valor total de corriente de compuerta siempre resulta despreciable), la ecuación (III.21.) lo representa en lo
que hace a su comportamiento en la salida. El objetivo siguiente es encontrar la función capaz de expresar a dicho
comportamiento.

         Con esa finalidad y recordando los conceptos matemáticos ya aplicados, del diferencial o incremental total, la
función que describe a la ecuación (III.21.) puede ser desarrollada como:

                                                        δiD                δiD
                                                ∆iD = -------- . ∆vGS + --------- . ∆vDS            (III.22.)
                                                       δvGS               δvDS

          Dadas las hipótesis de operación lineal impuestas, la función buscada resulta ser de primer orden por lo que sus
primeras derivadas parciales incluidas en la ecuación (III.22.) resultan unas constantes con dimensiones de admitancia, así
interpretando a las variaciones de los valores totales como componentes dinámicas, el mismo sistema de ecuaciones puede
describirse como:
                                                ig = 0                            (III.20'.)

                                                id = gm . vgs + gd . vds            (III.21".)
en donde:
                          δiD        id                                       δiD          id
                  gm = -------- = --------       (III.23.)      y       gd = --------- = --------       (III.24.)
                        δvGS        vgs                                       δvDS        vds

         La ecuación (III.23.) representa a la transconductancia del FET, ya analizada anteriormente cuando se lo
comparaba con el transistor bipolar, y la ecuación (III.24.) tiene en cuenta a la resistencia de salida de este dispositivo.
Ambos parámetros generalmente son especificados por los fabricantes más allá que la transconductancia también pueda ser
evaluada conocidos los parámetros físicos del FET, tal como lo indican las ecuaciones (III.13.) y (III.13'.).

          El modelo circuital correspondiente al juego de ecuaciones (III.20'.) y (III.21'.) se representa en la figura III.31..
Por otra parte, existe otro modelo que puede utilizarse para representar al FET operando en bajo nivel y el mismo es la
resultante simplemente de aplicar el Teorema de Thevenin sobre la salida del circuito equivalente de la figura III.31. de
cuya aplicación se deduce:
                                                                                                                   1
                   vds (Thevenin) = - gm . vgs . rd (III.25.)             y             R (Thevenin) = rd = -------
                                                                                                                  gd
                                                             144
                                                                     III - Transistores Unipolares - Polarización y Bajo Nivel




         Por definición, el Factor de Amplificación µ es:
                                                                       vds
                                                              µ = - ---------     para   id = 0
                                                                       vgs
por lo que a partir de la ecuación (III.25.):
                                                                   µ = gm . rd        (III.26.)

luego, la tensión de Thevenin será:
                                                                   vds (Thevenin) = - µ . vgs

y el modelo circuital equivalente se indica en la figura III.32.




III.9. - ESTUDIO DE UNA CONFIGURACIÓN DRENAJE COMÚN (SEGUIDOR DE FUENTE):

         Un circuito típico que responde a esta configuración se representa en la figura III.33., cuyo comportamiento en
C.C. fue ya estudiado, por lo que ahora procedemos a realizar el análisis de bajo nivel. Con Rd = (R // RL ) el circuito
equivalente dinámico resulta ser el indicado en la figura III.34.

En este circuito se tiene: Vi - Vgs - Vo = 0 por lo que Vgs = Vi - Vo y en consecuencia: gm Vgs = gm Vi - gm Vo
por lo que aplicando el principio de sustitución, el circuito equivalente dinámico se transforma de acuerdo a lo indicado en
la figura III.35.

         Sobre dicho circuito procedemos a determinar las transferencias y los parámetros resistencia de entrada y salida:




                                                              145
                                                                         III - Transistores Unipolares - Polarización y Bajo Nivel




                   RiA = RG        ;       Ris = RiA + Rs             ;         Ris = Rs + RG               (III.27.)

                    1                                     1                                          1
          Ro = ( ------ ) // rd        y como:        ( ------ ) << rd          resulta:      Ro = -------              (III.28.)
                  gm                                     gm                                         gm

                              1                                                              1
          RoA = Ro // R = ( ----- ) // R                    y                       Ros = ( ----- ) // Rd               (III.29.)
                             gm                                                              gm

        Vo                1                    Vi                                              gm . Rd
AVA = ------- = gm . [( -----) // rd //Rd ] . ------               por lo que        AVA = -----------------------             (III.30.)
        Vi              gm                     Vi                                          ( 1 + gm . Rd )


                 Vo        Vo        Vi                                              .     RG
         AVs = ------- = ------- . -------            por lo que          AVs = AVA . ---------------           (III.31.)
                 Vs        Vi        Vs                                                 Rs + RG

         En la mayoría de las aplicaciones de este circuito se busca la condición de seguidor, o sea AVA = 1 por lo que
es conveniente, dada la limitación de gm, hacer R lo más amplia posible. Sin embargo una R elevada daría origen a bajos
valores de IDQ con la consecuente disminución , entre otras de gm, lo que invalidaría el procedimiento.

Una de las posibles soluciones a estos inconvenientes sería utilizar el circuito de autopolarización VGS = VGT - ID . R ,
vale decir con el divisor R1 y R2 sobre el circuito de compuerta. Otras veces se prefiere subdividir el resistor R en una
parte para la C.C. y en su totalidad para la señal, tal como se indica en el circuito de la figura III.36.

         Se observa en este circuito que para las componentes de C.C. se tendrá:                        VGS = - ID . RA
y se hace RA << RB para polarizar con una IDQ adecuada a la necesidad.

          Desde el punto de vista de la señal, el circuito equivalente se representa en la figura III.37. y en él la corriente a
través de RG , que llamaremos Ii resulta ser:
                                                      Vi - Vo                                    Vo
                                               Ii = ----------------     y dado que      AVA = ------ = 1 resulta Ii =
0
                                                          RG                                     Vi

y por lo tanto no hay caída sobre RG con lo que se puede retirar del circuito tal como se indica en el circuito equivalente de
la figura III.38. En este nuevo circuito determinamos:

                                                 Vo       Vo                          gm

                                                                   146
                                                                         III - Transistores Unipolares - Polarización y Bajo Nivel

                                         AVs = ------- = ------- = --------------------------------------------------
                                                 Vs        Vi       gm +[1/(RA + RB )] + (1/RL ) + (1/rd )

y dado que gm >> (1/rd ) , llamando ahora Rd = RL // (RA + RB ) , se tendrá nuevamente:




              gm . Rd                                        1
   AVs = ----------------------     (III.30'.) ;      Ro = -------       (III.31.)      y       RoA = Ro // (RA + RB )        (III.32.)
          ( 1 + gm . Rd)                                    gm

mientras que para la resistencia de entrada analizaremos el circuito indicado en la figura III.39. En dicho circuito la
corriente de entrada Ii resulta:
                                                   (Vi - V )
                                            Ii = ---------------- y como RG es muy grande
                                                       RG




               RB                                                                            Vi . {1 - AVs.[RB /(RA + RB)]}
V = Vo . ---------------   y dado que Vo = AVs .Vi , reemplazando en la ecuación de Ii : Ii = -----------------------------------
-
          (RA + RB )                                                                                                    RG

y la resistencia de entrada será:
                                           Vi                        1
                                    Ri = ------- = RG . -------------------------------       (III.33.) y     Ris = Ri + Rs     (III.34.)
                                           Ii             1 - AVs.[RB /(RA + RB)]

III.10.- CONFIGURACIÓN COMPUERTA COMÚN:


                                                                   147
                                                                     III - Transistores Unipolares - Polarización y Bajo Nivel

          El objetivo ahora es estudiar el comportamiento del circuito amplificador que se representa en la figura III.40. En
él, desde el punto de vista de la C.C., aplicando el Teorema de Thevenin entre compuerta (G) y tierra (T)

                                             R2                                           R1 . R2
                             VGT = VDD . -------------                    y        RGT = --------------
                                          R1 + R2                                         R1 + R2

con lo que el circuito equivalente de C.C. queda como se indica en la figura III.41. En la malla de entrada, despreciando la
pequeña caída en RGT se tendrá:
                                              VGS = VGT - ID . R
y de la malla exterior:
                                           VDS = VDD - ID . (RD + R)




vale decir que se obtienen ecuaciones formalmente idénticas a las ya estudiadas para las configuraciones de fuente común y
drenaje común.

          En lo que respecta al comportamiento dinámico, utilizando el modelo circuital serie para reemplazar al FET, el
circuito equivalente se representa en la figura III.42.

         Aquí, en la parte de salida se llamará Rd = RD // RL por lo que:

                   Vgs - Ii . Rd - Ii . rd + µ . Vgs = 0             por lo que      Ii . (Rd + rd) = (1 + µ) . Vgs

luego la resistencia de entrada del FET en configuración compuerta común resultará:

                                                 Vgs       (Rd + rd )
                                           Ri = ------ = -----------------        (III.35.)
                                                  Ii        (1 + µ )

luego también:       RiA = Ri // R              y        Ris = RiA + Rs

          Mas tarde, si aplicamos el teorema de Thevenin hacia la izquierda de los bornes de fuente (S) y compuerta (G) de
la figura III.42., se tendrá:
                                                R                                Rs . R
                              Vs ' = Vs . ----------------    y         Rs ' = --------------
                                             Rs + R                              Rs + R

y el circuito equivalente resultante se representa en la figura III.43.




                                                               148
                                                                   III - Transistores Unipolares - Polarización y Bajo Nivel




                                                                                                   Vo
         En este ultimo circuito, anulando Vs' para así poder medir la resistencia de salida Ro = -------          se tendrá:
                                                                                                    Io

                  Vo - Io . rd + µ . Vgs + Vgs = 0           o bien        Vo - Io . rd + ( µ + 1) . Vgs = 0

         pero como: Vgs = - Io . Rs'           reemplazando en la ultima         Vo - Io . rd - ( µ + 1) . Io . Rs' = 0

         La resistencia de salida será entonces:

         Ro = rd + ( µ + 1) . Rs'        (III.36.)          y también:      RoA = Ro // RD          ;    Ros = RoA // RL

         Por último, de acuerdo con la ecuación (III.35.) y la interpretación de R el circuito amplificador puede ser
reemplazado por un circuito equivalente tal como el indicado en la figura III.44. en el cual puede ser analizada la
amplificación de tensión:

                        Vo                                                                                   Vgs
                AvA = --------       pero como       Vo = - Ii . Rd    y a su vez, en la entrada:       Ii = -------
                       -Vgs                                                                                    Ri

reemplazando, la ganancia resulta ser:                  Rd                       Rd
                                               AvA = --------- = (µ + 1) . ---------------          (III.37.)
                                                        Ri                  (Rd + rd )
y para el sistema amplificador:
                                                       RiA
                                     Avs = AvA . ---------------         (III.38.)
                                                 (RiA + Rs )

III.11.- INFLUENCIA DE LA TEMPERATURA:

         Tal como se adelantara en oportunidad de compararse a los FETS con los transistores bipolares, debido a que el
principio de funcionamiento de estos componentes se basa en el control de la corriente soportada por solo un tipo de
portadores; los mayoritarios del canal resulta que el coeficiente térmico de la corriente ID es negativo, es decir:


                                                       ∆I D
                                                     --------- < 0
                                                       ∆T

con muy buena aproximación se ha determinado que en la mayoría de los FETs dicho coeficiente térmico resulta ser:

                                                       ∆I D
                                                     --------- = -0,007 . ID
                                                       ∆T

                                                             149
                                                                 III - Transistores Unipolares - Polarización y Bajo Nivel

         Asimismo se ha determinado también que:
                                                    ∆VGS
                                                   --------- = -2,2 mV/ºC
                                                     ∆T

        Esto determina que las curvas de transferencia en modo de vaciamiento para distintos valores de
temperatura T1 < T2 < T3 , adoptan la forma indicada en la figura III.45.

        En dicha figura puede observarse que para un dado VGS1 se tiene: ID1 > ID2 > ID3 mientras que para otro valor
VGS2 ocurre que: ID1 < ID2 < ID3 por lo que debe existir un dado VGS3 para el cual ID permanece constante




independientemente de las variaciones de la temperatura.

          Para hallar dicho valor VGS3 procedemos a relacionar ambos coeficientes térmicos y dado que un ∆VGS y ∆ID se
hallan vinculados a través de la transconductancia gm:

                                                                  ∆I D              ∆VGS
                                                       --------- = gm . -----------
                                                         ∆T                ∆T

reemplazando los valores numéricos:                   0,007 . ID = gm . 2,2 . 10-3

entonces, incorporando las ecuaciones de ID y gm para la condición de canal estrangulado:

                                                 VGS                   IDSS            VGS
                           0,007 . IDSS . (1 - --------- )2 = (-2) . --------- . (1 - --------- ) . 0,0022
                                                  Vp                    Vp              Vp

                                              0,007 . ( Vp - VGS ) = -0,0044

                                               -VGS = -Vp - 0,63          (III.39.)



                                                           150
                                                                    III - Transistores Unipolares - Polarización y Bajo Nivel

          De lo precedente surge que si se deseara proyectar el circuito de polarización con la condición de una IDQ
independiente de las variaciones térmicas y en modo de vaciamiento, la tensión de polarización compuerta-fuente debe ser
630 mV inferior a la tensión de bloqueo del canal (la ecuación III.39. se describe para un canal N).

         En cuanto a los coeficientes térmicos de los parámetros dinámicos de los FETs, dicha información deberá
recabarse de los respectivos manuales, no obstante ello y a título informativo, en la figura III.46. se presentan las leyes de
variación típicas de la transconductancia y la resistencia de salida de un FET.

III.12.- EJEMPLO DE PROYECTO DE UN FUENTE COMÚN:

          Dado el circuito amplificador que se ilustra en la figura III.47., en donde parte de sus componentes en el mismo se
indican, se requiere completar el cálculo de sus componentes de modo que el mismo provea una ganancia de tensión
referida a la fuente de excitación (Avs ) no inferior a 10 veces y una excursión simétrica mínima de 4 V, condicionando su
funcionamiento de modo de lograr la estabilización térmica del FET cuyos datos son:

IDSS = 5 mA       -      VP = -2 V     -      rd > 500 KOhm           -    BVDSS > 40 V

Además en el circuito:    RL = Rs = 100 KOhm            -        R1 = 2,5 MOhm         y     R2 = 1,5 Mohm

III.12.1.- Condiciones de polarización para estabilización térmica:

a) Para no incursionar en la zona de ruptura puede adoptarse la fuente de alimentación de modo que:

                                     VDD < (0,75 . BVDSS ) = 0,75 . 40 = 30 V

   pero por protección, en principio adoptamos VDD = 24 V.

b) Circuito de Autopolarización para coeficiente térmico nulo:

        Como el divisor resistivo de polarización de compuerta es conocido se puede determinar el circuito equivalente
Thevenin entre compuerta y tierra:

                 R2                  1,5                                   R1 . R2        2,5 . 1,5
VGT = VDD . ------------- = 24 . ------------- = 9 V         y      RGT = -------------- = -------------- = 0,937 MOhm
             R1 + R2              1,5 + 2,5                                R1 + R2        1,5 + 2,5

         Para imponer el coeficiente térmico nulo:     -VGSQ = -Vp - 0,63 = 2 - 0,63 = 1,37 V

`                                           0,63                      0,63
y para dicha condición      IDQ = IDSS . (----------)2 = 5 . 10-3 . (---------)2 = 0,5 mA
                                              Vp                        2

en consecuencia la resistencia de autopolarización será:
                                                                  VGT - VGSQ          9 + 1,37
                                                            R = ------------------ = --------------- = 20,74 KOhm
                                                                      IDQ             5 . 10-4




                                                              151
                                                                    III - Transistores Unipolares - Polarización y Bajo Nivel




pudiéndose adoptar un componente comercial R = 18 KOhm.

III.12.2.- Punto de reposo que permita la excursión simétrica máxima pedida:

         La frontera con la zona de resistencia controlada por tensión para una excursión hasta 2 IDQ es:

                                                     2. IDQ                  1
                                     VGSM - VP = ( ----------- )1/2 = 2 . (-------)1/2 = 0,89 V
                                                      IDSS                   5

entonces para separar el punto de reposo de dicha frontera de modo de permitir la excursión pedida:

                                     VDSQ = (VGSM - VP ) + Vdsmax = 0,89 + 4 = 4,89 V

y de la malla estática de salida:
                                     (RD . IDQ ) < (VDD - VDSQ - IDQ . R) = 24 - 5 - 5 . 10-4 . 18 . 103 = 10 V

con lo que el RD máximo es:                                      10
                                                          RD < --------- = 20 KOhm
                                                               0,0005

         Asimismo, para permitir la excursión simétrica pedida hacia el corte:

                                                                             Vomax         4V
                             IDQ . Rd > Vomax        por lo tanto     Rd > ---------- = ----------- = 8 KOhm
                                                                              IDQ       0,0005 A

y dado que Rd = RD // RL con la RL dada como dato, surge un valor mínimo para RD :

                                                         8 . 103 . 105
                                                RD   > ---------------------- = 8,85 KOhm
                                                         105 - 8 . 103

          Desde este punto de vista cualquier valor de RD comprendido entre los valores mínimo y máximo antes calculado
satisface los requerimientos del dispositivo. Antes de seleccionarlo tendremos en cuenta la ganancia de tensión solicitada
que como sabemos es directamente proporcional a la carga.
                                                              152
                                                                     III - Transistores Unipolares - Polarización y Bajo Nivel


III.12.3.- Requisitos del comportamiento lineal de bajo nivel:

           En la figura III.48 se ha representado el circuito equivalente dinámico de bajo nivel en base a los parámetros gm y
rd . En él llamaremos RL' al equivalente paralelo entre la resistencia de salida del FET (rd ) y la resistencia de carga RL.

                             RL . rd         105 . 5 . 105
                     RL' = ------------- = --------------------- = 83 KOhm      y redefiniendo   Rd = RL' // RD
                             RL + rd        105 + 5 . 105

Por su parte, el parámetro gm se puede determinar haciendo:

       - 2 . IDSS      (-2) . 5 . 10-3                                          IDQ                       0,5
 gmo = ------------- = ---------------------- = 5 mA/V     y     gm = gmo . ( --------)1/2 = 5 . 10-3 . ( ----- )1/2 = 1,58 mA/V
            VP               (-2)                                               IDSS                       5

         Del estudio del comportamiento de dicho circuito equivalente de bajo nivel se obtiene que:

                                      Vo       Vo       Vgs                      RGT
                             Avs = -------- = ------- . ------- = - gm . Rd . --------------     (III.40.)
                                      Vs      Vgs        Vs                   RGT + Rs

                     RGT             0,937
en esta última:   -------------- = ----------------- = 0,9 , gm se calculó precedentemente y para Avs se pide un valor
mínimo
                  RGT + Rs        0,937 + 0,1

por lo que ello se podrá cumplimentar con un cierto valor mínimo de Rd que procedemos a calcular:

                             Avs                 -10
                   Rd > -------------- = ---------------------- = 7,027 KOhm       y    RD > 7,7 KOhm
                        - 0,9 . gm        -0,9 . 1,58 . 10-3

determinándose entonces que el valor mínimo queda condicionado por la excursión simétrica máxima pedida.

         Debe seleccionarse entonces una resistencia: 8,85 KOhm < RD < 20 KOhm y uno posible es RD = 15 KOhm,
sugiriéndose al lector realizar las verificaciones correspondientes.




                                                               153
