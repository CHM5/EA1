                                                                              II - Amplificadores Monoetapa de Bajo Nivel

CAPITULO II - Amplificadores Monoetapa de Bajo Nivel
II.1. - MODELO EQUIVALENTE DE PEQUEÑA SEÑAL PARA EL TRANSISTOR BIPOLAR:

II.1.1. - Introducción:

         En el Capítulo precedente se han tratado especialmente los conceptos de polarización y estabilización en
términos generales y particularmente para el transistor bipolar. El desarrollo de algunos de dichos temas requirió
introducir a la señal a amplificar, hablar de la excursión y asignarle un tamaño lo suficientemente grande como para
permitir su visualización acorde con nuestra capacidad visual. Así fue que por ejemplo, en los cálculos numéricos
realizados pudo constatarse que la amplitud de las componentes dinámicas tomaron el mismo orden de magnitud de
las componentes estáticas o de polarización.

          Como ya hemos adelantado, esta forma operativa en la práctica tiene lugar en las etapas amplificadoras de
potencia y en algunas excitadoras de las anteriores, pudiéndoselas clasificar como etapas de gran señal. Pero en la
electrónica analógica la mayoría de los transductores que recogen información y la transforman en una magnitud
eléctrica, se comportan con muy bajo rendimiento por lo que la amplitud de dicha señal eléctrica resulta
notoriamente insuficiente como para excitar a dichas etapas de gran señal.

         Se requiere entonces la utilización de otras etapas amplificadoras, a colocar entre el transductor y las de
gran señal, en las cuales, comparativamente, las componentes dinámicas resultan marcadamente inferiores respecto a
la capacidad potencial de excursión de las mismas por lo que se las suele llamar etapas amplificadoras de bajo nivel
o de pequeña señal que son las que comenzaremos a estudiar en este Capítulo.

         Tal como se justificara en el Apartado I.8. del Capítulo precedente la característica de transferencia de este
tipo de etapas puede considerarse lineal, el parámetro distorsión pierde relevancia y las potencias en juego son muy
reducidas, por lo que el tipo de estudios a realizar sobre ellas deja de ser gráfico o semigráfico aplicándose en
cambio la teoría de los cuadripolos lineales.

         En tal sentido, a continuación se considerará al transistor perfectamente polarizado y operando en bajo
nivel, dentro de un pequeño sector en la zona activa o lineal de sus características. Así el transistor bipolar se podrá
considerar como un cuadripolo, con su par de terminales de entrada y su correspondiente par de salida en las
configuraciones E.C., B.C. ó C.C. según corresponda, expresando su comportamiento mediante las ecuaciones que
relacionan a las corrientes y tensiones en los terminales de entrada y salida.

II.1.2. - Modelo Incremental del Transistor Bipolar:

         En esta parte del estudio se trata de explicar el comportamiento dinámico del transistor bipolar mediante la
investigación del mismo desde sus pares de terminales aplicando toda la teoría de los cuadripolos lineales.

        A partir del análisis físico del transistor, para el mismo puede realizarse un modelo circuital válido para
componentes dinámicas de amplitud reducida que se reconoce como modelo incremental para la configuración
emisor común, tal como se representa en la figura II.1.

        En dicho circuito r’b es la parte ohmica de la resistencia de entrada o del diodo base-emisor, también
llamada resistencia de extensión de la región de base. Puede variar entre alguna decena de Ohm hasta unos 100 o
200 Ohm.

         rbe por su parte es la resistencia de la juntura base-emisor, similar a las resistencia de unión o de juntura de
un diodo, ya definida con anterioridad. El terminal b’ corresponde a un punto interno del transistor en donde se
puede considerar activa a la región de la base. De acuerdo con la expresión (I.4.) y considerando la relación          IC
= hFE . IB se obtiene:

                                                    VT         VT
                                             rbe = ------- = -------- . hFE     (II.1.)
                                                    IB         ICQ


                                                                                                                      61
                                                                            II - Amplificadores Monoetapa de Bajo Nivel

         ro es la resistencia de salida del transistor de la cual también ya nos ocupáramos con anterioridad
relacionándola con la pendiente de las curvas características de salida del transistor. Enseguida profundizaremos esta
interpretación.

          gm es la llamada transconductancia del transistor que se define para la salida en corto circuito para las
señales y la tensión v’ que controla al generador de corriente de salida es la diferencia de potencial presente en
extremos de la resistencia de la juntura base-emisor de la entrada. Aplicando la condición en que se define gm sobre
el circuito de la figura II.1. se tiene:

                                                                                               Ic     ]
         Para   vce = 0    o bien    vCE = VCEQ         Ic = gm . v’    por lo que     gm = --------- ]
                                                                                                 v’ ] vce = 0




         Existe una relación entre los parámetros físicos de los transistores bipolares y los llamados parámetros
