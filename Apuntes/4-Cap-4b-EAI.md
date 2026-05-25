                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




1) vo = vod = Avd . vd = -14,4 . 20 . 10-3 = -0,288 mV           y por lo tanto ε = 0 independientemente del ρ.

2) vo = -14,4 . 20 . 10-3 . [ 1 + (5/151,5) ] = -0,2975 mV con lo que contiene un ε = 3,3 %

        A continuación se analizará la posibilidad de reducir el error calculado en el caso 2) hasta un 0,3 %, es decir un
poco mas de 10 veces:

                   vc / vd          100 / 20                                   100 / 20
                 ------------- = ---------------- < 0,3 %   por lo tanto       -------------- < ρ   o sea   ρ > 1667
                       ρ                ρ                                        0,003

si como se solicita, el circuito esquemáticamente no se modifica y tampoco cambiamos las condiciones de reposo, para
lograr dicha relación deberíamos incrementar el valor de RE también un poco mas de 10 veces, lo que nos llevaría a una
diferencia de potencial de C.C. sobre él de:

                                      2 . ICQ1-2 . RE = 2 . 0,47 . 100 = 100 V aproximadamente

que deben ser proporcionados por la fuente VEE , es decir VEE > 100 V lo que constituye una limitación para el uso de
transistores cuya ruptura se produce en valores marcadamente inferiores ( en nuestro caso V(BR)CEo tip < 24 V).

         Por último, en cuanto a las resistencias de entrada, en las figuras IV.9. y IV.10. se definieron las mismas tanto
para la señal de modo diferencial como para la señal de modo común resultando las expresiones IV.17/18. y IV.19/20.
respectivamente, las que utilizaremos seguidamente para su evaluación:

         Rid = 2 . hie1-2   = 2 . 6,3 . 103 = 12,6 KOhm          y       Rids = 2 . ( hie1-2 + RB1-2 ) = 13,2 KOhm

Ric = hie1-2 + 2 . hfe1-2 . RE = 6,3 + 2 . 100 . 104 = 2 MOhm        y     Rics = RB1-2 + hie1-2 + 2 . hfe1-2 . Ro3 = 2 MOhm

b) Polarización mediante un tercer transistor:

          A través del ejemplo anterior se apreció la limitación del circuito con polarización pasiva, sobre todo respecto a la
obtención de mejores relaciones de rechazo del modo común. La función de dicha parte del circuito es únicamente permitir
que se establezca la corriente 2 . ICQ1-2 a lo largo de un resistor RE que desde el punto de vista de C.M.R.R. conviene que
sea del mayor valor posible. Ello nos permite inferir que mediante la utilización de un tercer transistor se puede concretar
tal función de polarización con mucho mayor eficiencia, por lo que nos proponemos verificar el comportamiento del
circuito amplificador diferencias que se representa en la figura IV.15.



                                                             117
                                          IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

          Puede observarse que al usar el mismo circuito integrado CA3086 ahora se están empleando los otros tres
transistores sueltos y no el par internamente unido por emisor empleado en el ejemplo anterior, ya que en el nuevo circuito
se han dispuesto sendas pequeñas resistencias en los emisores de ambas ramas diferencial. Asimismo podrá repararse que
ahora la resistencia de carga RL se encuentra conectada en forma aislada de masa, entre ambos colectores de las ramas
diferencial.

VCC = VEE = 10 V            -   RE3 = 2,2 KOhm     -   R1 = R2 = 22 KOhm         -   RL = 100 KOhm

RC1 = RC2 = 3,3 KOhm              -   RB1 = RB2 = Re = 100 Ohm        -   T1 , T2 , T3 : CA3086




                   A los fines de llevar a cabo el estudio del comportamiento estático el circuito de polarización se analiza
por separado, tal como se indica en la figura IV.16. En la misma se han dispuesto los convenientes sentidos de referencia de
corrientes y tensiones que nos permite establecer por un lado que a los efectos de tener en cuenta la estabilización        I
>> IB3 y por el otro, las siguientes relaciones y cálculos:

         VEE                                                 R1                                              22
I = --------------      ;       VBT3 = - I . R1 = -VEE . --------------     cuyo valor es    VBT3 = -10 . -------------- = -5 V
      R1 + R2                                             R1 + R2                                         22 + 22

                                                R2                                             22
mientras que         VR2 = I . R2 = VEE . --------------       y cuyo valor es   VR2 = 10 . -------------- = 5 V
                                            R1 + R2                                         22 + 22

entonces, planteando la ecuación de la malla de entrada de T3 y despejando IEQ3 se tiene:

                                                    VR2 - VBEu            5 - 0,6
                                           IEQ3 = ------------------- = --------------- = 2 mA
                                                         RE                 2200



                                                                118
                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

          En cuanto a la tensión de reposo VCEQ3 , ya que esta etapa no maneja señal la misma debe ser solo lo
suficientemente grande como para que T3 opere fuera de la región de saturación, de modo de mantener un alto valor de
resistencia de salida (ro3 = 1/hoe3 ). Dicha tensión se encuentra calculando:

                                                   VCEQ3 = VCT3 - VET3

en donde, despreciando las pequeñas caídas en RB1-2 y en Re:

                                                 VCT3 = - VBEu1-2 = -0,6 V
mientras que:
                                        VET3 = -VBEu3 + VBT3 = -0,6 V + VBT3

