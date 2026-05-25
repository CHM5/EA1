                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




         En la nueva fuente de polarización WIDLAR, la resistencia agregada en el emisor del transistor T3 debe ser:

                     VT          ICQ4       25 . 10-3           10-3
              RE3 = ------ . ln ------- = ------------ . ln ------------- = 250 . ln 10 = 575,6 Ohm
                     ICQ3        ICQ3      0,1 . 10-3        0,1 . 10-3

siendo el valor comercial más cercano de RE3 = 560 Ohm con lo que posteriormente deberá verificarse en definitiva la
corriente que de esta forma se impone.

        La presencia de esta RE3 en el emisor del transistor que opera como fuente de corriente, tal como se ha visto
precedentemente, produce un incremento en la resistencia de salida de la misma, según la expresión (IV.38.):

                                                        RE3
                    Ro3 = hoe3-1 . (1 + hfe3 . ---------------------- )        con   RT = R // hib4
                                                RE3 + RT + hie3

         A partir de las Hojas de Datos para este conjunto de transistores y para la ICQ3 = 0,1 mA se obtienen:

                                                                               1                      1
                  hie = 21 KOhm           -       hfe = 80    -     ro = ------------- = ------------------------- = 1 MOhm
                                                                            η . gm        2,5 . 10-4 . 40 . 10-4

mientras que para una ICQ1-2 = 0,05 mA estos parámetros son:

   hie = 22,8 KOhm        -    hfe = 50       -     hoe = 5 . 10-6 A/V     -     hib = 1/gm = 1/ (40 . 0,05 . 10-3 ) = 500 Ohm

dado que además hib4 = 1/gm4 = 1/ (40 . 10-3 )= 25 Ohm       hib4 << R  y RT << (hie3 + RE3 ) en la ecuación anterior
se tendrá:
                                gm3 . hie3 . RE3
           Ro3 = hoe3-1 . (1 + ----------------------- ) y como RE3 << hie3  Ro3 = hoe3-1 . (1 + gm3 . RE3 )
                                    RE3 + hie3

con lo que:
                                      Ro3 = 1 . 106 . ( 1 + 40 . 10-4 . 560) = 1,22 MOhm


                                                                  137
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

         En consecuencia la Relación de Rechazo de Modo Común que se obtiene con el nuevo circuito será:

                                                        Ro3                    1,22 . 106
                                       ρ = ------------------------------ = -------------------- = 2425 = 67,7 dB
                                             hib1-2 + (RB1-2 / hfe1-2)       500 +(100/30)

pudiéndose comprobar la ventaja que se obtiene en este parámetro.

         Continuando el cálculo del resto del circuito, dado que las fuentes de alimentación VCC = VEE = 10 V no se han
modificado y atento a que la corriente en las ramas se ha disminuido en diez veces, pueden incrementarse en la misma
proporción las resistencias de colector RC de modo que las tensiones de reposo VCEQ no se modifiquen apreciablemente.
Por ejemplo si adoptamos un RC = 180 KOhm se tendrá:

                           VCT1-2 = VCC - ICQ1-2 . RC1-2 = 10 - 0,05 . 10-3 . 180 . 103 = 1 V

               VCEQ1-2 = VCC + 0,6 (V) - ICQ1-2 . RC1-2            = 10 + 0,6 - 0,05 . 10-3 . 180 . 103 = 1,6 V

y en consecuencia la tensión en el emisor de T5 resulta:

                                                            VET5 = VCT1-2 - VBEu5 = 1 - 0,6 = 0,4 V

          Si adoptamos una ICQ5 pequeña ello traerá aparajada una suma (R’ + R”) grandes y por lo tanto una resistencia de
entrada de T5 elevada. Por ejemplo para una ICQ5 = 0,1 mA, el potenciómetro R’+ R” se ajustará de modo que la tensión
de salida de continua sea nula. Así:

                          VET5         0,4                                 VEE        10
                    R’ = --------- = -------- = 4 KOhm         y     R” = ------- = -------- = 100 KOhm
                           ICQ5        10-4                                ICQ5       10-4