híbridos con los que se estudian a los cuadripolos lineales. Así es que por definición uno de dichos parámetros es hfe
= gm . rbe , entonces de (II.1.) y con la aproximación hfe = hFE:

                                                              ICQ
                                                        gm = --------      (II.2.)
                                                               VT

con lo que se verifica que gm aumenta linealmente con la corriente de polarización ICQ . Luego, para la temperatura
Tamb normal de 25 º C resulta:
                                                     ICQ
                                             gm = ------------- = 40 . ICQ    (II.3.)
                                                   25 . 10-3

         Con respecto a la resistencia de salida, si consideramos una curva de salida para emisor común con
suficiente detalle gráfico, tal como se observa en la figura II.2. dicho parámetro puede ser interpretado mediante los
incrementos ∆VCE y ∆IC . En la misma gráfica y por la prolongación de las curvas hacia el segundo cuadrante, se
tiene que todas ellas interceptan al eje de absisas en el valor de la tensión de Early (VA ), de modo que:

       ∆VCE                                      VA                                        VA              1
ro = --------- ; por triángulos semejantes: ro = --------   e incorporando la (II.2.) ro = ----------- = ----------   (II.4.)
       ∆ IC                                      ICQ                                     VT . gm       η . gm

que, como se ve, resulta inversamente proporcional a la corriente de polarización ICQ . El coeficiente η, resultado del
cociente entre la tensión térmica sobre la tensión de Early, para transistores integrados de bajo nivel, tipo NPN, en
donde VA varia entre unos 100 y 120 V se encuentra comprendido entre los valores de 2 y 2,5 . 10-4 . Cuando

                                                                                                                            62
                                                                         II - Amplificadores Monoetapa de Bajo Nivel

el mismo integrado también contiene transistores PNP los mismos disponen tensiones de Early aproximadamente
mitad de los NPN por lo que el coeficiente η para los PNP suele estar comprendido entre los valores de 4 y 5 . 10-4.

II.1.3.- Modelo Híbrido simplificado del Transistor Bipolar:

         Despreciando la dependencia del funcionamiento del diodo base-emisor respecto de la tensión vce , la
asociación serie de la resistencia de extensión de base con la resistencia de la juntura base-emisor, arrojan como
resultado la resistencia de entrada del transistor bipolar para la configuración emisor común que resulta ser otro de
los cuatro parámetros híbridos con los que se suele estudiar a los cuadripolos lineales:

                                                       hie = r’b + rbe      (II.5.)

         Asimismo, en la salida del circuito de la figura II.1. en lugar de un generador de corriente controlado por
tensión, se puede utilizar un generador de corriente controlado por corriente, a cuyo efecto puede plantearse que en
la entrada del mismo circuito:

                          v’                                                                   hfe
                  Ib = ------   así , multiplicando ambos miembros por hfe :      hfe . Ib = ------ . v’
                         rbe                                                                   rbe

         Mientras hFE como ya se dijo resulta ser la ganancia estática de corrientes para emisor común, el nuevo
parámetro hfe que ahora se introdujo también es una ganancia de corriente para la misma configuración, solo que
relaciona ahora las componentes dinámicas de dichas corrientes con lo que se define como ganancia dinámica de
corrientes para emisor común. Conceptualmente ambos parámetros resultan bien distintos aunque numéricamente la
mayoría de las veces suelen ser iguales. Entonces, realizando nuevamente la aproximación hfe = hFE y teniendo en
cuenta la expresiones (II.1.) y (II.2.) se tendrá:

                                                         gm v’ = hfe . Ib      (II.6.)

         Otro de los parámetros híbridos es la llamada conductancia de salida para emisor común y con la base
abierta para las señales hoe cuya definición coincide con la inversa de la resistencia de salida ro del modelo
incremental de la figura II.1., es decir:
                                                                1
                                                        hoe = ------   (II.7.)
                                                                ro

          En conclusión, teniendo en cuenta las relaciones de equivalencia establecidas por las expresiones (II.5.),
(II.6.) y (II.7.) se llega al circuito equivalente de la figura II.3., llamado Modelo Híbrido Aproximado para Emisor
Común. Este circuito resulta de mucha utilidad para los estudios de etapas amplificadoras de bajo nivel por dicho
motivo los fabricantes de transistores bipolares que recomiendan su aplicación para este tipo de etapas, suministran
buena cantidad de información respecto de los mismos. Dicha información es obtenida por procedimientos de
medición, por lo que cuando se recurre a estos datos es muy importante tener en cuenta que:

a) se trata de parámetros puntuales, es decir que varían según el punto Q de polarización del transistor;

b) son afectados por la dispersión de fabricación de modo que las especificaciones resultan de un tratamiento
estadístico en donde los fabricantes suelen entregar solamente sus valores típicos o más representativos de la serie de
fabricación y que en la realidad su valor preciso estará normalmente comprendido entre ciertos valores limites
máximo y mínimo.

