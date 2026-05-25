                                                                III - Transistores Unipolares - Polarización y Bajo Nivel


punto del canal, dado el formato de las mismas (punto T). De acuerdo con el análisis precedente:

                                                      VGCT = VGS - VCST

             Pero cuando esto ocurre, la polarización inversa debe ser: VGCT = Vp y dada la proximidad del punto
            T con la zona de intensificación N+ del terminal de Drenaje que permite admitir: VCST = VDS , todo
            ello nos permite inferir que alcanzado el estrangulamiento o bloqueo del canal en un punto se debe
            cumplir que:

                                                      VDS = VGS - Vp             (III.1.)

         A partir de esta situación si se continúa aumentando la tensión VDS la corriente ID no se incrementa
apreciablemente debido a que se ha alcanzado la saturación o bloqueo del canal, es decir que no se dispone de
portadores suficientes para permitir efectivizar tal aumento. Aumentando VDS por encima del valor de la condición
establecida por la ecuación (III.1.) lo único que ocurre es que se incrementa la movilidad de los portadores
mayoritarios en el canal pero no el número de ellos.

        Es justamente en esta condición de funcionamiento, es decir con:

                                                      VDS > [( VGS - Vp ) > 0 ]             (III.2.)

como se trabaja con el JFET como amplificador, ya que como veremos en esta forma puede proveer amplificación
con una transferencia lo mas parecida a la transferencia lineal..

          Las distintas condiciones de funcionamiento del JFET (para canal N) se pueden describir matemáticamente
mediante un conjunto de ecuaciones que son solo válidas en una región de operación y que, en términos de valores
totales se describen seguidamente:

        1) iG = 0 para todo vGS < + 0,5 Volt (polarización no directa de la juntura G-canal)                   (III.3.)

        2) iD = 0 si (vGS - Vp ) < 0 (o sea vGS < Vp - con Vp negativo para los JFETs de Canal N)               (III.4.)

        3) iD = K .[ 2 (vGS - Vp ) . vDS - vDS2 ]   para todo       VDS < [( VGS - Vp ) > 0 ]                  (III.5.)

             que corresponde a la ZONA DE RESISTENCIA CONTROLADA POR TENSIÓN.

        4) iD = K . (vGS - Vp )2 para todo     VDS > [( VGS - Vp ) > 0 ]                                      (III.6.)

               ZONA DE CANAL ESTRANGULADO                       o    ZONA DE TRABAJO COMO AMPLIFICADOR
LINEAL.
           Notar que en esta zona ID es constante independientemente de cuanto varíe vDS .

          La situación esquematizada en la figura III.5.b.) y descripta por la ecuación (III.5.) expresa que en dicha
región la función iD = f (vDS ) se encuentra compuesta por una parte lineal y otra del tipo parabólica o cuadrática
que se resta a la primera, es decir que gráficamente dicha función puede interpretarse tal como se muestra en la
figura III.7.

        La composición de ambas partes adopta la forma típica de las curvas de drenador o de salida del JFET en la
configuración fuente común tal como la proporcionan sus fabricantes para un entorno de variación desde
vDS = 0 hasta vDS = (vGS - VP), es decir para la zona de resistencia controlada por tensión

         Pero la misma figura III.7. muestra que a partir del valor vDS = (vGS - VP) al alcanzarse la condición de
canal bloqueado en un punto, a medida que vDS crece la corriente se mantiene constante, en un valor descripto por la
ecuación (III.6.) y gráficamente representada por una recta horizontal, tratándose ahora de la zona de trabajo como
amplificador lineal. En esta última ecuación, si además se impone la condición de un vGS = 0, la corriente de drenaje
para tensión compuerta-fuente nula resultará:
                                                                                    IDSS
                                                         126
                                                                    III - Transistores Unipolares - Polarización y Bajo Nivel

                                   IDSS = K . (-VP )2          y por lo tanto         K = --------       (III.7.)
                                                                                         VP2
luego, la ecuación (III.6.) también puede describirse como:




                                                      IDSS                                                  vGS
para todo VDS > [( VGS - Vp ) > 0 ] se tiene       iD = ------- . (vGS - Vp )2          o bien iD = IDSS . ( 1 - ------ )2
(III.8.)
                                                        VP2                                                   VP