en consecuencia:

    R”//RL = 100 KOhm//10 KOhm = 9,1 KOhm                  y   Rd5 = R’ + (R”//RL ) = (4 + 9,1) KOhm = 13,1 KOhm

                            Ri5 = hie5 + hfe5 . Rd5 = 21 . 103 + 80 . 13,1 . 103 = 1,07 MOhm

                                                                                    180 . 1,07 .106
La resistencia de carga dinámica de esta etapa agregada resulta: Rd2 = RC // Ri5 = --------------------- = 154,1 KOhm
                                                                                     180 + 1070
en consecuencia la ganancia de este sistema resultará:

                                  - Rd2                               -154,1 . 103         -154,1 . 103
              Avd1-2 = ----------------------------------- = - ---------------- = ------------------- = - 153,2
                        2 . [ hib1-2 +(RB1-2 / hfe1-2)]                2 (500 + 3)               1006


                                    hfe5 . (R”//RL )        80 . 9,1 . 103
                            Av5 = --------------------- = ---------------------- = 0,68
                                           Ri5                1,07 . 106

                                 Av = Avd1-2 . Av5 = (-153,2) . 0,68 = 104,2

         Con respecto a este resultado debe notarse que la principal causa de esta disminución de la ganancia con respecto
a la que se obtenía con el circuito precedente ocurre en la etapa seguidora de salida debido al elemental circuito de
desplazamiento de nivel de C.C. incluido en ella, el que sin embargo nos permite obtener un punto de conexión de la carga
con nivel de C.C. nulo, siendo innecesaria la incorporación del condensador de acoplamiento.

          El otro inconveniente que introduce el citado circuito de desplazamiento de nivel de C.C. lo mediremos a través
de la resistencia de salida del sistema que pasamos a verificar seguidamente. Con ese objetivo debemos considerar el
circuito equivalente indicado en la figura IV.29.



                                                               138
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




En él se tiene:
                                               1                            RC1-2        180 . 103
                                       hib5 = ------ = 250 Ohm       y      -------- = ---------------- = 2,25 KOhm
                                              gm5                             hfe5           80

luego, la asociación serie-paralelo arroja el siguiente resultado:

                                          RC1-2
         Ro5 = (R”//RL ) // (R’ + hib5 + --------- ) = 9,1 . 103 // (4 . 103 + 250 + 2,25 . 103 ) = 3,8 KOhm
                                            hfe5

pudiéndose constatar su apreciable aumento comparando con el resultado obtenido en el circuito anterior (173 Ohm).

IV.5.4.- Volvamos al circuito original en el cual en lugar de requerirse aumentar la ganancia supongamos solicitar un
incremento de la relación de rechazo de modo común. Tal como se observa en el circuito indicado en la figura IV.30., ello
puede lograrse con una fuente de corriente de configuración espejo pero agregando en ambos emisores la resistencia
requerida de acuerdo con la resistencia de salida que se necesite.
                                                                   VEE - VBEu4
         En este circuito:                      IR = ICQ4 = ICQ3 = ----------------
                                                                     R1 + R4

para nuestro caso, supondremos seguir manteniendo el valor de ICQ3 = 1 mA, por lo que:

            10 - 0,6
R1 + R4 = --------------- = 9,4 KOhm ,        que se puede lograr con una    R4 = 8,2 KOhm y        una R1 = 1,2 KOhm.
               10-3

      La resistencia de salida de esta fuente responde a una expresión idéntica a la que hemos utilizado para la fuente
WIDLAR, con la diferencia que ahora la resistencia equivalente del circuito de base, es decir RT resulta:

         1
 RT = (------- + R4 ) // R     aproximadamente igual a RT = R4 // R = 8,2 KOhm // 1,2 KOhm = 1,047 KOhm               que
        gm4


                                                              139
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

no obstante, como anteriormente, continúa siendo despreciable frente a            (R3 + hie3 ) por lo que nuevamente:

                   Ro3 = hoe3-1 . (1 + gm3 . R3 ) = 64,1 . 103 . (1 + 40 . 8,2) = 21,09 MOhm

por lo que la relación de rechazo de modo común queda en:

                                                        Ro3                   21,09 . 106
                                       ρ = ------------------------------ = -------------------- = 413529 = 112,3 dB
                                             hib1-2 + (RB1-2 / hfe1-2)       50 +(100/100)

IV.6.- CARACTERISTICA DE TRANSFERENCIA DE LOS AMPLIFICADORES DIFERENCIALES:

          Para el circuito amplificador diferencial se desa realizar un estudio de su función transferencia, en particular de su
característica de linealidad en relación con la cantidad de excursión, con la finalidad de establecer una limitación en la
amplitud de las señales de excitación diferencial, al propio tiempo de incorporar alguna técnica que permita mejorar esta
característica de funcionamiento.

         Con dicha finalidad reconsideraremos la configuración diferencial que fuera presentada en la figura IV.1. y
estudiada con detalle. En ella, en cada una de las ramas del circuito el valor total de la corriente de emisor podrá expresarse
por:
                                                (vBE /VT )                 (vBE /VT )
                                  iE = IS . [ e           + 1 ] = IS . e

con lo cual la corriente de la fuente de polarización que debe proporcionar a la de ambas ramas es:

                                   (vBE1 /VT )              (vBE2 /VT )              (vBE1 /VT )              (vBE2 - vBE1 )/VT
                   ICQ3 = IS . e                 + IS . e                 = IS . e                 [ 1 + e                    ]

y considerando que:                    vBE2 - vBE1 = VBEu2 + v2 - VBEu1 - v1 =             v2 - v1 =     vd

reemplazando en la anterior queda:                                 (vd /VT )                  ic1             1
                                       ICQ3 = ic1 . [ 1 + e               ]      o bien:   ------ = -------------------     (IV.48.)
                                                                                             ICQ3              (vd /VT )
                                                                                                      1 + e
e igualmente, para la otra rama:                   ic2              1
                                                 ------ = --------------------       (IV.48’.)
                                                  ICQ3             -(vd /VT )
                                                          1 + e

          Siendo las corrientes de colector ic1 e ic2 corrientes en la salida del amplificador diferencial, mientras que según
su definición, vd es la tensión de entrada de modo diferencial, las expresiones (IV.48.) representan de alguna manera a la
característica de transferencia de esta configuración, por lo que resulta apropiado analizarlas, en un primer paso en forma
gráfica. La figura IV.31. considera la representación gráfica de las expresiones precedentemente citadas. Puede constatarse
en dicha figura que la zona lineal de las gráficas se reducen solo al entorno de variación de (vd /VT) < +/- 1 vale decir que
para un funcionamiento aproximadamente lineal debe limitarse la excitación a:
                                                                                        vd < +/- 25 mV.

         La pendiente de estas curvas (que arrojan como resultado la dimensión de una conductancia), ya que provienen de
una transferencia permiten obtener la transconductancia diferencial:
                                                                        diC
                                                                 gmd = -------
                                                                        dvd

que aplicada a la expresión de iC2 arroja como resultado:                        -(vd /VT )
                                                                    (1/VT ) . e
                                                            gmd = --------------------------- . ICQ3          (IV.49.)
                                                                              -(vd /VT )
                                                                    (1 + e               )2




                                                                 140
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




y el valor máximo de esta transconductancia diferencial se produce en el punto de inflexión de estas curvas, o sea para
(vd /VT ) = 0:
                                                                 ICQ3
                                                     gmdM = -----------      (IV.50.)
                                                                4 . VT

         A partir de estas últimas expresiones se puede observar que la ganancia diferencial del amplificador se puede
controlar gobernando la corriente de polarización que impone la fuente de corriente constante, tal como lo describe la
expresión (IV.47.).

         Además, también se puede ver en las gráficas de la figura IV.31. que si hacemos (vd /VT ) > 4 , practicamente
iC2 = ICQ3 = constante, deduciéndose que el Amplificador Diferencial se comporta como un limitador natural de la señal
que procesa, ya que para excitaciones mayores a vd = +/- 4 . VT = +/- 100 mV no se obtienen significativos incrementos
en vod .

         Por último y dado que diC2 = gmd . dvd y que gmd = f (ICQ3 ) , si se hace variar a ICQ3 y por lo tanto gmd en
función de una segunda señal de excitación, ahora aplicada en la base del transistor T3 , se obtendrá a la salida una mezcla
de ambas excitaciones lográndose por consecuencia una etapa del tipo denominado mezcladora.

IV.6.1.- Limitación de la excitación:

         Normalizando la transconductancia diferencial por su valor máximo, según expresiones precedentemente
obtenidas, es posible obtener el resultado que analíticamente se detalla mas adelante, y gráficamente se representa en la
figura IV.32.:

                                                                                 -(vd /VT )
                                                        gmd              4 . e
                                                       ---------- = ---------------------------   (IV.51.)
                                                        gmdM                   -(vd /VT )
                                                                      (1 + e               )2

se puede comprobar tanto en esta última expresión, como en la gráfica de la figura IV.32. que para:

                                                a) (vd /VT ) = 0       resulta       gmd / gmdM = 1

                                                b) (vd /VT ) = +/- 1      resulta       gmd / gmdM = 0,8

                                                c)   (vd /VT ) = +/- 2     resulta      gmd / gmdM = 0,4
                                                             141
                                      IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