c) debido a los efectos reactivos presentes en ambas junturas, estos parámetros resultan fuertemente dependientes de
la frecuencia de trabajo encontrándose que solo para el rango de bajas frecuencias y C.C. poseen valores reales. Las
especificaciones generalmente se realizan tomando como señal de prueba a una señal senoidal de 1000 Hz.
representativa de la condición en que resultan valores reales.




                                                                                                                    63
                                                                         II - Amplificadores Monoetapa de Bajo Nivel




d) así como el resto de las características de un transistor bipolar, estos parámetros son dependientes de la
temperatura ambiente por lo que nuevamente los fabricantes proporcionan sus valores para una dada temperatura, en
general Tamb = 25 º C.

II.2. - ANÁLISIS DE UNA ETAPA AMPLIFICADORA COLECTOR COMÚN:

         Para esta configuración amplificadora en la figura II.4 se representa un circuito típico en donde puede
comprobarse que en un circuito equivalente dinámico, la fuente de excitación, simbolizada por el generador Vs en
serie con la resistencia interna Rs, se encuentran conectada entre el terminal de base del transistor y masa. La carga
mientras tanto, simbolizada por la resistencia RL , se halla conectada entre el terminal de emisor del transistor y masa
y, finalmente el terminal de colector del transistor, a través de la fuente de alimentación se encuentra a potencial
dinámico de masa.

         Se deduce entonces que la configuración amplificadora es de colector común. En razón de que los análisis
dinámicos que siguen requieren la utilización de alguno de los modelos de bajo nivel recién vistos y atento a que
dichos parámetros dependen del punto de operación estático, veremos primeramente las condiciones de polarización
de este circuito.

II.2.1. - Estudio de la polarización de un circuito amplificador Colector Común:

          Vale aclarar que no obstante tratarse de otra configuración, los conceptos de polarización y estabilización
vistos para el circuito amplificador emisor común son enteramente aplicables ahora ya que si un transistor se
encuentra convenientemente polarizado funcionará como amplificador lineal en cualquiera de las tres
configuraciones. Por ello para el estudio de las componentes continuas del nuevo circuito procederemos de manera
similar, es decir en primer lugar realizaremos el circuito equivalente estático aplicando el Teorema de Thevenin
entre base y tierra en la malla constituida por el divisor de la base, para lo cual empleamos las mismas ecuaciones
(I.23.) y (I.24.).

         Dicho circuito equivalente se ha representado en la figura (II.5.). Comparando a este nuevo circuito
equivalente, con el de la figura I.25. ya estudiado se observa que la única diferencia es que ahora el circuito de
colector no contiene ninguna resistencia RC y por lo tanto la resistencia de carga estática se encuentra conformada
solo por RE. Entonces llevando a cabo un estudio similar en la malla de entrada se obtendrá:

                                                                                                                     64
                                                                           II - Amplificadores Monoetapa de Bajo Nivel


                                                          VBT - VBEu
                                                  ICQ = -----------------------    (II.8.)
                                                         RE + (RBT /hFE )

debiéndose cumplir la condición de estabilización     RE >> (RBT /hFE )

         Luego de la malla de salida resulta:      VCEQ = VCC - ICQ . RE          (II.9.)




         Con los valores calculados según las expresiones (II.8.) y (II.9) que preceden, es posible realizar toda la
verificación necesaria para establecer la aptitud del punto Q para que el transistor se desenvuelva en forma activa y
lineal.

II.2.2.- Comportamiento Dinámico del amplificador Colector Común:

         Bajo el principio de superposición ahora corresponde realizar el estudio del comportamiento del circuito
frente a una señal de baja frecuencia. Para tal fin el primer paso que corresponde realizar es un circuito equivalente
para dichas componentes, considerando que a la menor frecuencia de operación las reactancias capacitivas pueden
despreciarse y anulando la fuente estática por considerar un corto circuito a masa el filtro de la misma. En
consecuencia un primer circuito equivalente dinámico se representa en la figura (II.6.).

         En los estudios de bajo nivel interesa conocer tanto la resistencia de entrada como la de salida que este
circuito amplificador presenta, ya sea a la fuente de excitación como a la carga. También será de nuestro interés el
conocimiento de la forma de transferir a las señales desde la entrada a la salida por parte del amplificador,
determinando alguno o algunos de los cuatro parámetros transferencia que pueden plantearse, a saber: AV , AI , GM y
RM .

          Si bien los modelos circuitales de bajo nivel contienen parámetros de emisor común, dichos modelos tienen
en cuenta el funcionamiento dinámico de bajo nivel del transistor en sí, independientemente de la configuración
amplificadora. Por tal motivo pueden reemplazar al transistor en cualquier circuito, por ejemplo lo puede hacer en la
figura II.6. cuidando de respetar los circuitos externos conectados a cada uno de los terminales del transistor. Ello se
concreta en el circuito equivalente dinámico realizado en la figura II.7.

         En dicho circuito observamos que la resistencia de carga dinámica es ahora:         Rd = RE // RL    (II.10.)

         También previendo el caso en que el valor de Rd de la expresión (II.10.) sea comparable con la resistencia
