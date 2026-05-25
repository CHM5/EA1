                                                                          I - Amplificadores Monoetapa - Polarización

CAPITULO I - Amplificadores Monoetapa - Polarización
I.1. - INTRODUCCIÓN:

         El objeto del presente trabajo es el estudio de algunos circuitos electrónicos. Para tal fin se suponen
conocidos los fenómenos físicos que tienen lugar en los elementos componentes de circuito, sobre todo en aquellos
activos, restando ahora el aprender a utilizarlos combinando a dichos componentes, tanto activos como pasivos así
como a los generadores independientes, es decir, formando circuitos electrónicos, por lo menos aquellos de uso mas
común en la especialidad.

I.1.1. - Características de un Diodo Semiconductor - Valores Estáticos:

          Un ejemplo, el más elemental, de circuito electrónico que incorpora un elemento semiconductor, se presenta
en la figura I.1., el que consideramos con la finalidad de llevar a cabo experiencias simples que nos permitan, a la
par de rever conceptos básicos de la teoría del diodo semiconductor, ir formando nuestro propio vocabulario técnico
inicial. Dicho circuito se basa en la conexión serie de cuatro elementos; un Generador Independiente de Tensión
Continua representado mediante el símbolo de la pila o batería con polaridad y magnitud de tensión V, un resistor
variable que presenta una resistencia R al paso de la corriente eléctrica, una unión P-N o Diodo Semiconductor D y
una llave interruptora LL.

         Con LL abierta, en el diodo D, una vez ejecutado el contacto o unión de dos superficies semiconductoras,
una de material tipo P y la otra de tipo N, tiene lugar un proceso de reacomodamiento de portadores mayoritarios
(electrones de la zona N pasan a la zona P convirtiéndose en minoritarios y huecos de la zona P que se pasan a la
zona N), produciéndose a ambos lados de la unión metalúrgica unas zonas con carga volumétrica no nula: en el lado
P, los aceptores ionizados no están ahora compensados por los huecos, y en el lado N lo mismo ocurre con los
donadores. Se forma así un dipolo de carga fija que crea un campo eléctrico que se opone al proceso de difusión a
través de la unión, llegándose al equilibrio. La unión P-N en su conjunto es neutra ya que la carga espacial a ambos
lados de la zona de transición se halla compensada por la simultánea difusión original de los portadores
mayoritarios.




         En un modelo de estructura de bandas de energía, al alcanzarse el equilibrio, los electrones encuentran un
potencial de contacto o barrera de potencial Vu , que crea una barrera de energía (q .Vu) para poder pasar al lado P, y
lo mismo ocurre con los huecos del lado P para pasar al N. Veamos ahora la situación cuando cerramos la llave
                                                          11
                                                                          I - Amplificadores Monoetapa - Polarización

LL y estamos aplicando a la unión P-N una polarización directa (el negativo de la batería se ha conectado a la región
N de la unión). El nivel energético de la barrera decrecerá en una magnitud proporcional a la diferencia de potencial
VD aplicada a la unión y ahora habrá mayor número de portadores mayoritarios (electrones en la región N y huecos
en la P) que pasan a la región opuesta produciéndose el efecto conocido como “inyección”, estableciéndose una
corriente eléctrica ID en el circuito.

        Un análisis físico matemático de los fenómenos que tienen lugar en la juntura nos permite establecer que
para pequeños valores de corriente ID la misma puede ser expresada aproximadamente por la llamada “ley del
diodo”:
                                       qVD/nkT                  VD /nVT
                          ID = IS . (e           - 1) = IS . (e           - 1)      (I.1)
en donde:
          VT = kT/q es la llamada Tensión Térmica, k la constante de Boltzman (1,38 . 10-23 Joule/ºK),
                    q la carga del electrón (1,6 . 10-19 Coulomb) y T la temperatura absoluta expresada en
                     ºK. Para T = 25 ºC = 300 ºK, resulta VT = 25 mV.

          IS corriente de saturación inversa, del orden de los 10-9 A (nA) para el caso del Silicio.

          n es un coeficiente de ajuste de la ley matemática cuyo valor es cercano a la unidad.

         En la medida en que la tensión de polarización directa del diodo VD alcance el valor característico de la
barrera de potencial o también llamada tensión de umbral del diodo Vu , la corriente en el mismo aumenta mucho
más rápidamente, siguiendo una ley aproximadamente lineal, tal como se observa en la gráfica de la figura I.2.

         Los diferentes pares de valores ID y VD pueden reproducirse en el circuito de la figura I.1. modificando el
valor de resistencia en el resistor variable y tomando nota de la lectura de dichas variables para cada valor de
resistencia. Debido a que para cada valor de R los correspondientes a ID y a VD permanecen invariables en el tiempo,
a dichas corrientes y tensiones se las suele reconocer como COMPONENTES ESTÁTICAS y a la representación
gráfica de la figura I.2. como CARACTERÍSTICA DIRECTA DEL DIODO.

         Si posteriormente se invierte la polaridad del generador independiente de modo que el diodo sea polarizado
en forma inversa (el positivo de la batería conectado a la región N de la unión), la zona de transición se ensancha, es
decir que se incrementa la barrera de potencial [q . (Vu + VD )] y la única corriente que se establece en el circuito es
aquella soportada solo por portadores minoritarios es decir IS que aumentará ligeramente al crecer la tensión de
polarización inversa.

         Si dicha tensión de polarización inversa sigue aumentando, el campo eléctrico en la región de transición se
hace tan elevado que puede llegar a alcanzar valores del orden de los 105 V/cm ó de 106 V/cm, produciéndose los
fenómenos de disrupción, ó avalancha, por impacto ó por efecto túnel (zener). Nuevamente en este caso se pueden
reproducir estos efectos en el circuito de la figura I.1. (suponiendose que el diodo utilizado se encuentra capacitado
para operar en dicha región) modificando los valores de V y/o R y tomando lectura de los valores correspondientes a
VD y a ID. Mas tarde la representación gráfica de los mismos nos permite obtener la CARACTERÍSTICA
INVERSA DEL DIODO que se representa en la figura I.3.

         En dicha gráfica puede observarse que cuando se alcanza la zona antes descripta, lo cual se señala como
TENSIÓN DE RUPTURA BVD , la corriente inversa aumenta abruptamente y en forma incontrolada, situación esta
que puede acarrear peligro para el diodo si el mismo no fue específicamente diseñado para operar en esa zona (diodo
de referencia o diodo zener).

I.1.2.- Punto de Operación Estático:

         En la figura I.1. retornando a la polarización directa del diodo y con la llave LL cerrada las corrientes y
tensiones que se establecen en el circuito son las llamadas Componentes Estáticas (no varían en el tiempo). En la
figura I.2. puede observarse que en la zona curva de la Característica Directa del Diodo, para corrientes
comprendidas entre unos 0 y 20 ó 30 mA, la tensión en el diodo (VD) no excede los 0,6 ó 0,7 V, siendo ésta una



                                                          12
                                                                          I - Amplificadores Monoetapa - Polarización




