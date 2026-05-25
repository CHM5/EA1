                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

luego introduciendo (IV.28.) y (IV.29.) en (IV.30.) y considerando valores de ganancia estática de corriente de los
transistores lo suficientemente elevadas como para poder considerar 2 . IB1-2 << IC1-2 , para un análisis de primera
aproximación y en lo que haga al empleo práctico de esta fuente se tendrá:

                                                           VCC - VBEu1
                                               IC2 = IR = ------------------          (IV.31.)
                                                                 R

que es la corriente de utilización que impone esta fuente de corriente.

          En lo que sigue y a los efectos de justificar algunas modificaciones en la estructura circuital de esta fuente o bien
la aparición de otros circuitos para el cumplimiento de las mismas funciones, se llevará a cabo un estudio de mayor




precisión. Por una parte, en lo precedente, para arribar a la ecuación (IV.31.) al contemplarse simetría perfecta entre T1 y
T2 se supuso que por el hecho de compartir ambos la misma tensión de polarización base-emisor (VBE1 = VBE2 ) ambas
corrientes de colector eran idénticas (IC1 = IC2 ).

         Ello es parcialmente cierto ya que un estudio del comportamiento del transistor bipolar nos lleva a admitir que la
ecuación del diodo base-emisor tiene también una dependencia de las tensiones de polarización de la restante juntura, es
decir que tanto IC1 como IC2 dependen de las tensiones VCE1 y VCE2 respectivamente, a través de las ecuaciones
aproximadas:
                      (VBE1 /VT )       VCE1                                         (VBE2 /VT )         VCE2
         IC1 = Is - e       .     (1 + --------)             -          IC2 = Is - e        .     (1 + --------)
                                         VA                                                               VA

         En nuestro caso no obstante la simetría considerada y que la tensión de Early VA >> VCE , mientras
VCE1 = VBEu1-2 = 0,6 V , en general VCE2 es bastante mayor que 0,6 V por lo que habrá de registrarse una pequeña
diferencia entre dichas corrientes.

                                                         IC1      1 + (VBEu1 / VA )
                                                        ------- = ------------------------
                                                         IC2      1 + (VCE2 / VA )

         Por otro lado, para establecer la ecuación (IV.31.) fue preciso despreciar (2 . IB1-2 ) frente a IC1-2 lo cual es
aceptable cuando la ganancia estática de los transistores toma valores normales. En cambio para transistores con baja
ganancia aparecería un nuevo componente de error en el cálculo de la corriente de utilización por dicha expresión, ya que si
se emplea una mayor precisión en el análisis y a partir de la expresión (IV.28.) se tendría:

                                    2 . IC2                                                 IR
    IR = IC2 + 2 . IB1-2 = IC12 + -------------         vale decir:                     I2 = -----------------------   (IV.32.)
                                      hFE2                                             1 + (2 / hFE2 )
                                                             126
                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


IV.4.2.- Variante de la Fuente Espejo:

          Una forma de atenuar los inconvenientes apuntados precedentemente, es decir que los apartamientos por
asimetrías de las VCE y por baja ganancia se minimicen, se consigue introduciendo una modificación en la topología de la
fuente de corriente presentada precedentemente, tal como se observa en la figura IV.22. En este nuevo circuito se ha
reemplazado el corto circuito que antes se tenía entre base y colector de T1 mediante la incorporación de un tercer
transistor.

         El colector de T3 o nodo (B) puede ser retornado por la fuente de polaridad positiva ya sea directamente o bien a
través de algún otro componente. Debe apreciarse que en este nuevo circuito el transistor T1 se halla sometido a una
tensión de polarización que ahora es:

                                                VCE1 = VBE2 + VBE3 = 2 . VBEu = 1,2 V

por lo que se logra una mejora con respecto a la desadaptación de IC1 e IC2 por diferencia de tensiones VCE1 y VCE2.

         Asimismo, en este circuito se tiene:      IE3 = IB1 + IB2 = 2 . IB1 = 2 . IB2       vale decir:    IE3 = 2 . IB1-2

                                   IE3
         y también      IB3 = ---------------    por lo que despreciando la unidad frente a hFE3 y considerando IC1 = IC2
                              (hFE3 + 1)

en consecuencia:                              IE3            2 . IB1-2              2 . IC1-2
                   IR = IC2 + IB3 = IC2 + --------- = IC2 + -------------- = IC2 + ------------------
                                             hFE3              hFE3                hFE1-2 . hFE3

                                                                    IR
vale decir:                                     IC2 = -------------------------------     (IV.33.)
                                                       1 + (2 / hFE1-2 . hFE3)