de salida del transistor ro = (1/hoe ) , se define una nueva resistencia de carga según la expresión:
                                                      Rd‘ = Rd // ro    (II.11.)



                                                                                                                     65
                                                                              II - Amplificadores Monoetapa de Bajo Nivel

         En el nodo de emisor de este circuito, aplicando la 1ra. ley de Kirchoff se determina que la corriente que
atraviesa dicha resistencia Rd‘ resulta ser:
                                                    Ie = Ib + hfe . Ib = Ib . (1 + hfe ) (II.12.)

y por ello, la tensión de salida será:                       Vo = Ib . (1 + hfe) . Rd‘         (II.13.)

         En el circuito de la figura II.7., sobre la resistencia Rd‘ circula una corriente que es suma de la corriente de
base Ib y la que impulsa el generador controlado hfe . Ib . De acuerdo con el resultado de la ecuación (II.13.), es
posible realizar un nuevo circuito equivalente en donde circule una única corriente, la de base Ib en el cual, para que
la tensión de salida Vo no cambie, la resistencia del circuito de emisor Rd‘ se incremente al valor (1 + hfe ) . Rd‘, tal
como se indica en el circuito de la figura II.8.




         En los estudios que acabamos de iniciar se define como Resistencia de Entrada del Transistor Cargado en
Colector Común (Ri), a la relación entre la tensión y la corriente en el terminal de entrada o de excitación del
transistor, en esta configuración el terminal de base:
                                                              Vbt
                                                       Ri = -------    (II.14.)
                                                              Ib

En el circuito: Vbt = Vo + Ib . hie      ; reemplazando Vo por la ecuación (II.13.):

                                               Vbt = Ib . [hie + (1 + hfe) . Rd‘]        (II.15.)

         En consecuencia:                                Ri = hie + (1 + h fe) Rd‘         (II.16.)

         La última ecuación constituye una propiedad específica de la configuración colector común y muchas veces
interesa estudiar como afectan las redes de polarización, para lo que en este caso se define otra resistencia de
entrada, la correspondiente al Amplificador Colector Común:

                                   Vbt
                            RiA = -------       (II.17.), siendo en este caso:       RiA = Ri // RBT      (II.18.)
                                    Ii

       Otro de los parámetros que se incluyen en los estudios de las etapas de bajo nivel es la Amplificación o
Ganancia de Tensión del Amplificador, según la definición:

                                                        Vo
                                                AV = --------    (II.19.)
                                                        Vbt
y para la configuración Colector Común se determina por reemplazo de Vo y Vbt tal como lo expresan las
ecuaciones (II.13.) y (II.15.):
                                                (1 + hfe) . Rd‘
                                                                                                                      66
                                                                               II - Amplificadores Monoetapa de Bajo Nivel

                                                AV = ------------------------------          (II.20.)
                                                       [hie + (1 + hfe) . Rd‘]

         Definida la Resistencia de Entrada del Amplificador Colector Común, desde el punto de vista de la fuente
de excitación, el circuito amplificador puede reemplazarse por dicha resistencia de entrada, tal como se observa en la
figura II.9. y a partir de ella es posible determinar la Amplificación o Ganancia de Tensión del Sistema
Amplificador, de acuerdo con el siguiente detalle:

             Vo        Vo        Vbt          Vbt                                                              RiA
     AVs = -------- = ------- . -------- = AV . -------   y en el circuito de la figura II.9.      Vbt = Vs . --------------
             Vs        Vbt        Vs            Vs                                                           RiA + Rs

         Se define también, la Resistencia de Entrada del Sistema Amplificador                    Ris = RiA + Rs           (II.21.)
con lo que:
                                                        RiA
                                            AVs = AV . -------     (II.22.)
                                                        Ris

        La ecuación (II.16.) expresa que esta configuración presenta un ALTO VALOR DE RESISTENCIA DE
ENTRADA en comparación con la correspondiente solo al transistor en emisor común ya que la resistencia de carga
dinámica se refleja sobre la base del transistor amplificada al valor (1 + hfe) . Rd’.

         Cabe notar sin embargo que dicha característica, que como se remarcó precedentemente, es inherente
exclusivamente a la configuración, puede ser enmascarada o apantallada por el circuito auxiliar o de polarización del
circuito de base del transistor, tal como lo expresa la ecuación (II.18.).

          La expresión (II.20.) por su parte, esta indicando que la configuración resulta incapaz de proveer ganancia
de tensión: ya que en el mejor de los casos dicha ganancia puede llegar a ser unitaria, debiendo notarse que también
ésta resulta ser una característica típica de la configuración y la misma nuevamente puede llegar a empeorarse
(pérdida de tensión superior) nuevamente por la presencia de la red de polarización, tal como lo detalla la ecuación
(II.22.).

          Asimismo, a diferencia del amplificador emisor común, esta configuración no introduce desfasaje alguno