que es la condición como debe hacerse funcionar al transistor para que opere como amplificador lineal.

         En la práctica la constitución física del JFET no es tan simple como la analizada debido a la imposibilidad
de realizar la implantación de las dos zonas P+ de compuerta en ambos lados del bloque semiconductor. Su
constitución física vista en una sección transversal suele ser la indicada en la figura III.8. En realidad para ganar
mayor superficie, dicha sección transversal se prolonga en una mayor longitud tal como se indica en la misma figura
cuando se muestra al bloque semiconductor como estructura de tres dimensiones.

         Se puede observar que las expresiones (III.5.) y (III.6.) dependen del valor que adopte la tensión vGS por lo
que haciendo variar dicho parámetro, en lugar de una sola curva como se obtuvo en la figura III.7. se obtendrá una
familia de curvas tal como la que se representa en la figura III.9. En dicha figura se representa una familia típica de
curvas de salida del JFET y se observa en la misma que en la zona de tensiones VDS tales que en conjunto con VGS
hacen alcanzar la tensión de ruptura por avalancha de la juntura compuerta - canal se produce una escapada de la
corriente de salida (ID ), efecto este siempre destructivo y que por lo tanto no debe ocurrir en una operación normal
del JFET.

         Por su parte en la figura III.10. se representa una característica de transferencia del JFET para la condición
de canal bloqueado en un punto, Dicha condición de funcionamiento se halla indicada sobre las características de
salida por medio de la función tipo parabólica dibujada en línea de trazos. Tal línea marca el límite impuesto por la
condición:


                                                              127
                                                                   III - Transistores Unipolares - Polarización y Bajo Nivel

                                               VDS > [( VGS - Vp ) > 0 ]

en consecuencia entre dicha línea punteada y la zona de ruptura o avalancha de compuerta se desarrolla la ZONA
ÚTIL de trabajo del JFET COMO AMPLIFICADOR LINEAL, zona esta a su vez limitada por el eje de ID = 0 (o
ZONA DE CORTE) y para este tipo de FET por la zona de corriente máxima establecida por la corriente IDSS .




          Si bien todo lo precedentemente descripto se refiere a un JFET de canal N, el principio de funcionamiento y las
características típicas para un canal P son totalmente análogas . En este caso el sustrato base del semiconductor será del tipo
N+ lo mismo que las regiones de compuerta, mientras que el canal se desarrollará en una región semiconductora
impurificada levemente del tipo P. En consecuencia, con los sentidos de referencia adoptados, para un JFET de canal P la
tensión de bloqueo de canal resultará un valor positivo y la corriente ID será una magnitud negativa y en lo relativo a la
simbología, el canal P se identificará con el sentido inverso en la flechita dibujada sobre el terminal de compuerta.

III.3.- REVISIÓN DEL PRINCIPIO DE FUNCIONAMIENTO DE LOS MOSFETs:

          Como ya se mencionara anteriormente, este tipo de FETs se puede dividir a su vez en dos grandes grupos,
aquellos denominados de Canal Permanente y los otros reconocidos como de Canal Inducido.
          La constitución física de este tipo de dispositivos es naturalmente muy diferente a los JFETs recién analizados.
Particularmente en los MOSFETs de Canal Permanente (uno del tipo N por ejemplo) el mismo se encuentra realizado sobre
una pastilla o sustrato del tipo P, en el que se realiza una difusión N de carácter superficial en una de las caras de dicha
pastilla, que genera un canal de tales características. En los extremos de la citada pastilla (y de la citada difusión) y por
medio de sendas difusiones mucho más profundas y más contaminadas se realizan regiones N+ sobre las que se llevan a
cabo las conexiones metálicas de los terminales de drenaje (D) y fuente (S).

          Sobre el canal superficial ya mencionado se realiza la deposición de una delgada capa de dioxido de silicio y
sobre esta última se dispone una nueva capa metálica realizada en aluminio, en donde se toma el terminal correspondiente a
la compuerta (G). En la cara opuesta del sustrato se ejecuta una nueva metalización sobre la que se conecta el terminal de
sustrato (B) (o bien G2 ). En la figura III.11. se representa dicha disposición física y además se indica la distribución de la
zona de transición resultante de la desaparición de portadores mayoritarios en la juntura PN en equilibrio, zona en la cual
únicamente restan los átomos fijos cargados.

         Si aplicamos una polaridad negativa a la compuerta G1 , cuya capa metálica se comporta como una placa de un