característica que impone el diodo y que se reconoce como un valor propio del diodo de silicio denominada Tensión
de Umbral.

         Supongamos que en el circuito V = 12 V y R = 2,2 KOhm. Como para este par de valores y según la ley de
Ohm, la máxima corriente que puede establecerse en el circuito es inferior a los 10 mA, aceptamos que la tensión en
el diodo resulta ser igual a la tensión de umbral del mismo.

         La segunda Ley de Kirchoff aplicada a nuestra malla queda expresada por la siguiente ecuación:

                                             V - ID . R - VD = 0      (I.2)

que se trata por ello de una característica que impone la malla. Luego la corriente en la misma será:

                                    ID = (V - VD ) / R = (12 - 0,6) / 2200 = 5.2 mA

es decir que bajo esas condiciones de polarización (V = 12 V y R = 2,2 KOhm) el diodo opera en un PUNTO DE
TRABAJO ESTÁTICO determinado por el par de valores:

                                             IDQ = 5,2 mA ; VDQ = 0,6 V

cuya particularidad es la de satisfacer simultáneamente a la característica del diodo y a la que impone la malla.

I.1.2.1.- Características de los Problemas de Verificación y Proyecto:

        El problema recién resuelto es como típicamente se presenta el PROBLEMA DE VERIFICACIÓN, en
donde el circuito y sus componentes son conocidos y se deben calcular las corrientes y tensiones en sus distintos
componentes, especialmente en aquellos identificados como activos.

        En cambio si el problema plantea hacer que el diodo semiconductor opere a una corriente IDQ = 300 mA en
el mismo circuito ya conocido y con la misma fuente de alimentación V = 12 V, debe observarse que ahora hay que
determinar componentes del circuito (en este caso simplemente R) por lo que el problema suele ahora identificarse
como PROBLEMA DE PROYECTO y su resolución sería encarada como se indica a continuación:

a) a partir de la característica directa del diodo se obtiene para un ID = 300 mA, una tensión VD = 0,9 V

                                                          13
                                                                             I - Amplificadores Monoetapa - Polarización

   aproximadamente;
b) de la misma ecuación de malla (I.2): R = (V - VD ) / ID = (12 - 0,9) / 0,3 = 37 Ohm;
c) adoptar un valor comercial (el más cercano) para el resistor por ejemplo de la serie del 10 % o del 5 % de
   dispersión: 39 o 36 Ohm. y realizar el problema de verificación completo.

         En la figura I.4. y con valores genéricos, se ha realizado una interpretación gráfica de la polarización y el
punto de funcionamiento estático del diodo. Para tal fin, se consideró la misma ecuación (I.2.) ahora expresada de la
forma: ID = (V - VD ) / R , que representada gráficamente en la misma figura correspondiente a la curva
característica directa del diodo arroja como resultado una línea recta, ya que ID y VD son, respectivamente, los ejes
de coordenadas. Para su trazado elegimos el método de los dos puntos, seleccionando los puntos en que la citada
recta corta a dichos ejes:

                  para    VD = 0     resulta   IDo = V/R          y      para ID = 0       se tiene   VDo = V

          A la recta así obtenida que gráficamente expresa el condicionamiento de la malla, se la denomina RECTA
DE CARGA ESTÁTICA (en el gráfico R.C.E.) y la pendiente de la misma, resultado de la operación derivada de ID
con respecto a VD resulta ser (-1/R), o sea que depende del valor de la resistencia serie del circuito. Si dicha
resistencia R es grande, su pendiente será pequeña y la recta estará bien acostada, en cambio si R es chica, la
pendiente de la R.C.E. es grande y la recta resulta bien vertical, permitiendo en este último caso corrientes mayores
en el circuito.

         La R.C.E. pivotea en el valor de la fuente V. Dado que la resistencia R asigna la pendiente de la R.C.E. a la
resistencia R se llama RESISTENCIA DE CARGA ESTÁTICA. El punto de cruce de la R.C.E. y la curva
característica del diodo satisface simultáneamente el condicionamiento que impone el diodo y el que impone la malla
en la que se encuentra conectado, por tanto es el único punto que proporciona satisfacción a la característica de
funcionamiento estático, vale decir que ES EL PUNTO DE TRABAJO ESTÁTICO “Q”.




          La Resistencia Estática del Diodo es por definición el cociente entre el valor de la componente continua o estática
de la tensión en bornes del diodo y la componente continua o estática de la corriente que lo atraviesa

                                                             14
                                                                               I - Amplificadores Monoetapa - Polarización


                                                          REST = VD / ID           (I.3.)

en donde, tanto ID como VD son los valores correspondientes al punto de funcionamiento estático del diodo. Así por
ejemplo, para:
                        ID = 5,2 mA - VD = 0,6 V       resulta un REST = 115 Ohm.

mientras que para:           ID = 300 mA - VD = 0,9 V           se tiene un   REST = 3 Ohm.

        Para el diodo operando en alto nivel (ID = 300 mA) la resistencia estática del mismo tiende a ser muy pequeña
comparada con el mismo parámetro para bajo nivel. La interpretación gráfica se observa en la figura I.5.

I.1.3.- Condiciones Dinámicas de Trabajo:

         En la figura I.6., ahora al cerrar la llave LL la corriente y tensiones que se establecerán en el circuito resultarán de
la superposición de los efectos causados por los dos generadores independientes; el de tensión estática V y el que provee
una tensión variable en el tiempo (dinámica), con forma de señal sinusoidal VS (t). En el circuito se han señalado los
sentidos de referencia de tal corriente y de la tensión en el diodo por lo que tratándose de los denominados VALORES
TOTALES se ha empleado una notación distinta a la usada en el circuito de la figura I.1. (variable minúscula subíndice
mayúsculo).

          La resolución simple, aunque aproximada, puede ser encarada admitiendo la validez de los conceptos de la Teoría
de los Circuitos Lineales, aún en presencia de un elemento no lineal como el diodo semiconductor. En tal caso es posible
aplicar el PRINCIPIO DE SUPERPOSICIÓN determinando en primer lugar las condiciones de trabajo que impone la
fuente independiente de tensión estática y luego haciendo lo propio con la dinámica, para más tarde hallar los valores
totales.

          El primer paso aludido no es otra cosa que la determinación del punto de reposo o de trabajo estático Q, tal como
ya lo hemos estudiado con anterioridad. Supongamos en ese sentido que se tienen los mismos componentes de circuito que
los utilizados en el problema de verificación resuelto en el Apartado I.1.2.. Así VD = 0,6 V e ID = 5,2 mA, serán los
correspondientes al punto Q.

         En el segundo paso del principio que estamos aplicando anulamos la fuente estática independiente de tensión V
(la cortocircuitamos) y sin dejar de considerar que el diodo semiconductor se encuentra polarizado en el punto Q ya
verificado, estudiamos el comportamiento del circuito bajo la acción de la fuente de tensión senoidal
VS (t) = Vsmax . sen (ωt). En tal sentido y de acuerdo con la linealización del problema, tratamos de reemplazar al diodo
semiconductor polarizado, por algún elemento de circuito que lo represente por lo menos en la parte en que lo obligue a
operar la componente dinámica. Para ello consideramos la CONDUCTANCIA DINÁMICA que presenta la juntura en el
punto de trabajo Q.

         Para ese nivel de corriente ID , en la ecuación I.1. el valor 1 puede ser despreciado frente a la exponencial y la ley