por lo que comparando con el resultado obtenido en (IV.32.) se aprecia también ahora una ventaja con respecto al circuito
anterior ya que aún para bajos valores de hFE , prácticamente no existirá diferencia entre IC2 e IR .

        En consecuencia, con esta fuente espejo modificada y en primera aproximación o bien en forma práctica se podrá
determinar la corriente de utilización mediante:

                                                            VCC - 2 . VBEu1-3
                                                IC2 = IR = ------------------------        (IV.34.)
                                                                     R


IV.4.3.- Fuente de Corriente WIDLAR:

          Algunas de las características deseables que deben ofrecer estos circuitos requeridos para la polarización de los
circuitos integrados lineales, entre ellos las etapas amplificadoras diferenciales, son las de a) entregar corrientes de
utilización poco dependientes de los valores de las tensiones de alimentación de modo que tales circuitos integrados no se
encuentren limitados a ser alimentados por un determinado valor de tensión de alimentación, b) proporcionar altos valores
de resistencia de salida de manera de conseguir los mas altos valores de Rechazo al Modo Común y c) permitir el
establecimiento y control de bajos valores de corriente de utilización sin requerir resistores R de alto valor que compliquen
o impidan su integración.

          Precisamente el perfeccionamiento de los aspectos señalados anteriormente, admitiendo las limitaciones de los
circuitos recién estudiados se logra en el circuito WIDLAR que se representa en la figura IV.23. En este circuito, el hecho
de haberse incorporado un resistor en uno de los emisores del par de transistores que conforman la fuente de corriente, hace
que las mallas de entrada de los mismos ya dejen de ser espejo una de la otra, con lo que planteando la ecuación asociada a
dichas mallas se tiene:

                            VBE2 = VBE1 - IC2 . RE2           (IV.35.)       con lo que es de esperar que     IC1 > IC2



                                                               127
                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

         Para establecer dicha relación de desigualdad, consideraremos nuevamente la ecuación del diodo base-emisor en
su primera aproximación:

                                           (VBE / VT)
                             IC = Is . e                       de donde          VBE = VT . ln (IC / Is )

por ello, planteando dos ecuaciones similares, una para T1 y la otra para T2 y reemplazando en la expresión (IV.35.):

 VT . ln (IC2 / Is ) - VT . ln (IC1 / Is ) + IC2 . RE2 = 0              o sea:                VT . ln (IC1 / IC2 ) - IC2 . RE2 = 0

en consecuencia el resistor RE2 que permite disminuir IC2 con respecto a IC1 resulta:

                           VT          IC1                                                               VCC - VBEu1
                    RE2 = ------- . ln (---------)               (IV.36.)    en donde además:               IC1 = -------------------
(IV.37.)
                             IC2           IC2                                                                R

          A través de los ejemplos numéricos veremos como emplear estas expresiones tanto para proyecto como para el
análisis de circuitos, y verificaremos asimismo la medida en que pueden imponerse relaciones de hasta 100 veces entre los
valores de IC1 e IC2 , así como el grado de dependencia de la corriente de utilización IC2 con respecto a las variaciones en
el valor te la tensión de alimentación VCC .

          En cuanto a la resistencia de salida de este fuente de corriente la misma es compatible con la de una etapa con
resistencia de emisor sin puentear, de modo que ahora considerando:

                                                         RE2
                     Ro2 = hoe2-1 . (1 + hfe2 . ----------------------- )        con   RT = R // hib1        (IV.38.)
                                                 RE2 + RT + hie2

IV.4.4.- Fuente de Corriente CASCODE:

          En este caso la configuración se halla constituida por cuatro transistores tal como se observa en la figura IV.24.
Tanto los transistores T3 como T4 poseen su juntura base-colector en cortocircuito por lo que se hallan funcionando como
diodos, sobre los cuales se desarrollan las tensiones de umbral VBEu3 = VBEu4 = 0,6 V. En consecuencia, la corriente a lo
largo del resistor R resulta ser:
                                                               VCC - 2 . VBEu3-4
                                                       IR = ------------------------
                                                                      R

         Despreciando las pequeñas corrientes de base IB2 e IB4 y atento la conexión directa de colector de T3 con emisor
de T4 , se tendrá IC4 = IC3 = IR luego, por tratarse de una configuración espejo entre T1 y T3 se tendrá también:
IC1 = IC3 y debido nuevamente a la conexión directa del emisor de T2 al colector de T1 : IE2 = IC1 = IC2 = IR por lo
que:

                                                               VCC - 2 . VBEu3-4
                                                   IC2 = IR = ------------------------        (IV.39.)
                                                                        R

           Veremos seguidamente el error que se comete al aceptar dicha igualdad:




                                                                  128
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




                                           1
         IE2 = IC2 + IB2 = IC2 . ( 1 + --------- )        por conexión directa:        IC1 = IE2     y por espejo:   IC3 = IC1
                                         hFE2