capacitor de placas paralelas, formado por el Si O2 como dieléctrico entre la anterior y el semiconductor tipo N, se llevará a
cabo un reacomodamiento de cargas eléctricas produciéndose una acumulación de cargas positivas en el canal superficial N


                                                             128
                                                                   III - Transistores Unipolares - Polarización y Bajo Nivel

a consecuencia de un vaciamiento de los portadores mayoritarios en el canal N o sea electrones, aumentando así la
resistencia del canal y disminuyendo uniformemente el ancho efectivo del mismo.

          Si aumentamos la VG (negativamente para un canal N) llegará un cierto valor, que volvemos a llamar "tensión de
bloqueo de canal" (VP ), para la cual el canal desaparece totalmente y no puede establecerse una corriente entre S y D; el
transistor se encuentra en funcionamiento a canal bloqueado o al corte. Una polaridad positiva aplicada a la compuerta
producirá un efecto contrario al relatado, es decir reforzará la cantidad de portadores mayoritarios del canal disminuyendo
la resistencia de dicho canal entre S y D.

          Si se aplica una polaridad positiva al terminal de D por efecto de que dicha tensión interactua en la polarización
de la juntura canal-sustrato, se estará reforzando la zona de transición en la región cercana a la zona neutra de drenaje, es
decir dicha polarización será más intensa en la región cercana al terminal de D, produciéndose una distribución no
uniforme de cargas fijas, con mayor densidad de ellas en la zona cercana a D, tal como se aprecia en la figura III.12.




          Es posible admitir entonces que mediante una combinación de valores de las tensiones vGS y vDS puede lograrse el
estrechamiento del canal en un punto, tal como ocurría en el JFET. Logrado el bloqueo del canal en un punto y establecida
la corriente entre S y D, a partir de allí si se continua aumentando vDS la corriente permanece constante ya que se repite el
efecto estudiado para los JFETs, es decir no puede aumentar debido a la falta de portadores en el canal, lo único que logra
dicho aumento es incrementar la velocidad con que los portadores mayoritarios en el canal N (electrones) pasan del canal a
la región N+ de drenaje.
          El campo eléctrico que ejerce la acción de gobierno de la corriente iD es resultante de la acumulación de cargas
fijas generadas en este transistor por dos efectos simultáneos: el de la zona de transición de una juntura PN canal-sustrato
polarizada en forma inversa y el de un condensador cargado.

          Dado que su principio de funcionamiento es tan similar al de los JFETs, las ecuaciones físico matemáticas que
describen el funcionamiento de estos dispositivos son totalmente coincidentes con las de los JFETs, con la sola excepción
que ahora, la tensión de polarización de compuerta puede ser tanto negativa (Modo de Trabajo: de VACIAMIENTO) como
positiva (modalidad: DE REFUERZO) mientras que la corriente de compuerta resulta nula (en realidad del orden de los
nA) dado que la aislación del capacitor MOS es excelente.

           Debido a la reducida dimensión o espesor de la capa de Si O2 , dado el efecto de ruptura dieléctrica, existe una