del diodo se simplifica a:
                                                   (VD /VT)
                                      I D = IS . e                (se ha tomado n = 1)

         Según su definición, la conductancia dinámica de la unión resulta

                                          d ID             d         (VD /VT)       ID
                                   gu = --------- = IS . -------- [e          ] = ------
                                          d VD            d VD                       VT

con lo que la RESISTENCIA DINÁMICA DE LA UNIÓN será: ru = VT / ID                           (I.4.)   y tratándose de un parámetro
puntual, debe ser calculado para la corriente IDQ..




                                                               15
                                                                              I - Amplificadores Monoetapa - Polarización




          Por su parte la RESISTENCIA DINÁMICA DEL DIODO posee dos componentes: la resistencia dinámica de su
juntura (ru ) y la resistencia ohmica del material semiconductor y terminales correspondientes que llamaremos rb . Luego:

                                               rd = ru + rb        (I..5.)

y su interpretación gráfica que también se llevó a cabo en la figura I.5., corresponde a la pendiente de la recta tangente a la
curva característica del diodo en el punto de operación Q. Para bajos valores de corriente ID predomina ru , mientras que

                                                              16
                                                                              I - Amplificadores Monoetapa - Polarización

para altos ID predomina la parte ohmica rb . Por ejemplo, para el punto Q del problema de proyecto resuelto en el apartado
I.1.2 en que ID = 300 mA y VD = 0,9 V, tomando incrementos alrededor de Q, de la misma figura I.5. surgen los valores
de:
                                    rd = ∆ VD / ∆ ID = 0,2 V / 0,5 A = 0,4 Ohm
mientras que:
                                             ru = 0,025 V / 0,3 A = 0,083 Ohm

predominando la parte ohmica, de valor:

                                              rb = rd - ru = 0,4 - 0,083 = 0,317 Ohm

En cambio para nuestro punto Q correspondiente a una corriente tan baja como 5,2 mA resulta ru = 25 / 5,2 = 4,8 Ohm y
dado que rb = 0,317 Ohm (al ser Ohmica y no depende de la corriente ID ) se tiene una rd = 5,12 Ohm.
          Supongamos un valor conocido de Vsmax = 1 V. Para esta parte del estudio, al haber linealizado el problema, el
diodo semiconductor puede ser reemplazado por un resistor de resistencia igual a la resistencia dinámica del diodo rd
resultando así un CIRCUITO EQUIVALENTE DINÁMICO en donde únicamente se desarrollan las componentes
dinámicas de la corriente y las tensiones por lo que para señalizarlas nuevamente es preciso cambiar de notación. El
circuito comentado se representa en la figura I.7 y en él la forma de señal de la corriente será también sinusoidal (producto
de la linealización), es decir:




       id = Idmax . sen (ωt)   ;   en donde puede calcularse Idmax = Vsmax / (R + rd ) = 1 V / (2200 + 5,12) = 0,45 mA .
         Finalmente y yendo al tercer paso del principio de superposición, el valor total de la corriente en el circuito, aquel
que habíamos señalado en la figura I.6., se obtiene como suma (dada la linealización) de ambas componentes; la estática y
la dinámica, o sea:
                               iD = IDQ + id = IDQ + Idmax . sen(ωt) = 5,2 mA + 0,45 mA . sen (ωt)


I.2.- TRANSISTORES BIPOLARES COMO AMPLIFICADORES:
          En general cuando se estudia amplificadores, sobre todo cuando estos no son de potencia es decir cuando manejan
bajo nivel de señal, se los suele interpretar como CUADRIPOLOS, dado que admitiendo cierto error de método de análisis
generalmente bien tolerado, puede considerárselos como un CUADRIPOLO LINEAL y entonces puede aplicarse toda la
batería de herramientas de la Teoría de Circuitos de los Cuadripolos Lineales. Sea la figura I.8., la representación
esquemática de cualquier amplificador como el comentado. En dicho cuadripolo pueden identificarse los terminales de
entrada (i e i’) y los correspondientes de salida (o y o’). Para llevar a cabo los estudios correspondientes es común que se
adopten sentidos de referencia para las corrientes y tensiones en dichos terminales.
                                                               17
                                                                              I - Amplificadores Monoetapa - Polarización

         Así son consideradas positivas a las corrientes entrantes al cuadripolo y también positivas a las diferencias de
potencial tales que hacen mayor (o positivo) al potencial del terminal superior (i y o) respecto del inferior (i’ y o’).
          Conviene ahora realizar una revisión del mecanismo de la amplificación y las partes intervinientes que
obligatoriamente deben estar presentes en todo proceso en donde tenga lugar la amplificación: se trata de un efecto en
donde una SEÑAL O INFORMACIÓN A AMPLIFICAR, provista por una FUENTE DE EXCITACIÓN y aplicada a un
par de terminales o TERMINALES DE ENTRADA del ELEMENTO ACTIVO, ejerce la ACCIÓN DE GOBIERNO del
pasaje de potencia eléctrica provista por LA FUENTE DE ALIMENTACIÓN hacia un CIRCUITO DE CARGA conectado
al otro par de terminales o TERMINALES DE SALIDA DEL ELEMENTO ACTIVO.
         En el elemento activo, para ejercer la acción de gobierno éste debe requerir una energía mucho menor que la que
es capaz de regular o gobernar, con lo que puede proporcionar AMPLIFICACIÓN y la señal o información debe transitar
desde la entrada hacia la salida del amplificador sin que se deforme o distorsione de modo que dicha acción de gobierno se
debe realizar en forma LINEAL.
          En este caso estamos considerando al transistor bipolar como elemento activo y sabido es que el mismo solo
dispone de tres terminales de conexión (emisor-base-colector) para su conexión al circuito, mientras que en la definición
anterior se esta mencionando al par de terminales de entrada y par de salida en su interpretación como cuadripolo.
         La conexión resulta posible haciendo que uno de los tres terminales del transistor bipolar sea COMÚN a los
terminales de entrada y salida, lo que origina las tres CONFIGURACIONES BÁSICAS del amplificador bipolar: BASE
COMÚN: BC ; EMISOR COMÚN : EC y COLECTOR COMÚN: CC.
         El comportamiento lineal en el caso de un transistor bipolar solo puede ser aceptado y con cierto error
generalmente bien tolerado, si se fijan ciertas condiciones de trabajo estático y con una operación dinámica que hemos
llamado bajo nivel o pequeña señal.
          Pero veamos estas configuraciones típicas en las que el transistor bipolar se POLARIZA para que funcione como
AMPLIFICADOR LINEAL. En el circuito de la figura I.9. puede observarse la utilización de un transistor tipo PNP para el
cual es el terminal de BASE (B) el que se ha conectado en forma común a la malla de entrada o de excitación E-B y a la de
salida o de carga C-B, motivo por el cual a la configuración se la denomina BASE COMÚN.
          La juntura inyectora o B-E se polariza en forma directa mediante la fuente VEE y la corriente IE se halla limitada