por lo tanto:                           1                                                                    2
                  IC3 = IC2 . ( 1 + --------- )       Asimismo:       IE4 = IC3 + IB3 + IB1 = IC3 . ( 1 + --------- )
                                      hFE2                                                                  hFE3

por lo que reemplazando I por la expresión anterior:
                                                            1                  2
                                      IE4 = IC2 . ( 1 + --------- ) . ( 1 + --------- )
                                                           hFE2               hFE3

         Por otro lado:                                                     IC2
                                IR = IC4 + IB4 + IB2 = IE4 + IB2 = IE4 + ---------               por lo que reemplazando IE4
                                                                           hFE2
y operando matemáticamente:
                                                            1                  2           IC2
                                      IR = IC2 . ( 1 + --------- ) . ( 1 + --------- ) + --------
                                                          hFE2               hFE3          hFE2

                                                   2              1                2                1
                            IR = IC2 . [ ( 1 + --------- ) + ( -------- ) + ( -------------- ) + ( -------- ) ]
                                                 hFE3            hFE2         hFE3 . hFE2          hFE2

         Si suponemos iguales a los hFE, despreciando el término
                                                                         2                 4
                                                                     ---------   <<     ---------
                                                                       hFE2               hFE

                                                               IR
vale decir:                                     IC2 = ------------------------        (IV.40.)
                                                       1 + ( 4 / hFE2-3)

         Se observa que en esta fuente de corriente si se toma como corriente de utilización IC2 al valor que arroja la
ecuación (IV.39.), la relación (IV.40.) expresa que se estará cometiendo un error igual al doble del que se tiene en la fuente
de corriente espejo (expresión (IV.32.). Quiere decir que desde el punto de vista de errores por bajo valor de hFE , esta
fuente posee claras desventajas respecto de las anteriores. Veremos que la configuración privilegia al parámetro Resistencia
de Salida, ya que en términos de dependencia de las variaciones de la fuente de alimentación y valores altos de R para
pequeñas corrientes se halla en pié de igualdad con la fuente de corriente espejo.
                                                               129
                                          IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


         Desde el punto de vista dinámico puede interpretarse que la resistencia de salida del transistor T1 , es decir

                    1
         ro1 = -------------   cumple la función de una resistencia conectada en el emisor de T2 sin puentear, por lo que la
                η1 . gm1       resistencia de salida de T2 que es la resistencia de salida de esta fuente, resultará igual a:

                                                  ro1
                   Ro2 = ro2 . (1 + hfe2 . --------------------- )           con     RT = R // (2.hib3-4 )         y dado que
generalmente:
                                              ro1 + RT + hie2

                   ro1 >> ( RT + hie2 )        finalmente se tendrá:        Ro2 = ro2 . (1 + hfe2 )   (IV.41.)

         La expresión (IV.41.) la mayoría de las veces permite estimar la gran resistencia de salida que proporciona esta
fuente de corriente y que por tal característica justifica el empleo de 4 transistores. Sin embargo conviene tener presente
que dado que desde el punto de vista estático:

                          VBE4 - VBE2 - VCE1 + VBE1 = 0 de modo que VCE1 = VBEu = 0,6 V
si bien la saturación de estos transistores se ubica en solo 200 o 300 mV, esta polarización se encuentra muy cercana a
dicha zona haciendo peligrar un elevado valor para ro1 que satisfaga la desigualdad antes considerada

          Cabe puntualizar asimismo que por los elevados valores que arrojan los cálculos a realizar por la expresión
(IV.41.), muchas veces de decenas de Mohm, una vez más el modelo aproximado del transistor bipolar que hemos utilizado
para la obtención de Ro2 puede volver a ser demasiado impreciso por no contemplar a la resistencia de transición base-
colector rµ motivo por el cual y como se anticipara en algún párrafo precedente, dicha solución solo nos permite estimar tal
parámetro ya que en la práctica generalmente el mismo será inferior, especialmente en transistores integrados tipo PNP.

IV.4.5.- Fuente de Corriente WILSON:

         Si se deseara obtener una fuente de corriente mas inmune a los bajos valores de hFE de sus transistores, medido en
términos de igualdad entre IR e IC2, la configuración estudiada precedentemente puede modificarse resultando así la
llamada fuente de corriente WILSON que responde al esquema de circuito representado en la figura IV.25.

         En dicho circuito, recorriendo la malla integrada por VEE , R, malla de entrada del transistor T2, cortocircuito
entre base y colector de T1 y malla de entrada de T1-3, se plantea la siguiente ecuación:
                                                                                     VEE - 2 . VBEu1-2
               VEE - IR . R - VBE2 - VBE1 = 0               de donde:        IR = ------------------------ (IV.42.)
                                                                                            R




                                                                130