y las conclusiones se pueden resumir de la siguiente manera:

1) la transconductancia diferencial, o lo que es lo mismo, la ganancia de tensión diferencial, es una función de la señal de
   excitación que es una de las formas en que la alinealidad se manifiesta;

2) la mencionada transconductancia resulta ser máxima cuando dicha excitación es nula y luego disminuye a medida que
   la excitación aumenta.

  En otras palábras, las conclusiones precedentes permiten aseverar que la transferencia o la ganancia diferencial del
amplificador estudiado resulta una función no lineal o alineal y que si no se tomaran adecuadas precauciones respecto de la
zona de trabajo de dicha transferencia se produciría una distorsión no deseada de la señal de información amplificada. La
tercer conclusión en consecuencia, tiende a preservar la integridad de tal señal, por lo que limita la excitación;

3) manteniendo a la señal de excitación dentro del rango máximo comprendido entre (vd /VT ) = +/- 1, es decir:

                                               vdmax+ = 25 mV.       y      vdmax- = -25 mV.

  la transconductancia diferencial gmd solo varía en un 20 % respecto de su valor máximo;, pudiéndose aproximar el
  comportamiento del amplificador diferencial al de un amplificador lineal (se admite el mismo pequeño error que hemos
  aceptado ya en estudios precedentes).