limitación en el valor de la tensión vDS que rara vez puede superar los 20 o 25 v. Las curvas características de salida (en
configuración fuente común y las correspondientes de transferencia para canal estrangulado se presentan en las figuras
III.13. y III.14.

          En cuanto a los MOSFETs de canal inducido (tipo N) simplemente diremos que se trata de una estructura similar
a la detallada para los de canal permanente, solo que en este caso no se efectúa la difusión de material N en la superficie del
sustrato entre las regiones N+ de S y D. Así, si graficamos la concentración de portadores mayoritarios en función de la


                                                             129
                                                                 III - Transistores Unipolares - Polarización y Bajo Nivel

profundidad en el sustrato (x) para una situación de equilibrio térmico, se tendrán las funciones indicadas en la figura
III.15. con línea de trazos.

         Si mas tarde se aplica una pequeña polaridad positiva (vGS > 0) a la compuerta, por efecto de la carga del
capacitor MOS se produce un aumento de la concentración de portadores minoritarios en la zona superficial del sustrato,




así como una disminución de la concentración de los mayoritarios, tal como se indica en la misma figura III.15 pero ahora
con trazo continuo.

         Incrementando luego la tensión de polarización positiva de compuerta, la concentración superficial de portadores
que originalmente eran minoritarios pasan a superar a los valores de los originalmente mayoritarios lográndose la llamada
INVERSIÓN DEL TIPO DE SEMICONDUCTOR, tal como se indica en el gráfico de la figura III.16., hecho este que se
produce desde la superficie de la pastilla, hasta una profundidad x1 .

          Si un potencial positivo interactua en drenaje, el mismo tiende a vaciar de portadores la zona del canal inducido
cercana al drenaje, pudiéndose lograr el bloqueo del canal en forma similar a lo ya descripto, en un punto. En estos
dispositivos sin polarización positiva (canal N) sobre el terminal de compuerta, la corriente de drenaje o corriente en el
canal resulta nula ya que tal canal no existe o bien que la cantidad de portadores existentes es despreciable. Como su




                                                           130
                                                                   III - Transistores Unipolares - Polarización y Bajo Nivel




denominación lo indica, para que pueda establecerse dicha corriente se deben inducir portadores en el canal, vale decir que
se debe formar el canal.

         Llamaremos VT a la tensión necesaria aplicada a la compuerta, tal que permita el establecimiento de la corriente
iD (tendría un significado similar a la tensión de umbral o de arranque de una juntura PN). Así, las ecuaciones que
representan aproximadamente dichos mecanismos son:

         1) iG = 0         (III.9.)

         2) iD = 0      para todo     vGS < VT          (para Canal N VT es un valor positivo)       (III.10.)

         3) iD = B . [ 2 (vGS - VT ) . vDS - vDS2 ]     para todo     VDS < [( VGS - VT ) > 0 ]     (III.11.)

             que corresponde a la ZONA DE RESISTENCIA CONTROLADA POR TENSIÓN.

         4) iD = B . (vGS - VT )2     para todo       VDS > [( VGS - VT ) > 0 ]                      (III.12.)

            ZONA DE CANAL ESTRANGULADO o ZONA DE TRABAJO COMO AMPLIFICADOR LINEAL.
            Notar que en esta zona ID es constante independientemente de cuanto varíe vDS .

         Al igual que la constante K de las anteriores ecuaciones, B depende de la resistividad del semiconductor base, de
las concentraciones de impurezas de las difusiones y de las dimensiones en que se establece el canal. Mientras en los JFETs
y en los MOSFETs que son capaces de funcionar en modo de vaciamiento la constante K queda definida por los parámetros
IDSS y VP , dado que en los MOSFETs de canal inducido iD = 0 para vGS = 0 ya no tiene sentido la definición de IDSS , la
constante B solo puede definirse prácticamente por medición de algún punto característico de trabajo.

          Atento a tales condiciones de funcionamiento los MOSFETs de canal inducido presentan las curvas características
de salida y de transferencia que se representa en las figuras III.17. y III.18.

III.4.- LIMITACIONES EN LA TRANSCONDUCTANCIA DE LOS JFETs:

         Según quedó expresado, la principal desventaja de los FETs frente a los transistores bipolares era que presentaban
una menor conductancia de transferencia gm. A fin de establecer una rápida comparación de valores típicos,
consideraremos por un lado a un transistor bipolar trabajando en un punto de reposo de 5 V - 10 mA., para el cual, como es
ya conocido gm = 40 . ICQ , o sea gm = 400 mA/V.



                                                             131
                                                                         III - Transistores Unipolares - Polarización y Bajo Nivel

          Por otro lado consideraremos el caso de un FET capaz de trabajar en vaciamiento, cuyas características son las de
un IDSS = 10 mA y VP = -3 V, tal que operando a canal estrangulado posee una VGSQ = 0 V y por lo tanto
IDQ = IDSS = 10 mA.

         Partiendo de su definición::             d iD                                                                       vGS
                                           gm = ---------           y recordando que según (III.8):       iD = IDSS . ( 1 - ------- )2
                                                 d vGS                                                                       VP

luego, efectuando la operación derivada:                     IDSS               vGS
                                                gm = (-2 . ---------) . ( 1 - ---------)        (III.13.)
                                                              VP                VP