en consecuencia:
                                  VCEQ3 = -VBEu1-2 - (-VBEu3 + VBT3 ) = -VBT3 = 5 V

           Igual análisis para los transistores T1 y T2 nos lleva a los siguientes valores:

                    ICQ3
    I CQ1 = ICQ2 = ------- = 1 mA         y dada la simetría en colectores:       VCEQ1 = VCEQ2 = VCT1-2 - VET1-2
                     2
en donde:

           VCT1-2 = VCC - ICQ1-2 . RC1-2 = 10 - 10-3 . 3,3 . 103 = 6,7 V                y     VET1-2 = -VBEu1-2 = -0,6 V

                                        VCEQ1 = VCEQ2 = 6,7 V -(-0,6 V) = 7,3 V

entonces, los puntos de reposo de ambos transistores son iguales y se ubican con una corriente de 1 mA y una tensión de
7,3 V.

         Debemos pasar seguidamente al análisis de bajo nivel, para ello en primer lugar recurrimos al Manual para la
obtención de los parámetros híbridos de estos transistores tanto para 2 mA (T3 ) como para 1 mA (T1 y T2 ):

Para f = 1 Khz, VCE = 3 V e IC = 1 mA            se especifica hie = 3,5 KOhm       -   hfe = 100   -   hoe = 15,6 . 10-6 (A/V)

mientras que con las curvas de corrección de parámetros, para IC = 2 mA hfe no cambia, hie se reduce al 80 % de su
valor y hoe se incrementa al doble de su valor, es decir:

                                   hie = 2,8 KOhm       -   hfe = 100    -    hoe = 31,2 . 10-6 (A/V)

          La resistencia de salida del circuito conformado por el transistor T3 es decir compatible con aquella que le
correspondió a una etapa amplificadora emisor con resistencia RE sin puentear resulta ser la resistencia equivalente Ro3 que
se definió para el circuito de polarización de la etapa diferencial, por lo que en este caso la misma puede ser calculada de
acuerdo a la ecuación (II.58.) como:
                                                                    RE3
                               Ro3 = hoe3-1 . (1 + hfe3 . ----------------------- ) con RB3 = R1 // R2 = 11 KOhm , así
                                                          RE3 + RB3 + hie3

                                                             2,2
                    Ro3 = 32,05 . 103 . ( 1 + 100 . ----------------------- ) = 32050 . 13,85 = 473 KOhm
                                                     2,2 + 11 + 2,8

          En este caso el circuito equivalente dinámico para la señal diferencial se representa en la figura IV.17. y en la
misma se aprecia por un lado la presencia de los resistores Re en serie con ambos emisores y la conexión de la carga RL en
forma diferencial, es decir entre los dos colectores del par diferencial. Asimismo, dado el valor de RL , puede aproximarse
el análisis asumiendo que la totalidad de las corrientes Ied1-2 circularán por las resistencias de colector RC1-2 . En
consecuencia, definiendo a la tensión de salida diferencial sobre la carga diferencial (vodd ) como:

                                                 vodd = vod2 - vod1         (IV.21.)
en donde         vod2 = - Ied2 . RC2      y      vod1 = Ied1 . RC1       con lo que por simetría:       vodd = -2 . Ied1-2 . RC1-2

y se puede pasar a estudiar un circuito equivalente para la señal diferencial, tal como el indicado en la figura IV.18.

                                                               119
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


         A partir de dichos circuitos equivalentes se destaca que la ganancia de tensión diferencial Avd . tal cual fue
definida se reduce ahora debido a la presencia de la resistencia de emisor Re debido a que:

                vod2                     -RC2                                 -3300
         Avd = -------- = ------------------------------------------- = -------------------------- = - 12,13
                  vd       2 . [ hib1-2 +(RB1-2 / hfe1-2) + Re]        2 . ( 35 + 1 + 100)

y definiendo ahora, a la Ganancia de Tensión Diferencial con Salida Diferencial a:

                           vodd                  -2 . Ied1-2 . RC1-2
                   Avdd = -------- = -------------------------------------------------- = 2 . Avd = - 24,26      (IV.22.)
                            vd       2 . Ied1-2 . [ hib1-2 +(RB1-2 / hfe1-2) + Re]




         Por otra parte, para la señal de modo común se tiene:

                                                 -RC1-2
                             Avc = ------------------------------------------------
                                    2 . Ro3 + hib1-2 + (RB1-2 / hfe1-2) + Re

debiéndose notar que al tomarse la salida en forma diferencial el modo común sobre la carga RL resulta nulo
independientemente del valor de dicha ganancia y siempre que el circuito sea perfectamente simétrico. No obstante ello si
subsistiera cierta asimetría el modo común remanente sería rechazado según una relación de rechazo que ahora resulta:

                                                  Ro3                        473 . 103
                    C.M.R.R. = ρ = ------------------------------------ = ----------------------- = 3478       (IV.23.)
                                     hib1-2 + (RB1-2 /hfe1-2 ) + Re      35 + 1 + 100

          Si bien el valor numérico de esta Relación ha aumentado con referencia al ejemplo anterior, debe tenerse presente
que dicho incremento se logra únicamente por haberse empleado el circuito de polarización activo (con T3 ) en lugar del
circuito pasivo utilizado antes ( Ro3 >> RE ). Pero al mismo tiempo cabe puntualizar que debido a la presencia de las




                                                                 120