IV.6.2.- Mejora de la linealidad - Ampliación del rango de excursión:

         Si se desea ampliar el rango de excitación de modo diferencial, manteniendo la característica de linealidad dentro
del margen de error ya señalado, puede agregarse una pequeña resistencia en ambos emisores de las ramas del amplificador
diferencial, tal como se estudiara en el circuito amplificador de la figura IV.15. que se presentara como un ejemplo más de
amplificadores diferenciales tratados en el apartado IV.2.3. y que se detalla ahora, en la figura IV.33.

         Puede demostrarse que la transferencia de conductancia diferencial máxima resulta en este caso:

                                                                 1
                                               gmdM = ----------------------------     (IV.52.)
                                                        (4 .VT / ICQ3 ) + 2 . Re

constatándose la obtención de una transconductancia y por lo tanto una amplificación diferencial inferior que disminuye a
medida que se incremente a Re .

          Sin embargo, a costa de esta disminución de la ganancia, se obtiene una apreciable mejora de la linealidad, ya que
si se vuelve a representar a la transconductancia diferencial normalizada, por ejemplo para un Re = 50 Ohm se obtiene el
resultado representado en la figura IV.34. en donde para el mismo porcentaje de variación de la transconductancia del 20 %
por debajo del valor máximo se tiene:
                                               (vd /VT ) = +/- 4      o lo que es lo mismo:    vdmax = +/- 100 mV

notándose que la linealización se profundiza a medida que se aumenta el valor de Re.

IV.7.- EJEMPLO DE AMPLIFICADOR DIFERENCIAL CON TRANSISTOR UNIPOLAR:

          Un circuito típico que incluye una fuente de corriente constante de polarización, todo exclusivamente en base a la
utilización de transistores efecto de campo, se observa en el circuito de la figura IV.35.

         Aceptando que el comportamiento del transistor T3 corresponde a una fuente de corriente en paralelo con su