entre las tensiones de entrada y salida y si se deseara una transferencia unitaria, es decir Vo = Vbt debería cumplirse
con la condición:
                                                       Rd’ . (1 + hfe ) >> hie     (II.23.)

resultando así un colector común que por dicha característica recibe el nombre de ETAPA SEGUIDORA o
SEGUIDOR POR EMISOR, haciendo ello referencia a que la tensión de salida SIGUE EN MODULO Y FASE A
LA TENSIÓN DE ENTRADA.

         Por otra parte, si volvemos al circuito equivalente de la figura II.7. es posible centrar la atención sobre el
circuito de emisor e individualizar la corriente de salida Io circulando por la carga RL, Se define la Amplificación o
Ganancia de Corriente del transistor cargado en colector común:

                                                                 Io
                                                          AI = -------        (II.24.)
                                                                 Ib
y en el circuito, llamando RE’ = RE // ro     se tiene:

                                                                                 RE’
                                                      Io = (1 + hfe) . Ib . --------------
                                                                             RE’ + RL




                                                                                                                                67
                                                                             II - Amplificadores Monoetapa de Bajo Nivel




por lo que dicha ganancia de corriente es:

                                                                    RE’
                                              AI = (1 + hfe) . --------------        (II.25.)
                                                                RE’ + RL

También, la Ganancia de Corriente del Amplificador:

                                           Io                       RE’             RBT
                                    AIA = ------ = (1 + hfe) . -------------- . --------------   (II.26.)
                                            Ii                   RE’ + RL        RBT + Ri

         Con ello se demuestra que la configuración colector común puede proporcionar ganancia de corriente,
potencialmente de valor (1 + hfe ) y normalmente más baja debido a la presencia de las redes de polarización en
emisor y en base, tal como lo explica la ecuación (II.26.).

        Por último, pasamos a definir y determinar la Resistencia de Salida del Transistor en la Configuración
Colector Común con su circuito de excitación (Ro).

          La definición de una resistencia de salida no es tan sencilla como los demás parámetros ya calculados. Para
facilitar su interpretación nos ubicamos en la modalidad que emplearíamos en el laboratorio para medirla. En ese
caso lo que se haría es retirar la carga, desactivar el generador de excitación (reemplazarlo por su respectiva
resistencia interna), excitar desde el terminal de salida colocando un generador de tensión de prueba en el mismo
lugar donde antes estaba la carga y medir dicha tensión, así como la corriente que tomaría el circuito. Dicho circuito
de interpretación se observa en la figura II.10.

         En ese circuito equivalente se ha marcado a la corriente de emisor Ie en el terminal correspondiente. En
oportunidad en que calculáramos a la resistencia de entrada se forzó a que por la rama de la resistencia total
equivalente del circuito de emisor (que hemos llamado Rd’) , circulara la corriente de base y para que la tensión Vo
no se modificara se cambió el valor de resistencia de dicha rama al valor (1 + hfe ) . Rd’. Tal característica es una
propiedad de la unión base-emisor y puede describirse diciendo que las resistencias (en general impedancias) del
circuito de emisor se reflejan sobre la base, amplificadas en (1 + hfe ) veces.

        Ahora, a partir del circuito equivalente de la figura II.10. haremos el proceso inverso, es decir imponiendo
la condición de que las diferencias de potencial de todas las ramas no se modifique, hallaremos otro circuito
equivalente forzando a que las corrientes en las diversas ramas del circuito de base se incremente en (1 + hfe ), es
decir pase a nivel de corriente de emisor Ie. Es evidente que para que ello ocurra, las resistencias (en general
impedancias) conectadas en dichas ramas del circuito de la base, deben disminuir (1 + hfe ) veces.

        Entonces, con dicha relación de equivalencia del circuito de la figura II.10. se puede pasar a otro,