en el circuito por la presencia del resistor RE . Por otra parte, la juntura colectora o unión B-C se encuentra polarizada en
forma inversa mediante la fuente VCC y su tensión de polarización inversa VBC depende del resistor RC . Como sabemos
esta forma operativa o polarización es necesaria para que el transistor bipolar pueda desempeñarse como amplificador y lo
haga de la forma más parecida a la amplificación lineal.
          En dicho circuito además de los sentidos de referencia de corrientes y tensiones usuales en los cuadripolos (trazo
continuo) y como pocas veces realizaremos a lo largo de este trabajo, se han indicado también los sentidos reales de las que
se pueden medir en el mismo (trazo discontinuo). En lo futuro y salvo aclaración, siempre utilizaremos sentidos de
referencia para el estudio de los circuitos; lo cual significa que si calculada la magnitud correspondiente, la misma arroja un
resultado negativo, el sentido real es opuesto al tomado como referencia. De acuerdo a esta convención, en un transistor
PNP serán consideradas negativas por ejemplo a la corriente de colector (-IC ) o a la tensión base-emisor (-VBE) y positiva
a la corriente de emisor (IE ).
         De acuerdo con la física del transistor bipolar, la corriente de colector esta dada por la ecuación:
                                               IC = hFB . IE + ICBo        (I.6.)
aquí hFB es un coeficiente que toma valores usualmente comprendidos entre 0,95 y 0,99 e ICBo por su parte es la llamada
corriente de portadores minoritarios en la base y por lo tanto fuertemente dependiente de la temperatura en la juntura.


        Para 25 grados centígrados usualmente y para el caso del silicio, ICBo toma valores del orden de los nA, por lo que
puede despreciarse frente al término dependiente de IE , así:
                                      IC = hFB . IE     y por lo tanto     hFB = (IC / IE )     (I.7.)
es llamada GANANCIA ESTÁTICA DE CORRIENTE DE COLECTOR RESPECTO A LA DE EMISOR o también
GANANCIA ESTÁTICA DE CORRIENTE PARA BASE COMÚN.




                                                              18
                                                                                 I - Amplificadores Monoetapa - Polarización




         Si queremos encontrar también una relación entre las corrientes estáticas de colector IC y la de base IB
introducimos la ecuación inherente a la consideración de la primer Ley de Kirchoff en el nodo transistor:
                                                    IE = IC + IB       (I.8.)
y reemplazamos (I.8.) en (I.6.):   IC = hFB . IC + hFB . IB + ICBo ; o bien               IC (1 - hFB ) = hFB . IB + ICBo y
despejando:

          hFB              1                                          hFB                                     1
  IC = ------------ IB + ------------ ICBo        y llamando: hFE = ------------- resulta         (hFE + 1) = ------------ con lo
que:
        1 - hFB          1 - hFB                                       1 - hFB                                1 - hFB

                                                 IC = hFE . IB + (hFE + 1) . ICBo        (I.9.)
Además, si se consideran temperaturas no superiores a las usuales de un ambiente normal, por ejemplo T = 25 ºC el término
dependiente de ICBo se hace despreciable por lo que:
                                             IC = hFE . IB    o bien     hFE = IC / IB
llamándose a esta última GANANCIA ESTÁTICA DE CORRIENTE DE COLECTOR RESPECTO DE LA CORRIENTE
DE BASE o simplemente GANANCIA ESTÁTICA DE CORRIENTE PARA EMISOR COMÚN del transistor.
         Vale la pena aclarar aquí que lo que corresponde a las configuraciones mencionadas son los parámetros (hFE o hFB)
mientras que las ecuaciones analizadas corresponden al transistor bipolar, con independencia de la configuración en que
funcionen.
         Si tomamos como ejemplo una especificación típica encontraríamos que a partir de la hoja de datos
correspondiente al transistor PNP de silicio tipo BC636 se extrae:
                            Para   IC = -150 mA ; VCE = -2 V              resulta:       40 < hFE < 250
          Con respecto a este especificación típica cabe aclarar que en los Manuales, los fabricantes para suministrar
información adoptan para las corrientes y tensiones en los componentes activos la convención o sentidos de referencia de
los cuadripolos, motivo por el cual y según puede comprobarse en las figuras I.9. y I.10., en un transistor PNP tanto la
corriente de colector como la tensión colector-emisor poseen sentidos reales opuestos a los de referencia y en consecuencia
sus valores son negativos.




                                                              19
                                                                              I - Amplificadores Monoetapa - Polarización

        Debe notarse la gran DISPERSIÓN del parámetro hFE que en este ejemplo se ubica entre 40 y 250, o sea que es
de más de seis veces y que resulta una característica típica y propia de la fabricación de los transistores bipolares y que
como veremos más adelante, tiene una influencia notable en la polarización.
          En las figuras I.10. y I.11. se han representado los circuitos elementales correspondientes a las configuraciones de
emisor común (EC) y colector común (CC) también con la utilización de transistores PNP y en donde se han marcado los
sentidos reales de las corrientes y tensiones que se establecen en los mismos.
          Para el caso de transistores del tipo NPN se deben invertir las polaridades de las fuentes de alimentación, de forma
tal que para el BC se tendrá el circuito indicado en la figura I.12. En forma análoga se tendrán los circuitos de las restantes
configuraciones de EC y CC para el caso de utilizar transistores del tipo NPN.




I.2.1.- Características de salida para Emisor Común:
         Para la configuración EC y por medición de los valores de las componentes estáticas de corrientes y
tensiones en el circuito correspondiente, en forma similar a lo relatado para el caso del diodo semiconductor, se
puede trazar el juego de curvas características de colector o de salida para dicha configuración las que típicamente
adoptan un formato similar al que se presenta en la figura I.13.
         En estas curvas características se puede observar la ZONA ACTIVA del transistor como amplificador,
limitada por las ZONA DE CORTE para corrientes IC por debajo de cero, ZONA DE SATURACIÓN para
tensiones VCE por debajo del valor característica VCE(sat) (usualmente comprendido entre unos cientos de mV y
algunos Volt dependiendo del tipo de transistor), la REGIÓN DE RUPTURA de la juntura base-colector debido a
una alta polarización inversa por encima del valor BVCEo y la ZONA LIMITE MÁXIMO DE CORRIENTE (por
encima de ICMAX ).
          Es en la zona activa del transistor donde se cumplimenta la ley representada por la ecuación (I.9.). Se puede
observar que para una dada temperatura (25 ºC), la separación entre curvas para igual cambio de la corriente IB , no
permanece constante a lo largo del eje IC lo cual significa que el parámetro hFE no permanece constante para grandes
variaciones de IC . Puede comprobarse lo dicho si analizamos las especificaciones que suministra el fabricante para
el mismo transistor BC636 que se citara precedentemente, para el cual se suministra una curva de variación del
parámetro en cuestión en función de la mencionada corriente, y cuya forma es similar a la que se transcribe en la
figura I.14.
         En las curvas de la figura I.13. se observa también que dicha familia de curvas de salida poseen una cierta
inclinación o pendiente positiva y definida por la relación:
                                                         ∆ VCE / ∆ IC = ro