respectiva resistencia interna o de salida R03, cosa que comprobaremos en el cálculo numérico detallado más adelante,
pasaremos a estudiar el comportamiento dinámico. Por razones de simetría, la corriente impuesta por T3 se divide en partes




                                                             142
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




iguales por cada una de las ramas de la configuración diferencial, por ello aceptaremos también que los transistores T1 y T2
operan en su zona activa y lineal con sus canales estrangulados en un punto.

          Haciendo nuevamente uso del principio de superposición, en un primer paso consideraremos el comportamiento
dinámico del circuito frente a una excitación de modo diferencial, anulando la correspondiente al modo común. De acuerdo
a lo visto con anterioridad, para este modo de excitación ambos transistores (T1 y T2 ) trabajan en la configuración fuente
común ya que el nodo unión de terminales de fuente (o nodo A) se comporta como una tierra virtual, de manera que el
circuito equivalente de un transistor pero que contempla la presencia del otro, es el representado en la figura IV.36.

         En dicho circuito, en la parte de salida se tiene:        vodd = -gm . vgs . Rd

mientras que en la parte de entrada:                             RG
                                                 vgs = vid . -------------
                                                              RG + Rs

de manera tal que la ganancia de tensión de modo diferencial con salida diferencial es:

                                                 vodd                     RG
                                         Avdd = ------- = -gm . Rd . ------------          (IV.53.)
                                                 vid                  RG + Rs

          En cambio para la señal de excitación de modo común, el circuito equivalente mas simple de uno de los
transistores que tiene en cuenta la presencia del otro, se indica en la figura IV.37, en donde ya se reemplaza al transistor por
su circuito equivalente dinámico para bajo nivel. y se tiene presente que ahora la unión de los terminales de fuente ya deja
de comportarse como tierra virtual, separándose del potencial de masa según una diferencia de potencial de modo común
que aparece en el doble de la resistencia de salida de la fuente de polarización (2 . Ro3 ).

         En dicho esquema:                             RG
                                       v1c = vic . -------------       y      voc = -gm . vgs . Rd
                                                    RG + Rs
mientras que :
                                v1c = vgs + gm . vgs . 2 . Ro3 = v1c = vgs . (1 + 2 . gm . Ro3 )

luego, la ganancia de tensión de modo común resultará:




                                                               143
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




          En cambio para la señal de excitación de modo común, el circuito equivalente mas simple de uno de los
transistores que tiene en cuenta la presencia del otro, se indica en la figura IV.37, en donde ya se reemplaza al transistor por
su circuito equivalente dinámico para bajo nivel. y se tiene presente que ahora la unión de los terminales de fuente ya deja
de comportarse como tierra virtual, separándose del potencial de masa según una diferencia de potencial de modo común
que aparece en el doble de la resistencia de salida de la fuente de polarización (2 . Ro3 ).

         En dicho esquema:                            RG
                                      v1c = vic . -------------      y       voc = -gm . vgs . Rd
                                                   RG + Rs
mientras que :
                                v1c = vgs + gm . vgs . 2 . Ro3 = v1c = vgs . (1 + 2 . gm . Ro3 )

luego, la ganancia de tensión de modo común resultará:

                                       voc        v1c          -gm . Rd                  RG
                                Avc = ------- . ------- = ------------------------ . ------------   (IV.54.)
                                        v1c       vic      (1 + 2 . gm . Ro3 )       RG + Rs

y ya que Ro3 es grande, se puede hacer (2 . gm . Ro3 ) >> 1, por lo que la ganancia se puede aproximar a:

                                                  - Rd            RG
                                          Avc = ----------- . ------------      (IV.54’.)
                                                 2 . Ro 3     RG + Rs

         Finalmente, la relación de rechazo de modo común quedará como:

                                           (Avdd / 2)        ( - gm . Rd / 2)
                                      ρ = -------------- = ----------------------- = gm . Ro3       (IV.55.)
                                               Avc             (-Rd / 2 . Ro3)