equivalente a aquel, tal como se observa en la figura II.11. de tal manera que la resistencia de salida que se busca es:
                                 Vo                                  (Rs//RBT)        hie
                                                                                                                     68
                                                                             II - Amplificadores Monoetapa de Bajo Nivel

                            Ro = --------       (II.27.)       Ro = --------------- + -------------     (II.28.)
                                   Io                               (1 + hfe )       (1 + hfe )

       Mas tarde si se incluye la red de polarización de emisor la Resistencia de Salida del Amplificador Colector
Común resulta ser:

                RoA = Ro // RE       (II.29.)      y respecto al Sistema Amplificador:         Ros = RoA // RL     (II.30.)

siendo ambas normalmente dominadas por el bajo valor usual que adopta Ro de la ecuación (II.28.) y que también
constituye una característica particular de la configuración.

II.2.3. - Ejemplo del Amplificador Colector Común:

         El ejemplo de aplicación consiste en verificar el comportamiento del circuito amplificador que se representa
en la figura II.12. Como se vé, en dicho circuito se han indicado los valores y tipo de los componentes que lo
constituyen.




                                                       R2                100
         De (I.23.):                  VBT = Vcc . ------------- = 9 . ------------- = 6,77 V
                                                    R1 + R2            100 + 33

                                        R1 . R2          100 . 33 . 103
y de (I.24.):                    RBT = -------------- = -------------------- = 24,8 KOhm
                                         R1 + R2            100 + 33

                               VBT - VBEu             6,77 - 0,7
         A partir de (II.8.): ICQ = ----------------------- = ------------------- = 3,37 mA
                                     RE + (RBT /hFE )         (1,8 + 0) . 103

Para esta corriente, del Manual se obtiene un hFE = 110 por lo que (RBT / hFE) = 24800/110 = 225 Ohm que no es
del todo despreciable frente a RE = 1,8 KOhm, por lo que recalculando ICQ :

                                                   6,77 - 0,7
                                      ICQ = ------------------------- = 3 mA no del todo estabilizados.
                                             (1,8 + 0,225) . 103
                                                                                                                              69
                                                                              II - Amplificadores Monoetapa de Bajo Nivel


         Entonces, de (II.9.):         VCEQ = VCC - ICQ . RE = 9 - 3 . 1,8 = 3,6 V

         hora recurrimos nuevamente al Manual para la obtención de los parámetros híbridos. El fabricante
proporciona sus valores típicos absolutos para IC = 1 mA - VCE = 3 V - f = 1 Khz. - TA = 25 ºC y también
suministra las leyes de variación de dichos parámetros con respecto a la corriente IC. Operando con ellos para nuestra
ICQ = 3 mA se obtiene:

hfe = 0,9 . 100 = 90   - hie = 0,4 . 3,5 . 103 = 1,4 KOhm -       hoe = 4 . 15,6 . 10-6 = 62,4 . 10-6    y   ro = 16 KOhm

                                        1,8 . 0,3 . 103
Entonces de (II.10.): Rd = RE // RL = -------------------- = 257 Ohm y dado el valor de ro , se verifica que Rd’ = Rd
                                         1,8 + 0,3
En consecuencia de (II.16.):

                   Ri = hie + (1 + h fe) Rd‘ = 1,4 .103 + (1 + 90) 0,257 .103 = (1,4 + 23,4) .103 = 24,8 KOhm

                                                           24,8 . 24,8 . 103
De acuerdo con (II.18.):               RiA = Ri // RBT = ----------------------- = 12,4 KOhm
                                                             24,8 + 24,8

con lo que por (II.21.)                Ris = RiA + Rs = 12,4 . 10 + 12 . 10 = 24,4 KOhm

                                                        (1 + hfe) . Rd‘               23,4
Reemplazando en (II.20):                     AV = ------------------------------ = ------------ = 0,94
                                                    [hie + (1 + hfe) . Rd‘]          24,8

                                                   RiA              12,4
y de acuerdo a (II.22.):               AVs = AV . ------- = 0,94 . --------- = 0,48
                                                    Ris              24,4

Como puede comprobarse en este circuito se cumple con Rd’ . (1 + hfe ) >> hie en el orden de 15 veces y sin
embargo la ganancia de tensión AV no alcanza a ser unitaria (0.94) y lo que es peor, esta característica del colector
común se pierde en términos de AVs debido a la reducción a la mitad de RiA por la presencia de la red de
polarización de base. Por el contrario, se constata que en la entrada se prefirió lograr la adaptación de impedancias
(Rs = RiA ).

         Por otra parte, para cálcular la ganancia de corriente, previamente calculamos:

                                                       1,8 . 16 . 103
                                       RE’ = RE//ro = ------------------- = 1,62 KOhm
                                                          1,8 + 16
                                                              RE’                   1,62
en consecuencia de (II.25.):           AI = (1 + hfe) . -------------- = 91 . ---------------- = 76,8
                                                RE’ + RL               1,62 + 0,3

                                                 RE’             RBT                     24,8
en tanto que de (II.26.): AIA = (1 + hfe) . -------------- . -------------- = 76,8 . ------------------ = 38,4
                                              RE’ + RL         RBT + Ri               24,8 + 24,8

         Finalmente a los efectos de determinar las resistencias de salida determinamos:

                                                     12 . 24,8 . 103
                                      Rs // RBT = ----------------------- = 8,09 KOhm
                                                       12 + 24,8

por lo que de acuerdo a (II.28), (II.29.) y (II.30):

                                                                                                                            70
                                                                           II - Amplificadores Monoetapa de Bajo Nivel

                         (Rs//RBT)           hie         8,09 . 103       1,4 . 103
                  Ro = --------------- + ------------- = -------------- + -------------- = 88,9 + 15,4 = 104,3 Ohm
                          (1 + hfe )     (1 + hfe )          91              91

                                                         104,3 . 1800
                                      RoA = Ro // RE = ------------------- = 98,6 Ohm
                                                         104,3 + 1800

                                                           98,6 . 300
                                      Ros = RoA // RL = ----------------- = 74,2 Ohm
                                                          98,6 + 300

        Los otros dos parámetros transferencia pueden determinarse procediendo de la siguiente forma:

a) Conductancia de Transferencia o Transconductancia:

                              Io        (Vo/RL)          AVs       0,48
        Por definición GMs = ------- = ------------- = -------- = --------- = 1,6 (mA/V)
                              Vs           Vs            RL        300

b) Resistencia de Transferencia o Transresistencia:

                               Vo        Io . RL
        Por definición: RMA = ------- = ------------ = AIA . RL = 38,4 . 300 = 11,52 KOhm
                                Ii          Ii

          Finalmente el circuito amplificador de la figura II.12. puede ser interpretado mediante un circuito