que representa a la RESISTENCIA DE SALIDA del transistor para la configuración EC.
                                                  20
                                                                         I - Amplificadores Monoetapa - Polarización

         Asimismo, debe considerarse siempre que cuando trabajamos con un determinado transistor y recurrimos a
la Hoja de Datos proporcionada por su fabricante, para obtener datos de su comportamiento o más específicamente
sus curvas características (si es que se suministran) , lo que el fabricante esta proporcionando son DATOS
ESTADÍSTICOS de la serie de producción de que se trate, por lo que en general nuestro transistor tendrá
características diferentes y del mismo orden de dispersión, respecto a lo que se indica en el Manual.
       En tal sentido cabe remarcar la importante DISPERSIÓN en cuanto al valor del parámetro hFE (recordar el
BC636), que en el caso del silicio, normalmente suele ser del orden de 1 á 3 veces entre el hFEmin y el hFEMAX .
         Finalmente también puede apreciarse que el pequeño valor de IC correspondiente a IB = 0 corresponde al
término (1 + hFE ) . ICBo de la ecuación (I.9.) y expresa la dependencia del funcionamiento del transistor bipolar con
respecto a la temperatura ambiente de trabajo.




I.2.2. - Idealización de las Curvas Características de Salida para EC:
         En consideración a las características recién detalladas y a los efectos de una mejor comprensión del
principio de operación del amplificador bipolar, consideraremos un transistor un tanto ideal que nos permitirá
simplificar una familia de curvas características de salida para EC. La idealización consistirá en suponer:
a) que dentro de la zona activa y para temperaturas normales (25 ºC) IC = hFE . IB pudiéndose efectivamente
despreciar el término ( 1 + hFE ) . ICBo por ser éste no significativo para el silicio y a dicha temperatura. La
consecuencia es que ahora en el transistor idealizado se tendrá IC = 0 para IB = 0.
b) que en igual zona la resistencia de salida del transistor bipolar en EC puede considerarse de valor infinito. Esto
consiste en admitir que la salida del transistor es una fuente de corriente independiente y constante y que las curvas
características de salida en realidad son una familia de rectas horizontales y paralelas entre sí.
c) admitiremos simultáneamente que dentro de la zona activa el parámetro hFE se mantiene constante,
independientemente del valor que se considere de IC , lo cual equivale a suponer que el espaciamiento entre las
diferentes curvas (ahora rectas horizontales), para igual cambio de IB se mantiene constante en todo el ámbito del
plano IC - VCE .
        Bajo la totalidad de dichas suposiciones, las curvas características de salida idealizadas para EC adoptan
una forma similar a las que se representan en la figura I.15. (valores numéricos genéricos).
                                                          21
                                                                          I - Amplificadores Monoetapa - Polarización

I.3. - DETERMINACIÓN DEL PUNTO DE OPERACIÓN ESTÁTICO - FUNCIONAMIENTO DINÁMICO:
         Consideraremos ahora que el transistor bipolar recién idealizado posee efectivamente una ganancia estática
de corriente para emisor común (efectivamente por que el dato se ha obtenido por medición del componente) hFE =
200 y que se trata de un transistor de silicio tipo NPN, siendo éstos los únicos datos disponibles del transistor. Con el
mismo realizamos el circuito indicado en la figura I.16., vale decir que consideraremos un elemental circuito
amplificador emisor común.
         Los restantes componentes del circuito poseen los siguientes valores:
                  VBB = 2,2 V -     VCC = 12 V    -   Vsmax = 1 V    -    RB = 47 KOhm -         RC = 1 KOhm.
         Como del transistor utilizado solo conocemos material, tipo y hFE efectivo para poder llevar a cabo el
análisis del comportamiento del circuito con una interpretación gráfica que nos permita afianzar conceptos,
construiremos la familia de curvas características de salida para EC idealizadas según lo propuesto en el apartado
precedente.
         Dado que VCC = 12 V la tensión VCE sobre el transistor como máximo podrá tomar el valor de 12 V y con la
idea de fabricarnos el plano IC - VCE a nuestra medida, le asignamos la escala numérica al eje de absisas de dicho




plano como para que se pueda representar hasta ese valor. Asimismo, con respecto a la corriente IC , debe notarse
que en el peor de los casos, si se llegara a hacer VCE = 0, el máximo valor que podría alcanzar sería (VCC / RC ) = 12
mA. por lo que con el mismo criterio de poder representar hasta ese valor de IC es que adoptamos el factor de escala
del eje de ordenadas.
         Para una mejor claridad del dibujo, de las infinitas curvas que componen la familia solo identificamos
aquellas que por comodidad, corresponden a los valores de 2, 4, 6, 8, 10, 12 y 14 mA de IC , los que de acuerdo con
el hFE conocido se correlacionan con los valores de IB de 10, 20, 30, 40, 50, 60 y 70 µA, respectivamente. La gráfica
obtenida según este procedimiento se ha representado en la figura I.15.

                                                           22
                                                                           I - Amplificadores Monoetapa - Polarización

        Queremos ahora determinar cual es la forma de operación del transistor en dichas características.
Observamos que al igual que en el caso ya estudiado del diodo semiconductor, en este circuito existen dos fuentes
independientes, una estática y la otra variable en el tiempo o dinámica.
         Ya que en el proceso de idealización al transistor lo hemos linealizado, aplicaremos la teoría de los
circuitos lineales sin necesidad de realizar un planteo y resolución de las ecuaciones diferenciales que hubiese sido
imprescindible considerar para el caso real, que si bien arrojarían un resultado exacto nos apartarían sobre manera
del hecho físico que es nuestro propósito estudiar ahora.
         En tal sentido aplicaremos el principio de superposición ya mencionado, resolviendo primero las
condiciones de trabajo estático, es decir el circuito bajo la acción de las fuentes independientes de corriente continua
(C.C.), para luego hacer lo propio con la fuente dinámica y finalmente considerar la superposición de ambos
efectos.
I.3.1. Punto de Operación Estático Q:
         Sobre el circuito real para el primer paso de superposición procedemos a anular la fuente dinámica (corto
circuito en línea de trazos de la figura I.16.) y consideramos a continuación un circuito auxiliar, equivalente estático
en donde únicamente se podrán analizar las componentes estáticas de las corrientes y tensiones cuyos sentidos de
referencia se han señalado también en la misma figura I.16. Observamos que en dicho circuito equivalente estático
se pueden identificar solo dos mallas independientes, por ejemplo la malla de salida o (I) y la malla de entrada o (II).
Además se puede constatar que ambas mallas incluyen una característica tensión-corriente impuesta por el propio
transistor: (IC - VCE en la malla de salida o (I) e IB - VBE en la malla de entrada o (II)).
         El punto de reposo o punto Q deberá satisfacer simultáneamente todos los condicionamientos que le
impongan esas mallas, dichas características tensión-corriente y todo otro condicionamiento que imponga el
transistor (hFE por ejemplo). Estudiaremos tales condicionamientos progresivamente:
I.3.1.a.- Malla de salida:
        El condicionamiento que impone esta malla lo tenemos en cuenta a partir de la ecuación de la segunda Ley