en tanto que Ro3 en este caso se puede determinar estudiando el circuito equivalente del transistor T3 visto desde el
terminal de drenaje tal como el presentado en la figura IV.38.:

                                                               144
                                      IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




            V
   Ro3 = -------    y en el circuito       V = I1 . rds + vgs         con     I1 = I - gm . vgs       y    vgs = - I . R
            I
entonces, reemplazando sucesivamente:       V = I . rds . ( 1 + gm . R ) + I . R            y despejando el cociente:

                                                          Ro3 = rds . ( 1 + gm . R )      (IV.56.)

          A continuación procedemos a resolver el ejemplo numérico con los datos suministrados en la figura IV.35.. Para
tal fin supondremos que los tres transistores unipolares son idénticos y poseen las siguientes características:

                                               IDSS = 10 mA - Vp = -4 V          -    rds = 500 KOhm

y que tal como se indica en el circuito, requerimos que en las ramas diferenciales se establezca una corriente de
polarización IDQ1 = IDQ2 = 1 mA.

          En el transistor T3 que se comporta como fuente de corriente, deberá polarizarse su compuerta con respecto a la
fuente, de modo que:
                                                    IDQ3                               2
                              VGSQ3 = VP . [ 1 - ( -------- )1/2 ] = (-4) . [ 1 - (---------)1/2 ] = 2,21 V
                                                    IDSS                              10

con lo que su resistencia de autopolarización debe ser:

                                   VGSQ3        2,21 V
                              R = ---------- = ----------- = 1,1 KOhm       adoptándose R = 1,2 KOhm
                                    IDQ3        2 . 10-3

         Para el mismo transistor tipo de juntura, el máximo valor de transconductancia es:

                  - 2 . IDSS      -2 . 10-2                                                                 VGSQ3
         gmo3 = -------------- = -------------- = 5 mA/V        y para nuestra IDQ3      gm3 = gmo3 . ( 1 - -------- )
                     Vp                -4                                                                     Vp
                                                              -2,21 V
                                         gm3 = 5 mA/V . ( 1 - ----------- ) = 2,24 mA/V
                                                                 -4
y la resistencia de salida de esta fuente es:

                              Ro3 = rds3 . ( 1 + gm3 . R ) = 0,5 . 106 . ( 1 + 2,24 . 1,2 ) = 1,84 MOhm

                                                             145
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


                                                               IDQ3
       Por su parte, en las ramas diferenciales IDQ1 = IDQ2 = -------- = 1 mA. y en consecuencia sus potenciales de compuerta
                                                                  2
resultan ser:
                                                        IDQ1-2                            1
                               VGSQ1-2 = VP . [ 1 - ( -------- )1/2 ] = (-4) . [ 1 - (---------)1/2 ] = -2,735 V
                                                         IDSS                            10

ya que no hay corriente en los circuitos de compuerta: VS1-2T = -VGS1-2 = 2,735 V y dado que ademas RD! = RD2 = RD1-2

                                        VD1-2T = VDD - IDQ1-2 . RD = 12 V - 4,7 . 10-3 . 103 = 7,3 V

                                               VDSQ1-2 = VD1-2T - VS1-2T = 7,3 - 2,735 = 4,5 V

y volviendo a T3 :   VD3T = VS1-2T = 2,735 V     mientras que VS3T = -VEE + IDQ3 . R = -12 + 2 . 1,2 = -9,6 V

con lo que    VDSQ3 = VD3T - VS3T = 2,735 + 9,6 = 12,4 V          verificándose que para los tres transistores (T1 , T2 y T3 )
:

                                                         VDSQ > VGSQ - Vp

vale decir que se encuentran polarizados en la zona activa y con el canal estrangulado en un punto.

                                                                    gm3
         Finalmente desde el punto de vista dinámico:      gm1-2 = -------- = 1,12 mA/V y por lo tanto:
                                                                      2
la ganancia diferencial:
                                                              RG                            1
                                        Avdd = -gm . Rd . ------------ = -1,12 . 4,7 . ------------ = -3,5
                                                           RG + Rs                       1 + 0,5

mientras que la relación de rechazo:

                                       ρ = gm . Ro3 = 1,12 . 10-3 . 1,84 . 106 = 2208 = 66,9 dB




                                                            146