equivalente dinámico, válido para pequeña señal, tal como el representado en la figura II.13., aclarándose que es solo
uno de los cuatro posibles, de acuerdo con el parámetro transferencia que se prefiera contemplar para un mejor
análisis.

II.3. - AMPLIFICADOR DE BAJO NIVEL TIPO EMISOR COMUN - Ejemplo:

         En este caso el circuito con sus correspondientes datos se proporcionan en la figura II.14. siendo oportuno
puntualizar que en esta oportunidad y a título de ejemplo, se ha utilizado el modelo equivalente Northon para
representar al circuito de excitación del amplificador. Se observa asimismo que ahora, para la señal, dicha fuente de
excitación se ha conectado entre los terminales de base y tierra del amplificador, mientras que la carga se encuentra
vinculada entre el terminal de colector y masa. Dado que simultaneamente y a través del condensador CE el terminal
de emisor se encuentra conectado a masa, se desprende que la configuración de este circuito es la de Emisor Común.

         Las variables que procederemos a estudiar son las mismas que se estudiaron para la configuración colector
común, para lo cual es necesario determinar los parámetros híbridos del transistor que sabemos dependen del punto de
reposo. En consecuencia pasamos a verificar las componentes estáticas de polarización:

                    R2                 18                                   R1 . R2         18 . 39 . 103
   VBT = Vcc . ------------ = 10 . ------------ = 3,18 V    ;        RBT = ------------- = ----------------- = 12,3 KOhm
                R1 + R2            18 + 39                                  R1 + R2           18 + 39




                                                                                                                           71
                                                                                    II - Amplificadores Monoetapa de Bajo Nivel




                                         VBT - VBEu              3,18 - 0,7
                               ICQ = ----------------------- = ------------------- = 2,07 mA
                                       RE + (RBT /hFE )        (1,2 + 0) . 103

Para esta corriente, del Manual se obtiene un hFE = 107 por lo que (RBT / hFE) = 12300/107 = 115 Ohm que resulta diez
veces menor que RE = 1,2 KOhm, y recalculando ICQ :

                                         3,18 - 0,7
                               ICQ = ------------------------- = 1,9 mA totalmente estabilizados.
                                      (1,2 + 0,115) . 103

                               VCEQ = VCC - ICQ . (RC + RE)= 10 - 1,9 . (2,2 + 1,2) = 3,54 V

        El circuito equivalente dinámico reemplazando el transistor por el modelo híbrido simplificado se obtiene el
esquema indicado en la figura II.15.

         Ahora recurrimos nuevamente al Manual para la obtención de los parámetros híbridos. El fabricante proporciona
sus valores típicos absolutos para IC = 1 mA - VCE = 3 V - f = 1 Khz. - TA = 25 ºC y también suministra las leyes de
variación de dichos parámetros con respecto a la corriente IC. Operando con ellos para nuestra ICQ = 1,9 mA se obtiene:

  hfe = 1 . 100 = 100      - hie = 0,6 . 3,5 . 103 = 2,1 KOhm -      hoe = 2 . 15,6 . 10-6 = 31,2 . 10-6    y   ro = 32 KOhm.

         Para esta configuración, la resistencia de entrada del transistor cargado en emisor común se redefine ahora como:

         Vbe
   Ri = -------         (II.14’.) con lo que para esta configuración:    Ri = hie       (II.31.)   cuyo valor es    Ri = 2,1 KOhm
          Ib

         Para el amplificador emisor común:

         Vbe                                                                                   2,1 . 12,3 . 103
 RiA = -------     (II.17’.), por (II.18.) en este caso:     RiA = hie // RBT           RiA = ----------------------- = 1,79 KOhm
         Ii                                                                                       2,1 + 12,3

         Con este tipo de fuente de excitación la resistencia de entrada del sistema amplificador resulta ser:

         Vbe                                                                                          1 . 1,79 . 103
 Ris = -------    (II.32.), y en este caso: Ris = RiA //Rs = hie // RBT//Rs         (II.33.)   Ris = -------------------- = 641,6 Ohm

                                                                                                                                    72
                                                                                       II - Amplificadores Monoetapa de Bajo Nivel

          Is                                                                                             1 + 1,79




                                                                                               2,2 . 32 . 103