de Kirchoff, es decir que con los sentidos de referencia adoptados (coincidentes con los que se usan en cuadripolos)
y adoptando un sentido de inspección antihorario (y coincidente con el de circulación de IC ), se tiene:
                                              VCC - IC . RC - VCE = 0

en donde VCC y RC son constantes bien conocidas en el problema de verificación, mientras que IC y VCE son las
variables que se pretenden determinar. Existen dos posibilidades de reescribir esta misma ecuación, según la
incógnita que consideremos como variable independiente, una de ellas es:

                                                       VCC - VCE
                                               IC = ----------------    (I.10.)
                                                            RC

mientras que la otra modalidad nos será de utilidad mas adelante.
        Ya que tenemos una sola ecuación con esas dos incógnitas continuamos incorporando los
condicionamientos ya detallados.


I.3.1.b.- Características de salida para EC del transistor:
        El transistor por su parte, a través de su juego de terminales de C y E impondrá que los pares de valores IC
- VCE satisfagan las leyes de variación que se representan en la familia de curvas características de salida para EC,
curvas éstas que en forma idealizada hemos obtenido en la figura I.17. En otras palabras, el transistor exige que el
punto de trabajo se encuentre ubicado en algún punto perteneciente al plano IC - VCE .
         Con el objeto de hallar dicho punto consideramos ambos condicionamientos simultáneamente vinculando la
ecuación (I.10.) con la gráfica de la figura I.17. Precisamente la representación gráfica de dicha ecuación en el
mencionado plano nos lleva a la forma de una recta, cuya pendiente es negativa e igual a (-1/RC) para cuyo trazado
determinamos, por ejemplo, los puntos de intersección con los ejes de coordenadas. Así con la ecuación (I.10.), para
el punto de cruce con el eje de ordenadas o punto A:

                                                              23
                                                                            I - Amplificadores Monoetapa - Polarización

                  VCEA = 0 ; por lo que la corriente ICA = VCC / RC = 12 (V) / 1 . 103 (Ohm) = 12 mA
mientras que para el punto B de cruce con el eje de absisas:
                                    ICB = 0 ; entonces la tensión debe ser          VCEB = VCC = 12 V
        Luego de ubicados ambos puntos en la figura I.17., a la recta que los determina (en los cruces con los ejes
de coordenadas) se la denomina RECTA DE CARGA ESTÁTICA - R.C.E.
         Lo que se esta haciendo al combinar el simultáneo cumplimiento de las condiciones que imponen la
característica de salida para EC del transistor y la de la malla de salida es, gráficamente, LIMITAR a los infinitos
puntos del plano IC - VCE donde se definen las características del transistor, de manera que solo aquellos que
simultáneamente pertenezcan a la R.C.E. podrán ser posibles puntos Q, es decir que EL PUNTO DE OPERACIÓN
ESTÁTICO - Q DEBE PERTENECER A LA R.C.E.
         La definición del mismo sobre la R.C.E. surge de considerar los restantes condicionamiento.
I.3.1.c.- Malla de Entrada:

        También en este caso el condicionamiento puede ser considerado por la ecuación de la malla de entrada.
Según la segunda Ley de Kirchoff:
                                         VBB - IB . RB - VBE = 0

en donde VBB y RB son constantes bien conocidas mientras que VBE e IB hasta ahora las incógnitas que
pretendemos encontrar. Esta ecuación puede reescribirse como:

                                                        VBB - VBE
                                                  IB = ---------------       (I.11.)
                                                            RB
I.3.1.d.- Característica B - E:
         La juntura B - E por su parte impone la condición de que la tensión VBE y la corriente IB se encuentren
vinculadas a través de la característica del diodo B - E polarizado en directo, cuya curva es totalmente análoga a la
representada en la figura I.4. La única diferencia sería que en el caso del transistor, se podrían definir una familia de
curvas similares, cuyo parámetro sería la tensión VCE ya que existe una leve dependencia en el comportamiento del
diodo B - E y la polarización inversa de la otra juntura. Sin embargo, aún considerando esta dependencia, el ámbito
de variación de la tensión VBE para corrientes IE de bajo nivel siempre se mantiene en el entorno de 0,6 á 0,7 V en el
caso del silicio (0,2 V en el germanio).
         Un razonamiento similar al descripto para combinar las condiciones detalladas en I.3.1.a y en I.3.1.b nos
llevaría a definir una RECTA DE ATAQUE, tal como se representara en la misma figura I.4. con aclaración que
ahora al tratarse de la recta definida por la ecuación (I.11.) su ordenada al origen sería ahora (VBB / RB ) y el cruce
con el eje de absisas VBB , mientras que su intersección con la curva nos estaría dando la única solución que
simultáneamente satisface ambos condicionamientos.
         Pero para este caso, al combinar las condiciones y en atención a que no es común que los fabricantes
proporcionen las curvas características del diodo B - E (mucho menos la familia para distintos VCE ) y debido al
relativamente pequeño espectro de variación de la tensión VBE alrededor de la tensión de umbral (que llamaremos
VBEu = 0,7 V en el silicio y 0,2 V en el germanio) resultará igualmente aproximado pero mucho más simple el
tomar como valor para VBE a dicha tensión de arranque o de umbral VBEu .
         Con ello la ecuación (I.11.) se simplifica a:
                                                                 VBB - VBEu
                                                          IBQ = -----------------       (I.11’.)
                                                                      RB
y entonces, para los valores numéricos del circuito de la figura I.16. se tiene: IBQ = (2,2 - 0,7) / (47 . 103) = 30 µA.
         El paso restante que falta considerar es la vinculación entre las características de entrada y las de salida
establecida por el propio transistor a través de la ecuación (I.9.) idealizada (ICBo = 0 para T = 25 º C), vinculación
ésta que se tuvo en cuenta al construir la familia de curvas características de salida para EC. Ello equivale
gráficamente a seleccionar entre aquellas curvas a aquella cuyo parámetro responde al valor de IBQ = 30 µA recién

                                                            24
                                                                        I - Amplificadores Monoetapa - Polarización

calculado, la que al interceptar a la R.C.E. determina el punto de trabajo estático Q que por ello satisface todos los
condicionamientos analizados simultáneamente.




         Tal como se observa en la figura I.17. los valores correspondientes a las coordenadas de dicho punto Q nos
proporcionan la solución al problema de análisis de la polarización del transistor, encarado en el primer paso del
principio de superposición, permitiéndonos predecir un funcionamiento como amplificador (dentro de la zona
activa):
                                            ICQ = 6 mA     y   VCEQ = 6 V


ya que, al ser VCEQ < BVCEo se halla fuera de la zona de ruptura, dado que ICQ > 0 está fuera de la zona de corte, en
razón de que VCEQ > VCE(sat) también se encuentra fuera de la zona de saturación y debido a que ICQ < ICMAX el
transistor trabaja en una región donde el hFE despliega sus mejores valores.
I.3.2. - Análisis del Funcionamiento Dinámico:
         Sin dejar de considerar dicha forma de operación estática del transistor, pasamos ahora a cuantificar las