finalmente introduciendo la misma (III.8):
                                                             IDSS          IDQ
                                                gm = (-2 . ---------) . ( ---------)1/2      (III.13'.)
                                                              VP           IDSS

por lo tanto, para el mismo punto de reposo del bipolar:
                                                                            10-2
                                                                gm = (-2 . -------- ) = 6,66 mA/V
                                                                             -3




pudiéndose constatar la gran diferencia entre la transconductancia de uno y otro transistor, aún como en este caso, para la
misma corriente de reposo.

III.5.- CIRCUITOS DE POLARIZACIÓN:

         Consideraremos un circuito elemental de polarización de un FET en modo de vaciamiento, idéntico al presentado
en la figura III.4. en oportunidad en que se reviera su principio de funcionamiento. En este circuito se conoce que sus
componentes poseen los siguientes datos:

RG = 1 MOhm       -   RD = 3,3 KOhm        -   VGG = 2 V           -   VDD = 12 V - mientras que del JFET se conocen:

                  VP = -3 V     -   IDSS = 12 mA            -     IGSS = 10 nA      -     BVDSS = 20 V

         Se observa en el circuito que las únicas fuentes de alimentación existentes no son variables en el tiempo por lo
que las corrientes y tensiones que se desarrollarán en el mismo serán "estáticas" y para su análisis les asignamos los
sentidos de referencia indicados en el mismo diagrama circuital.

                                                                   132
                                                                  III - Transistores Unipolares - Polarización y Bajo Nivel




         En primer lugar, la verificación de la proximidad de la zona de trabajo con la ruptura del diodo compuerta - canal,
arroja como resultado la siguiente relación:
                                                     VDD         12
                                                   ---------- = ------ = 0,6
                                                    BVDSS        20

que se considera aceptable aún si hubiera llegado hasta un 75 % de BVDSS , al igual como ocurría para los transistores
bipolares (carga resistiva pura).

         En segundo término, para la malla de entrada o G - S, se puede plantear la siguiente ecuación:

                                                  -VGG - IG . RG - VGS = 0

          Dado que la única corriente en G es como máximo, la especificada como IGSS , es decir de sólo 10 nA, y atento a
que la caída que origina en RG resulta ser:
                                              IG . RG = 10-8 . 106 = 0,01 V

y por lo tanto totalmente despreciable frente a la VGG = 1,5 V, la ecuación de la malla de entrada se reduce a:

         - VGG - VGS = 0          o sea:        VGS = - VGG           (III.14.)         y en nuestro caso    VGS = -2 V

        Luego, incorporando las condiciones de funcionamiento que impone el propio JFET, la corriente de drenaje
suponiendo el canal estrangulado, se podrá determinar mediante la ecuación (III.8.), es decir:

                                                  vGS                              2
                              IDQ = IDSS . ( 1 - ------- )2 = 12 . 10-3 . ( 1 - --------- )2 = 1,33 mA
                                                   VP                              3

         Luego de la malla de salida, a partir de la ecuación de malla, se podrá calcular la tensión de reposo:

                              VDSQ = VDD - IDQ . RD = 12 - 1,33 . 10-3 . 3,3 . 103 = 7,6 V

         Toda vez que hemos utilizado la ecuación (III.8.), que proporciona la corriente de salida únicamente para la
condición de canal bloqueado, procedemos inmediatamente a verificar si tiene lugar dicha condición de funcionamiento, es
decir:
                          VDS > [( VGS - Vp ) > 0 ] mientras que en nuestro caso:

                            VGS - Vp = -2 - (- 3) = 1 V             y por lo tanto         >    0

                            VDSQ = 7,6 V               y por ello          >      (VGS - Vp )
                                                            133
                                                                 III - Transistores Unipolares - Polarización y Bajo Nivel


        Puede constatarse el cumplimiento de la condición de canal bloqueado, deduciéndose así la consistencia del
procedimiento de cálculo utilizado.

         Si se hubiera considerado un JFET de canal P se deberían haber cambiado las polaridades de las fuentes de
alimentación, tal como se observa en la figura III.20. y los resultados de VDSQ e IDQ hubieran arrojado valores negativos,
aunque numéricamente idénticos si los componentes del circuito y las características del JFET fuesen las mismas.

          El circuito propuesto, como se pudo verificar, polariza satisfactoriamente pero presenta el inconveniente de
utilizar dos fuentes de alimentación, en este caso de diferente valor y de polaridad opuesta lo que lo hace poco práctico.

         La posibilidad de utilizar solo una fuente de alimentación que sea compartida por las mallas de entrada y salida,
inicialmente se presenta en el circuito de la figura III.21.:

          Para este circuito en la malla de entrada se tendrá VRG = 0 ; ya que se podrá considerar IGSS = 0, cosa que
verificaremos mas tarde. Entonces la ecuación de esta malla resultará ahora:




                           VGSQ + IDQ . R = 0         o sea      VGSQ = - IDQ . R      (III.15.)

ecuación esta última que es comúnmente llamada de AUTO POLARIZACIÓN ya que es la misma corriente de reposo IDQ
la que polariza la compuerta G respecto del terminal de fuente S.

        Por ejemplo, si en el circuito se tiene VDD = 15 V y RD = 1 KOhm y se dispone de un MOSFET de canal
permanente N, con las siguientes características:
                                                     IDSS = 10 mA ; VP = -4 V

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
                                                           134
                                                                   III - Transistores Unipolares - Polarización y Bajo Nivel


                                                      VGSQ             -1,2
                                                R = ----------- = ------------------ = 0,24 . 103 Ohm
                                                       -IDQ          -5 . 10-3

          Seleccionamos el valor comercial más cercano, es decir: R = 220 Ohm. Y como en todo proyecto es preciso
realizar ahora la correspondiente verificación, cosa que hacemos operando con el par de ecuaciones (III.15.) y (III.16) y
llevando a cabo un cuadro de valores tal como se muestra en la figura III.22.

         Del análisis de la última columna de dicho cuadro de valores se concluye que la solución resulta:

                                                IDQ = 5,14 mA        -   VGSQ = -1,13 V
luego de la malla de salida:

                               VDSQ = VDD - IDQ . (RD + R ) = 15 - 5,14 . 10-3 . (1 + 0,22) . 103 = 8,73 V
y dado que:
                                                VGSQ - VP = -1,13 - (-4) = 2,87 V

mayor que cero y bastante inferior a la VDSQ verificada, la operación por tanto se realiza a canal estrangulado y el
procedimiento empleado es el apropiado.

          Si bien la solución propuesta es válida para polarizar en modo de vaciamiento, para el modo de refuerzo la
autopolarización tal cual fue presentada no resultaría eficaz, ya que no podría proporcionar un VGS > 0. Con lo visto hasta
el presente esta modalidad de trabajo solo podría conseguirse con el circuito de las dos fuentes de alimentación invirtiendo
la polaridad de la pila (VGG ).

        Antes de buscar otra solución que utilice una única fuente para la polarización en modo de refuerzo, trataremos la
forma de incorporar al análisis a la Dispersión de Fabricación, que como ya se ha dicho, en estos componentes es tan
importante como la c considerada para los bipolares.

          Se adelantó ya que en los FETs de vaciamiento por ejemplo, la dispersión se manifiesta en que para una misma
serie de fabricación de un mismo tipo de FET estos se presentan con diferentes valores de tensión de bloqueo de canal y
con distintos valores de corriente IDSS . Es decir que tales parámetros se ubican dentro de una gama de variación
comprendida entre:
                           VPmin     -      VPmax              e             IDSSmin     -        IDSSmax

          Lo precedente indica que en la práctica no existe "una curva" de transferencia (a canal estrangulado) válida para
un número "n" de transistores unipolares sino que se tendrá una "franja de transferencia", tal como la representada en la
figura III.23.

         En los MOSFETs de canal inducido la dispersión de fabricación puede detectarse a través del rango de variación
de la tensión de umbral VT , lo que se traduce igualmente en que a los mismos se les puede adjudicar una franja de
transferencia, similar a la representada en la figura pero trasladada sobre el eje de vGS , sobre la porción de valores
positivos. El siguiente análisis es entonces igualmente válido para cualquier tipo de FET.

           En la misma figura III.23. también se ha representado la ecuación de la malla de entrada para el circuito que
polariza en base a la utilización de dos fuentes de alimentación (figura III.19.) y que arroja como resultado una recta
vertical trazada por el valor vGS = VGG . De acuerdo con los conceptos adquiridos para el caso de los transistores bipolares,
la polarización del FET surge como solución simultánea de la característica de transferencia del mismo y de la ecuación de
la malla de entrada o G-S. En el caso que estudiamos resultará de la intersección de la recta antes hallada con la franja de
transferencia debido a la dispersión.




                                                             135