Por otra parte, para cálcular la ganancia de corriente, previamente calculamos RC’ = RC//ro = ------------------- = 2,06 KOhm
                                                                                                 2,2 + 32

                          Io                                     RC’                                       2,06
en consecuencia    AI = -------      (II.34.)      AI = hfe . --------------      (II.35.)    AI = 100 . ---------------- = 37,05
                          Ib                                  RE’ + RL                                  2,06 + 3,5

                      Io                                       RBT                                              12,3
en tanto que: AIA = -------       (II.36.)       AIA = AI . --------------        (II.37.)    AIA = 37,05 . ------------------ = 31,65
                      Ii                                    RBT + Ri                                        12,3 + 2,1

y la ganancia de corriente del sistema será:

                      Io                                       Rs                                                1
en tanto que: AIs = -------       (II.38.)      AIs = AIA . --------------        (II.39.)     AIs = 31,65 . -------------- = 11,34
                      Is                                    Rs + RiA                                          1 + 1,79

                                   2,2 . 3,5 . 103
En este circuito: Rd = RC // RL = -------------------- = 1,3 KOhm            y dado el valor de ro , se verifica que Rd’ = Rd
                                     2,2 + 3,5

         La ganancia de tensión de la etapa amplificadora emisor común es:

        Vo                               - hfe .                                              - 100
AVA = -------      (II.40.)       AVA = -------- . Rd’ = - gm . Rd’          (II.41)     AVA = ------------ . 1,3 . 103 = - 61,9
       Vbe                                 hie                                                2,1 . 103

         Debe interpretarse el signo negativo como una inversión de fase de la tensión a la salida respecto de la de entrada.
Se comprueba que la etapa emisor común puede proporcionar simultaneamente ganancia de corriente y ganancia de tensión
superior a la unidad.

         Visto el circuito desde el terminal de salida se tendrá:

                                   Ro = ro        (II.42)           y su valor    Ro = 32 KOhm.

                                                                               32 . 2,2 . 103
                   RoA = Ro//RC         (II.43)        por lo que      RoA = -------------------- = 2,06 KOhm
                                                                                 32 + 2,2

                                                                               2,06 . 3,5 . 103
                    Ros = RoA//RL            (II.44)    por lo que      Ros = -------------------- = 1,3 KOhm
                                                                                 2,06 + 3,5

         Tomando como parámetro transferencia de interés a la ganancia de corriente de la etapa amplificadora, la misma
puede ser estudiada a través de un circuito equivalente tal como el de la figura II.16.


                                                                                                                                      73
                                                                             II - Amplificadores Monoetapa de Bajo Nivel

         Por último, los otros dos parámetros transferencia resultan:

                              Io            Io          AIA        31,65
         Por definición GMA = ------- = ------------- = -------- = ---------- = 17,68 (mA/V)
                              Vi         Ii . RiA       RiA        1790

                                 Vo        - Io . RL
         Por definición: RMs = ------- = ------------ = - AIs . RL = -11,34 . 3,5 . 103 = - 39,69 KOhm
                                  Is          Is

II.4. - AMPLIFICADOR DE BAJO NIVEL TIPO BASE COMUN - Ejemplo:

         Un circuito típico para esta configuración se representa en la figura II.17., en donde además se incluyen los datos
de los componentes del mismo con la finalidad de ir resolviendo un ejemplo numérico.

          Debemos observar que para la señal, es decir considerando todos los condensadores como cortocircuito, se tiene
un amplificador excitado entre el terminal de emisor del transistor y tierra, mientras que la carga se encuentra conectada
entre el terminal de colector y masa y paralelamente el terminal de base, a través del condensador CB en corto circuito se
encuentra conectado con masa. Es decir que el terminal de base es común a los circuitos de excitación o de entrada y al de
carga o de salida. Se trata de una configuración de configuración Base Común.




          En cuanto a la polarización del transistor, de cuya verificación nos ocuparemos seguidamente, debemos pensar
que si bien se trata de una configuración amplificadora diferente a las ya analizadas, si se pueden verificar adecuadas
condiciones de reposo expresadas en términos de ICQ y VCEQ (es decir como si se tratara de un emisor común) es razonable
consentir un satisfactorio comportamiento del transistor como amplificador en cualquier configuración tal como ya se
hiciera con el circuito de colector común.

          Con tal finalidad en la figura II.18. se ha llevado a cabo un circuito equivalente estático, consistente en tener en
cuenta que para tales componentes, todos los condensadores del circuito original de la figura II.17. se comportan como
circuitos abiertos. Un recorrido con detalle de esta topología nos permite verificar que para las componentes estáticas este
circuito es coincidente al de la figura I.24. para iguales componentes. El circuito de la figura I.24. ya fue estudiado con
detalle, no obstante ello reexaminaremos el nuevo circuito para comprobar que las condiciones de funcionamiento estático




                                                                                                                           74