componentes dinámicas que se estudian en el segundo paso del principio de superposición, por lo que a partir del
circuito original, anulamos ahora las fuentes de alimentación o estáticas y construimos así el circuito equivalente
para la señal o circuito equivalente dinámico, tal como se representa en la figura I.18.
        También ahora tenemos un circuito con dos mallas independientes (entrada y salida) y el transistor, solo que
al contener una fuente de tensión independiente variable en el tiempo en dicho circuito se desarrollarán las
componentes dinámicas de las corrientes y tensiones, las que resultarán de considerar los condicionamientos que
imponen mallas y transistor de manera muy similar a lo realizada para las componentes estáticas.
         En tal sentido, y tal como ya lo hiciéramos con el diodo semiconductor, la linealización del transistor nos
permite caracterizar a su diodo B - E a través de la resistencia dinámica de este diodo, que para esta configuración
del transistor (EC) representa la RESISTENCIA DE ENTRADA DEL TRANSISTOR EN EMISOR COMÚN con

                                                         25
                                                                                   I - Amplificadores Monoetapa - Polarización

su correspondiente parte ohmica y su resistencia de juntura b-e (rb + rbe ). Dado que para el calculado valor de
corriente ICQ aproximadamente igual a IEQ (bajo) predomina la resistencia de juntura, dicha resistencia de entrada es
posible determinarla de manera similar a lo visto con anterioridad, es decir:

                     (VBE /VT )                                                           (VBE /VT )                         dIB
I E = I C = IS . e                y como IB = IC / hFE      se tendrá: IB = (IS / hFE ) . e          luego              gbe = -------
                                                                                                                                 dVBE
                      gbe = IBQ / VT          y    rbe = VT / IBQ = (25 . 103) / ( 30 . 10-6) = 833 Ohm

       Entonces el circuito equivalente dinámico de entrada linealizado se representa en la figura I.19. En él, las
componentes dinámicas resultarán:

                      ib = vs / (RB + rbe )   y como en nuestro caso RB >> rbe              y   vs = VSmax . sen (ωt)

      ib = Ibmax . sen (ωt) en donde Ibmax = VSmax / RB = 1 (V) / (47 . 103 )(Ohm) = 20 µA aproximadamente.

por su parte, la tensión de entrada al transistor amplificador:

                                                  vbe = Vbemax . sen (ωt)         (I.12.)

con                                     Vbemax = Ibmax . rbe = 20 . 10-6 . 833 = 16,7 mV

          Así en atención a la idealización del transistor, en la malla de salida dinámica también resultará                            ic
= hFE . ib una corriente con forma de señal senoidal:

                         ic = Icmax . sen (ωt) = hFE . Ibmax . sen (ωt)     con      Icmax = 200 . 20 . 10-6 = 4 mA

y planteando la ecuación de esta malla dinámica:

                                        vce + ic . RC = 0       o bien:      ic = -vce / RC         (I.13.)

la tensión de salida del circuito amplificadorserá:

                       vce =- ic .RC    también senoidal cuya         Vcemax = Icmax RC = 4.10-3 .103 = 4 V

                                                  vce = -Vcemax . sen (ωt)        (I.14.)

         Corresponde ahora pasar al tercer paso del principio de superposición en donde hallaremos las componentes
totales de las corrientes y tensiones, las que por la linealidad impuesta surgen de la suma de la componente estática
más la componente dinámica. Así en la malla de entrada se tendrá:

                      iB = IBQ + ib = IBQ + Ibmax . sen (ωt) = 30 (uA) + 20 (uA) . sen (ωt)               (I.15.)

                      vBE = VBEu + vbe = VBEu + Vbemax . sen (ωt) = 0,7 (V) + 0,0167 (V) . sen (ωt)

mientras que en la malla de salida:

                      iC = ICQ + ic = ICQ + Icmax . sen (ωt) = 6 (mA) + 4 (mA) . sen (ωt)             (I.16.)

                      vCE = VCEQ + vce = VCEQ - Vcemax . sen (ωt) = 6 (V) - 4 (V) . sen (ωt)                  (I.17.)

I.3.3. - Interpretación gráfica del funcionamiento dinámico del Amplificador EC:

         Esta interpretación se llevará a cabo sobre las mismas curvas características de salida para EC de la Figura
I.17., en donde en un paso previo ya se halló el punto de funcionamiento estático Q, con el objeto de tener en cuenta
el condicionamiento que impone el transistor ahora en lo que respecta al funcionamiento dinámico. Para tal fin,

                                                                 26
                                                                        I - Amplificadores Monoetapa - Polarización

sobre dichas curvas dibujaremos también el condicionamiento que impone la malla de salida dinámica, representado
a través de la ecuación (I.13.). Esta tarea la realizamos en una nueva gráfica incluida en la figura I.20.

         La ecuación (I.13.) representada en el plano de las características de salida de EC de la figura I.20.
nuevamente arroja como resultado una recta. En nuestro ejemplo la pendiente de esta nueva recta resulta también (-
1/RC ) (Por tratarse de un circuito simplificado. Como veremos en general difiere de la pendiente de la R.C.E.).
Dicha recta contiene a todos los posibles puntos de funcionamiento dinámicos, vale decir representa a la señal, y
como un valor particular de señal corresponde a aquellos wt = 0, 180º, 360º, en que la función seno es cero (es decir
señal nula), esta nueva recta debe contener también al punto Q.




       Entonces como son conocidos un punto y la pendiente es posible trazar dicha recta. A la recta así hallada se
la denomina RECTA DE CARGA DINÁMICA - R.C.D. (que en este ejemplo y por simplicidad del circuito

coincide con la R.C.E.) y los puntos contenidos en ella son los únicos que satisfacen simultáneamente los
condicionamientos del transistor y de la malla de salida dinámica del circuito. Dichos puntos se definirán como
intersección de la R.C.D. con las curvas que se irán desarrollando para cada valor instantáneo del valor total de la
corriente de base iB .

         Como puede observarse en el primer cuadrante de la figura I.20. se ha procedido a representar
esquemáticamente a dicho valor total iB dado por la ecuación (I.15.). mediante la función senoidal de amplitud Ibmax
= 20 µA montada sobre la componente continua IBQ = 30 µA. Para cada instante se tendrá un valor determinado de iB
y para el mismo puede imaginarse la recta horizontal correspondiente (que no se dibuja para mayor claridad de la
representación), y su correspondiente intersección con la R.C.D.

          De la totalidad de dichos puntos se han identificado los llamados M y N que respectivamente corresponden
a los instantes de tiempo en que sen (ωt) = 1 y -1 y arrojan como resultado el máximo y mínimo valor total iB  (iBM
= 50 µA e iBN = 10 µA) y por ello llamados puntos de máxima excursión hacia saturación y hacia el corte.
                                                         27
                                                                          I - Amplificadores Monoetapa - Polarización


         La proyección de los puntos de intersección instantáneos sobre la R.C.D. sobre el segundo y cuarto
cuadrante nos determinan las formas de señal de las componentes dinámicas de ic y vce montadas, respectivamente,
sobre las componentes de continua ICQ y VCEQ que respetan entonces las funciones de los valores totales iC y vCE
dados por las ecuaciones (I.16.) y (I.17.).

         Puede comprobarse que debido a la linealización impuesta por la idealización del transistor las componentes
de señal obtenidas a la salida del amplificador (ic y vce ) resultan de idéntica forma (senoidal) con respecto a la señal
de entrada a amplificar (vs ). Solo corresponde destacar el cambio de fase de 180º en la tensión de salida vce
comparada con respecto a la corriente o tensión de entrada (ib o vbe ), lo cual se expresa diciendo que EL
AMPLIFICADOR EMISOR COMÚN PRODUCE UNA INVERSIÓN DE FASE EN LA TENSIÓN
AMPLIFICADA.

I.4. - COEFICIENTES DE AMPLIFICACION:

         A los efectos de cuantificar la calidad amplificadora del circuito estudiado se pueden definir coeficientes de
amplificación tanto de la tensión como de la corriente, evaluando la relación entre las amplitudes de la salida y las de
entrada tal como se detalla a continuación:

                                                    vce      -Vcemax         -4
Amplificación de Tensión del Transistor en EC : AV = ------- = ----------- = ---------- = -236
                                                      vbe       Vbemax       0,0167

                                                      vce     -Vcemax        -4
Amplificación de Tensión del Amplificador EC : AVs = ------ = ----------- = ------- = -4
                                                       vs       Vsmax         1

                                                           ic       Icmax         4 (mA)
Amplificación de Corriente del Amplificador en EC : AI = ------ = ----------- = -------------- = hFE = 200
                                                  ib      Ibmax       0,02 (mA)

                                                         Icmax . Vcemax
Amplificación de Potencia del Transistor en EC : AP = --------------------- = AI .(-AV ) = 200 . 236 = 47200
                                                         Ibmax . Vbemax

         El último coeficiente calculado muestra la capacidad amplificadora del elemento activo transistor bipolar.
La disminución del coeficiente de amplificación de tensión entre la ganancia del transistor en EC (AV ) y la ganancia
de la etapa amplificadora EC (AVs ) se debe a lo elemental del circuito, sobre todo en la malla de excitación al
contener al generador de excitación de tensión (vs ) en serie con una alta resistencia (RB ).


I.5. - INFLUENCIA DE LA DISPERSIÓN DE FABRICACIÓN:

          En los Apartados precedentes pudo comprobarse el funcionamiento de un circuito amplificador bipolar en
la configuración emisor común. La idealización del transistor permitió una mayor simplicidad en el estudio para
facilitar su comprensión.

          A partir de ahora comenzaremos a quitar hipótesis simplificadoras de manera de aproximarnos al hecho real
pero sin modificar la metodología empleada para el estudio. En tal sentido y en primer lugar comenzamos por
desidealizar parcialmente al transistor tomando en cuenta que su fabricación, a pesar de los avances tecnológicos y
especialmente en la electrónica de los componentes discretos, es fuertemente afectada por la dispersión, hecho éste
que, tal como lo manifestáramos con anterioridad se evidencia en que para transistores bipolares de igual tipo y hasta
de la misma serie de fabricación el parámetro hFE varía típicamente entre 1 y 3 veces. Frente a este hecho, cómo se
verá afectada la operación del circuito amplificador que acabamos de estudiar?

        Para responder este interrogante vamos ha reexaminar la operación de dicho circuito amplificador
suponiendo que por alguna razón fue necesario reemplazar al transistor por otro, del mismo tipo y de la misma serie

                                                           28
                                                                          I - Amplificadores Monoetapa - Polarización

de fabricación, solo que por efectos de la dispersión, el nuevo componente presenta un hFE (también efectivo;
porque lo obtenemos por medición) diferente al anterior, por ejemplo hFE = 300 (200 era el valor anterior del
transistor reemplazado). Aclaramos que el resto del circuito no se cambia en absoluto.

         Para posibilitar el nuevo análisis debemos reconstruir las curvas características de salida de EC idealizadas
y correspondientes al nuevo transistor. Ello lo concretamos en la figura I.21., en donde además, al tener en cuenta
que la malla de salida del circuito no ha cambiado, representamos la R.C.E. que al igual que la del caso anterior
estará pivoteando en el valor VCC = 12 V (punto B) y continuará cortando al eje de ordenadas en                    ICA
= VCC /RC = 12 mA. (punto A).

         Dado que tampoco ha cambiado la malla de entrada del circuito y se continua operando con un transistor de
silicio NPN cuya tensión de umbral del diodo base - emisor sigue siendo VBEu = 0,7 V , la corriente estática en dicha
malla continúa siendo IBQ = 30 mA., lo cual constituye una particularidad del circuito estudiado, particularidad ésta
que destacamos diciendo que dicho circuito POLARIZA CON CORRIENTE DE BASE CONSTANTE (IBQ ).

         En la figura I.21. además de la familia de curvas del nuevo transistor se han dejado impresas también las
que correspondían al transistor reemplazado con un trazo mas tenue y con fines de comparación. De dicha
comparación se puede notar que una dispersión en el sentido de producir un hFE mayor, gráficamente se manifiesta
como si la familia de curvas se desplazara hacia arriba, aumentando la separación entre cada una de dichas curvas.

         Como consecuencia de todo ello ahora ICQ = hFE . IBQ = 300 . 30 . 10-6 = 9 mA y por lo tanto ahora VCEQ
= 3 V.

         Con el mismo objetivo de comparación en la misma figura I.21. se ubicó la posición que respetaba el punto
Q para el transistor original concluyéndose que el efecto de la dispersión como la considerada es el corrimiento del
punto desde la posición Q hasta una nueva llamada Q’, en el sentido de corrientes crecientes. Todo pasa como si el
punto de operación estático hubiera recorrido por la R.C.E. la distancia comprendida entre Q y Q’ por efectos de la
dispersión de hFE .

        Pese a ello sin embargo y todavía sin considerar a la señal, ninguna otra cosa puede agregarse ya que el
nuevo Q’ continua ubicado en la zona activa, es decir que el transistor podrá continuar realizando el efecto de la
amplificación.

         Introduciendo ahora la señal de excitación, de igual amplitud a la que se aplicaba con el otro transistor (1
V) se observa que por introducirnos en la zona de saturación durante una fracción del semiciclo positivo de la
excitación, la señal a la salida del amplificador, tanto ic como vce , se ven recortadas y el circuito amplificador deja
de funcionar correctamente ya que produce una enorme deformación de la señal amplificada. Sacamos como
conclusión que ello se debe al aumento del parámetro hFE que en el circuito de polarización que estamos estudiando
produce un desplazamiento hacia arriba del punto Q sobre la R.C.E.




                                                          29
                                                                      I - Amplificadores Monoetapa - Polarización




         Si el hFE del transistor reemplazante hubiera sido menor al del transistor original solo se observaría una
disminución de la excursión, o sea de la señal de salida, lo cual significa una disminución de los coeficientes de
amplificación. Si deseara visualizarse un recorte por invasión de la zona de corte debe incrementarse el nivel de
excitación de modo que Ibmax supere los 30 µA en nuestro ejemplo.




                                                        30
