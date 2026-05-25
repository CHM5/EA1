                                                                                     II - Amplificadores Monoetapa de Bajo Nivel

son las ya conocidas. Para tal fin se aplica el Teorema de Thevenin entre el terminal de base y tierra, a lo largo de la malla
constituida por la fuente Vcc, R1 y R2 .

         La fuente de tensión y la resistencia equivalente de Thevenin resultan ser las mismas expresiones

                                    R2                                             R1 . R2
                   VBT = Vcc . -------------        (I.23.)                 RBT = -------------- = R1 // R2      (I.24.)
                                 R1 + R2                                           R1 + R2

Cuyos valores, para el ejemplo numérico son:

                                   47                                               47 . 100 . 103
                   VBT = 12 . ------------- = 3,84 V                         RBT = -------------------- = 31,97 KOhm
                               100 + 47                                               100 + 47

          En consecuencia se puede pasar a otro circuito equivalente mas simple, tal como el de la figura II.19. en donde
estamos indicando los sentido de referencia de corrientes y tensiones de modo que coincidan con los usados en los otros
circuitos ya estudiados. De la malla de entrada de este circuito surge la ecuación:

                                                   VBT - IB . RBT - VBE - IE . RE = 0

a partir de la cual, introduciendo las características del diodo base-emisor y de la ganancia hFE se obtiene la expresión que
permite obtener la corriente de polarización ya conocida:

                                                            VBT - VBEu
                                                   ICQ = -----------------------        (II.18.)
                                                          RE + (RBT /hFE )
y su valor es:
                   3,84 - 0,7                                                                   3,14
         ICQ = -------------------- = 0,95 mA       recalculando con hFE = 100         ICQ = ----------------------- = 0,87 mA
                (3,3 + 0) . 103                                                             (3,3 + 0,32) . 103

         Finalmente considerando la malla exterior del circuito equivalente de la figura II.19. al plantear la ecuación de
malla para la corriente ICQ se obtiene:

                                                   VCEQ = VCC - ICQ . (RC + RE )             (I.22.)

cuyo valor es:                                 VCEQ = 12 V - 0,87 . 10-3 . (4,7 + 3,3) . 103 = 5 V

         En cuanto al estudio del comportamiento dinámico, en la figura II.20. se ha realizado un primer circuito
equivalente para estas componentes, resultante de reemplazar al transistor por su modelo incremental simplificado en base a
los parámetros híbridos para emisor común respetando el conexionado exterior de los demás elementos constitutivos del
amplificador en la configuración de base común que estamos estudiando.

         A continuación tenemos en cuenta que de acuerdo a la ecuación (II.12.) el resultado de considerar la primer Ley
de Kirchoff en el nodo de emisor:
                                           Ie = Ib + hfe . Ib = Ib . (1 + hfe )

por lo que la tensión de entrada del circuito equivalente incremental del transistor puede expresarse ahora como:

                                                   Ie                           veb        hie               1
                             vbe = Ib . hie = ------------ . hie   o bien       ----- = ----------- = hib = ------    (II.45.)
                                               (1 + hfe)                         -Ie     (1 + hfe)          gm

          La ecuación (II.45.) establece la relación entre una tensión y una corriente de entrada de un cuadripolo transistor
con los sentidos de referencia para las mismas, coincidente con las que usualmente se utilizan en un cuadripolo, en donde el
terminal superior sería el de emisor mientras que el inferior y por lo tanto común con la salida el de base. De acuerdo a ello,




                                                                                                                                 75
                                                                                 II - Amplificadores Monoetapa de Bajo Nivel




dicha relación estaría representando la Resistencia de Entrada del Transistor en Base Común, que hemos llamado hib.
Además se establece en dicha ecuación la relación que existe entre este hib con los parámetros de emisor común (hie y hfe) y
con el parámetro incremental gm.

         Por otra parte si consideramos la fuente de corriente hfe . Ib del circuito de salida o colector, es posible hacer que
dicha fuente sea controlada por la corriente de entrada Ie en lugar de Ib, para cuyo fin también aquí introducimos la
ecuación (II.12.):
                                                  Ie                              hfe
                            hfe . Ib = hfe . ------------ . o bien  hfe . Ib = ----------- . Ie = hfb . Ie (II.46.)
                                              (1 + hfe)                         (1 + hfe)

estableciendo esta ecuación (II.46.) la relación de conversión del parámetro ganancia dinámica de corriente de emisor a
base común. Veamos los valores numéricos que corresponden al transistor usado en nuestro circuito y bajo las condiciones
de polarización ya determinadas. Para tal fin del manual extraemos que los valores típicos absolutos para IC = 1 mA -
VCE =3 V - f = 1 Khz. - TA = 25 ºC son:

                             hfe = 110      -   hie = 3,5 . 103 = 3,5 KOhm -         hoe = 15,6 . 10-6 (A/V)

suministrándose también las leyes de variación de dichos parámetros con respecto a la corriente IC. por lo que operando
con ellas para nuestra ICQ = 0,87 mA se obtiene:

    hfe = 1 . 110 = 110   - hie = 1,1 . 3,5 . 103 = 3,85 KOhm -         hoe = 0,9 . 15,6 . 10-6 = 14 . 10-6   y   ro = 71 KOhm.

con lo que los dos parámetros de base común resultan:

                             hie        3,85 . 103                                       hfe         110
                   hib = ----------- = -------------- = 34,7 Ohm = Ri          hfb = ----------- = -------- = 0,901
                          (1 + hfe)        111                                        (1 + hfe)     111

y las resistencias de entrada del amplificador y del sistema, en este caso serán:

   RiA = Ri//RE = hib //RE    (II.47.) y por los valores que adoptan ambas variables, normalmente             RiA = hib = 34,7 Ohm

                                         Ris = Rs + RiA = 300 + 34,7 = 334,7 Ohm

         Por otra parte, la Resistencia de Carga Dinámica es:

                                                         4,7 . 5 . 103
                                         Rd = RC//RL = ---------------- = 2,42 KOhm
                                                           4,7 + 5

         En lo que sigue supondremos que la resistencia de salida de esta configuración es tan grande que en el circuito
analizado puede suponerse (1/hoe ) un circuito abierto. Así, la ganancia de tensión para la configuración base común es:
                                                                                                                                76
                                                                                        II - Amplificadores Monoetapa de Bajo Nivel


            Vo                                - hfe                                                  110
     AV = -------       (II.48.)        AV = -------- . Rd = gm . Rd          (II.49)       AV = -------------- . 2,42 . 103 = 69,14
           Veb                                - hie                                               3,85 . 103

         Por comparación de las ecuaciones (II.41.) y (II.49.) se desprende que un base común gana en tensión, lo mismo
que un emisor común con igual resistencia de carga dinámica con la diferencia que el base común no introduce el desfasaje
de 180 º entre la tensión de salida y la de entrada.

         De igual forma a las otras configuraciones:
                                                                    RiA                34,7
                                                        AVs = AV . ------- = 69,14 . --------- = 7,17
                                                                    Ris               334,7

notándose una extrema disminución desde AV hacia AVs debido al reducido valor de RiA comparado con el correspondiente
a Rs. En cuanto a la ganancia de corriente:

       Io                            hfe            RC                 RC                                          4,7
AI = -------    (II.50.)    AI = ----------- . ------------ = hfb . -----------     (II.51.)       AI = 0,901 . ----------- = 0,437
       Ie                         (1 + hfe)     RC + RL             RC + RL                                     4,7 + 5

                      Io                                      RE                                                3,3
en tanto que: AIA = -------        (II.52.)    AIA = AI . ------------       (II.53.)       AIA = 0,437 . ------------------ = 0,432
                       Ii                                  RE + Ri                                         3,3 + 34,7

con lo que se verifica que la configuración base común no presenta ganancia de corriente.

          Realizaremos ahora el análisis detallado respecto de la resistencia de salida del transistor en la configuración base
común. A tal efecto partiendo del circuito equivalente de la figura II.20. y sólo para el transistor, con su entrada a circuito
abierto, procedemos a someterlo a la medición tal como se detalla en la figura II.21. En dicho circuito, planteando la
ecuación de malla se tiene:

                                                  V + (hfe + 1) Ib . (1/hoe) + Ib . hie = 0




                                                                                         hfe + 1
como la entrada se encuentra a circuito abierto Ie = 0, de modo que I = -Ib y como ---------- >> hie resulta que,
aproximadamente:                                                                             hoe
                                         I         hoe                  1
                                hob = ------ = ----------- o bien     ----- = ro . (hfe + 1)     (II.54)
                                        V       hfe + 1               hob
cuyo valor es:

                    hob = 14 . 10-6 /111 = 12,6 . 10-8 (A/V)             ó        (1/hob ) = 111 . 71 . 103 = 7,9 MOhm


                                                                                                                                       77
                                                                               II - Amplificadores Monoetapa de Bajo Nivel

          En consecuencia, mediante las expresiones (II.45.), (II.46.) y (II.54.) se puede transformar el circuito equivalente
de la figura II.20. en otro en donde se represente al transistor mediante un modelo híbrido aproximado con los parámetros
de base común, tal como se indica en la figura II.22. Así, las resistencias de salida de esta configuración resultan:

         Ro = (1/hob) = 7,9 MOhm        -    RoA = Ro//RC = RC = 4,7 KOhm            -    Ros = RoA//RL = Rd = 2,42 KOhm

II.5. - COMPARACIÓN CARACTERÍSTICAS DE LAS CONFIGURACIONES BIPOLARES:

         En los apartados II.2., II.3. y II.4. se han estudiado las tres configuraciones básicas del transistor bipolar como
amplificador de pequeña señal. En lo que respecta al comportamiento dinámico en baja frecuencias se analizaron las
dependencias de la ganancia de tensión, ganancia de corriente, resistencia de entrada y resistencia de salida con respecto a
los parámetros dinámicos del transistor y a las resistencias de carga dinámica y del excitador, llevándose a cabo los cálculos
correspondientes al ejemplo numérico que se eligió para cada configuración.

         Como resumen de todo ello puede indicarse que:

a) la configuración Emisor Común es la única que presenta a la vez ganancias de tensión y de corrientes mayores que la
   unidad. Es la más versátil y útil de los tres tipos de etapas. Tanto Ri como Ro varían poco con los cambios en RL y Rs y
   sus valores característicos se ubican entre los valores que corresponden a las otras dos configuraciones.
  Para obtener la máxima ganancia de tensión no sólo Rs debe ser nula, sino que Rd debe ser mucho mayor que hoe-1 . Tales
   valores de Rd superiores a 10 KOhm no son muy frecuentes en los casos prácticos.
   Dicha ganancia de tensión posee una componente de 180º de fase por lo que se dice que es una ganancia inversora.

b) La etapa de Base Común no puede proporcionar ganancia de corriente. La ganancia de tensión es alta (aproximadamente
   igual a la del emisor común con igual carga). La resistencia de entrada es la mas pequeña mientras que la resistencia de
   salida es la mayor de las tres configuraciones.
   Esta configuración tiene sólo algunas aplicaciones: para adaptar una alta resistencia de carga y ser excitada con un
   generador de tensión de muy baja resistencia interna, como etapa con ganancia no inversora, como generador de
corriente
   constante en circuitos de barrido y en etapas amplificadoras de muy altas frecuencias.

c) Esta configuración permite conseguir que la etapa se comporte como Seguidor de Emisor. En él la ganancia de corriente
   es alta (aproximadamente igual que para la etapa Emisor Común), si bien no puede proveer ganancia de tensión, en el
   seguidor se busca una transferencia unitaria, la resistencia de entrada es la más alta y la resistencia de salida es la mas
   baja de las tres configuraciones.
   Se emplea frecuentemente como etapa separadora entre una alta resistencia de excitación y una resistencia de carga
   pequeña.

                            Parámetro           Emisor Común            Colector Común           Base Común
                                AI                 AI = hfe               AI = -(1 + hfe)    AI = hfb = hfe/(1+hfe)
                                                     100                        -91                  0,901
                                AV              AV = -gm . Rd                  A=1              AV = gm . RL
                                                    -61,9                       0,94                 69,14
                                Ri                 Ri = hie            Ri = hie + (hfe +1)Rd        Ri = hib
                                                 2,1 KOhm                  24,8 KOhm              34,7 Ohm
                                Ro              Ro = ro = hoe-1         Ro = hib +(Rs/hfe)        Ro = hob-1
                                                  32 KOhm                  104,3 Ohm              7,9 MOhm

                                                         Tabla II.1.

          Asimismo, como metodología a emplear para el estudio de este tipo de amplificadores, sobre todo en etapas con
circuitos más complejos conviene señalar unas reglas simples que facilitarán dicha labor:

         1.- El diagrama del circuito a analizar debe dibujarse con cuidado y limpieza;

         2.- Para cada transistor del circuito marcar sus puntos B (Base), C (Colector) y E (Emisor) y tomarlos como
puntos de referencia a la hora de dibujar sus circuitos equivalentes;

         3.- Reemplazar cada transistor por su modelo con parámetros h;


                                                                                                                            78
                                                                            II - Amplificadores Monoetapa de Bajo Nivel

         4.- Transferir los elementos pasivos del circuito desde el circuito original a este circuito equivalente del
amplificador. Mantener las posiciones relativas de estos elementos;

         5.- Sustituir cada generador de continua por su resistencia interna: Normalmente sólo tendremos baterías o
fuentes de tensión constante que serán un cortocircuito para la señal;

         6.- Resolver el circuito activo lineal resultante mediante el empleo de las Leyes y Teoremas de circuitos lineales

         El planteamiento de estas reglas es un método general. Es conveniente, sin embargo, el desarrollar otros métodos
rápidos, que permitan el análisis casi por simple inspección, que puedan ser utilizados ante ciertas situaciones, como por
ejemplo las configuraciones en B.C., C.C. o sus derivadas.

II.6. - REFLEXIÓN DE IMPEDANCIAS EN LA UNIÓN BASE-EMISOR:

        Los resultados obtenidos en el seguidor de emisor sugieren una regla o propiedad que facilita los cálculos
notablemente. Recordemos que en el seguidor de emisor, la resistencia de entrada, tal como se definía en la figura II.4. era:

                                                        Ri = hie + (hfe +1)Rd

          Tal resultado muestra mirando desde la base, tal como se representa en la figura II.8. a la entrada del amplificador
C.C. se ve hie en serie con la impedancia original entre emisor y tierra multiplicada por (hfe + 1). Por supuesto la corriente
por esta resistencia (1 + hfe) Re es Ib = Ie / (1 + hfe).

        En resumen, cuando estemos dibujando un circuito equivalente, podemos reflejar el circuito del emisor al terminal
B simplemente multiplicando la impedancia de este circuito de emisor por (hfe +1).

         Si ahora consideramos la Resistencia de salida del mismo circuito en C.C., también de la figura II.4. y de acuerdo
con la expresión II.28. tenemos:
                                                   (Rs //RBT)          hie
                                            Ro = --------------- + -------------
                                                    (1 + hfe )     (1 + hfe )

         Podemos ahora considerar que cuando reflejamos el circuito de base hacia el emisor, la impedancia del circuito de
base aparece dividida por (hfe +1). Tal situación viene reflejada en el circuito equivalente de la figura II.11.

         Recordemos que estos resultados son aproximados por haberse despreciado el parámetro hre , hecho que no
introduce error práctico en la gran mayoría de los casos. La técnica de la reflexión de impedancias a través de la unión
base-emisor sirve como regla nemotécnica a la hora de efectuar análisis rápidos de estructuras algo mas complejas como las
que veremos en el futuro.

II.7. - CIRCUITO AMPLIFICADOR CON RESISTENCIA EN EMISOR (Emisor Común con Re sin Puentear):

         El esquema circuital correspondiente a este amplificador se representa en la figura II.23. en donde puede
constatarse que los circuitos de excitación y carga se encuentran conectados como en el amplificador emisor común, es
decir excitador entre el terminal de base y tierra y carga entre el terminal de colector y masa. La diferencia ahora es que en
el terminal de emisor la resistencia total se halla constituida por dos resistores, uno que simultáneamente dispone de “by-
pass” para las componentes dinámicas (capacitor en paralelo) tal como ocurría en el emisor común, y otro generalmente de
mucho menor valor que forma parte tanto del circuito equivalente estático como del circuito equivalente dinámico (sin “by-
pass”).

         Efectivamente, el circuito equivalente para las componentes de C.C. y su posterior análisis en nada se diferencian
a lo ya estudiado, con la única aclaración de que para dichas componentes, la resistencia total del circuito de emisor será
RE + Re . En cambio el circuito equivalente dinámico se diferencia de todos los ya estudiados atento a que para dichas




                                                                                                                           79
                                                                                II - Amplificadores Monoetapa de Bajo Nivel




señales el transistor deja de tener su emisor a masa y para su análisis llevamos a cabo dicho circuito equivalente en la
figura II.24.

         De acuerdo con los conceptos relativos a la función de RE para las componentes de C.C., se podría adelantar ya,
que en este circuito equivalente dinámico habrá una realimentación negativa también de las componentes de señal, por lo
que como ya se analizó, entre otros efectos, ello causará una disminución de la ganancia, con respecto a lo obtenido en el
amplificador emisor común de igual transistor y carga.

         Partiendo del circuito de la figura II.24. y reemplazando al transistor por su modelo híbrido simplificado se
obtiene el circuito que se representa en la figura II.25.

          En dicho circuito, desdoblando el generador controlado del circuito de salida conectado entre los nodos de
colector y emisor sin que se modifiquen las ecuaciones de la primera ley de Kirchoff de ambos nodos, se podrá pasar a
estudiar otro circuito equivalente, tal como el indicado en la figura II.26.

          En este último circuito, la corriente por Re resulta ser la suma de la de base Ib más la de colector (hfe . Ib), por lo
que la diferencia de potencial en Re resulta ser:

                                                Re . Ib + Re . hfe . Ib = Ib . (1 + hfe) . Re = VRe




          Aquí puede obviarse la inclusión del generador controlado hfe . Ib de la parte de entrada del circuito, modificando
la resistencia desde el valor Re a un nuevo valor (1 + hfe) . Re , así al circular por ella solo la corriente de entrada Ib , en
dicho nuevo valor de resistencia se desarrollará la misma diferencia de potencial VRe y se habrá logrado un circuito
totalmente equivalente al de la figura II.26. pero mucho más simple, tal como se representa en la figura II.27.
                                                                                                                              80
                                                                                    II - Amplificadores Monoetapa de Bajo Nivel


          Notar que una vez más el análisis precedente nos llevó a reconocer la propiedad de reflexión de impedencias de la
unión base-emisor ya que Re físicamente conectada en el circuito de emisor aparece en el circuito de la figura II.27,
reflejada sobre el circuito de base (ya que es circulada por la corriente Ib) y por ello su valor es amplificado por (1 + hfe). La
simplicidad a que alude el párrafo precedente puede apreciarse si se intenta determinar, por ejemplo la resistencia de
entrada Ri en circuitos.

          Desactivando la fuente de excitación, en el circuito de la figura II.26 Ri no es posible determinarla por simple
asociación serie o paralelo (en este caso serie) de resistencias ya que las corrientes en ambas ramas no son homogéneas. En
cambio en el circuito de la figura II.27. tanto en hie como en la rama Re . (1 + hfe) circula la misma corriente Ib , motivo por
el cual, aquí si se puede establecer que:
                                                           Ri = hie + (1 + hfe) . Re    (II.55.)

también:            RiA = RBT // Ri       o sea:        RiA = RBT //[hie + (hfe + 1) Re]         (II.56.)       y       Ris = Rs + RiA

         La ecuación (II.55.) y por comparación con el amplificador emisor común, muestra otra propiedad de la
realimentación negativa de señal que incorpora la presencia del Re sin puentear: INCREMENTA LA RESISTENCIA DE
ENTRADA DEL AMPLIFICADOR.

           En cuanto a la ganancia de tensión, en este amplificador, en la misma figura II.27. y con Rd = RC// RL se tiene:

                                       Vo = -hfe . Ib . Rd        y        Vi = Ib . [hie + (hfe + 1) Re]
en consecuencia:
                                     Vo                                                       - hfe . Rd
                             AVA = -------          y reemplazando:                  AVA = -----------------------       (II.57.)
                                     Vi                                                     hie + (hfe + 1) Re

           Nuevamente comparando este resultado con lo obtenido para la configuración emisor común en la ecuación
(II.41.) se comprueba lo ya anticipado en cuanto a que la presencia del Re sin puentear, es decir la realimentación negativa
de la señal hace disminuir la ganancia de tensión. Sin embargo y especialmente para aquellos excitadores de alta resistencia
interna (valor de Rs grande) dicha disminución de la ganancia de tensión puede ser recuperada debido a que el aumento de
la resistencia de entrada permitirá un mejor aprovechamiento de la tensión de excitación, lo cual puede comprobarse en
términos de:
                                                                  RiA
                                                     AVs = AVA . -------
                                                                   Ris

         Finalmente y a los fines de evaluar la resistencia de salida de este circuito, pasaremos a estudiar el circuito
equivalente para la medición , según el procedimiento ya descripto, tal como se indica en la figura II.28. En él, planteando
la segunda Ley de Kirchoff en la malla que incluye al generador V. se tiene:




                                       V - (I - hfe . Ib ) . hoe-1 + Ib . (Rs‘ + hie ) = 0

                                                                   Re . (Rs‘ + hie )                                         Re
pero en el circuito base-emisor:       Ib . (Rs‘ + hie ) = -I . -------------------------    por lo que     Ib = -I . -----------------------

                                                                                                                                         81
                                                                                      II - Amplificadores Monoetapa de Bajo Nivel

                                                                   Re + (Rs‘ + hie )                                    Re + (Rs‘ + hie )

reemplazando en la ecuación de malla:
                                                                     Re                            Re . (Rs‘ + hie)
                                          V - (I + hfe . I . --------------------- ) . hoe-1 - I . ---------------------- = 0
                                                             Re + Rs‘ + hie                       Re + (Rs‘ + hie )

luego despreciando el último término frente al anterior:
                                                                              Re
                                                     V = I (1 + hfe . --------------------- ) . hoe-1
                                                                       Re + Rs‘ + hie
              V
y como Ro = ------       resulta:                                                   Re
              I                                    Ro = hoe-1 . (1 + hfe . --------------------- )         (II.58.)
                                                                            Re + Rs‘ + hie

pudiéndose observar que la presencia del resistor Re sin puentear produce también un aumento en la resistencia de salida
respecto a la configuración emisor común.

II.7.1. - Circuito Amplificador Divisor de Fase - Ejemplo:

          En el circuito indicado en la figura II.29. se presenta otra aplicación práctica en donde a partir de la configuración
amplificadora recién estudiada y con el agregado de un segundo terminal de salida en el emisor se dispone de un
dispositivo tal que a partir de una única fuente de excitación, es capaz de entregar dos señales de salida con fase opuesta
entre sí y con la posibilidad de ser iguales en magnitud, circuito este último que recibe la denominación de Inversor de
habla o de fase.

         Es de destacar que como veremos en el futuro puede surgir la necesidad de contar con dos señales iguales en
magnitud y opuestas en fase para excitar a algún dispositivo electrónico como por ejemplo a aquellos denominados
amplificadores simétricos.

a) Estudio del comportamiento estático:

         Observemos que al abrir todos los condensadores del circuito amplificador de la figura II.29 se tiene el circuito
equivalente estático ya estudiado de la figura I.25, en donde:

                       R2                 47                                           R1 . R2         82 . 47 . 103
       VBT = Vcc . ------------- = 10 ------------- = 3,64 V;          y        RBT = -------------- = ------------------ = 29,88 KOhm
                    R1 + R2            82 + 47                                         R1 + R2            82 + 47

                                VBT - VBEu              3,64 - 0,7
Entonces:             ICQ = ----------------------- = ------------------- = 0,89 mA
                              RE + (RBT /hFE )          (3,3 + 0) . 103

Para esta corriente, del Manual se obtiene un hFE = 100 por lo que                  (RBT / hFE) = 29880/100 = 299 Ohm que solo es
despreciable frente a RE = 3,3 KOhm.

Entonces:                                  VCEQ = VCC - ICQ . (RC + RE )= 10 - 0,89 . (3,3 + 3,3) = 4,13 V

Ahora recurrimos nuevamente al Manual para la obtención de los parámetros híbridos. El fabricante proporciona sus
valores típicos absolutos para IC = 1 mA - VCE = 3 V - f = 1 Khz. - TA = 25 ºC y también suministra las leyes de
variación de dichos parámetros con respecto a la corriente IC. Operando con ellos para nuestra ICQ = 0,89 mA se obtiene:

hfe = 1 . 100 = 100      - hie = 1,1 . 3,5 . 103 = 3,85 KOhm -         hoe = 0,9 . 15,6 . 10-6 = 14 . 10-6      y     ro = 71 KOhm.




                                                                                                                                            82
                                                                                   II - Amplificadores Monoetapa de Bajo Nivel




y procedemos a llevar a cabo el circuito equivalente dinámico tal como se indica en la figura II.30. En ella, la salida por
emisor se encuentra cargada por el resistor RE = 3,3 KOhm y dado el valor de ro , se verifica que Rd’ = RE. y en
consecuencia

           Ri = hie + (1 + h fe) RE = 3,85 . 103 + (1 + 100) 3,3 . 103 = (3,85 + 333,3) .103 = 337,15 KOhm

                                                                            29,88 . 337,15 . 103
Así, la resistencia de entrada al amplificador es:       RiA = Ri // RBT = ---------------------------- = 27,45 KOhm
                                                                               29,88 + 337,15

con lo que Ris = RiA + Rs = 27,45 . 103 + 2,7 . 103 = 30,15 KOhm

                                                           Voe          (1 + hfe) . RE             333,3
Para dicha salida por emisor definimos una ganancia AVe = ------ = --------------------------- = ------------ = 0,99             (II.59.)
                                                            Vi      [hie + (1 + hfe) . RE]         337,15

                                                                  Voc           - hfe . RC                 - 330
mientras que para la salida por colector se tiene otra     AVc = ------ = ---------------------------- = ------------ = - 0,98     (II.60.)
                                                                   Vi       [hie + (1 + hfe) . RE]        337,15


                                                            RiA                                27,47
y refiriéndolas a la fuente ideal de excitación:: AVs = AV . -------                AVes = 0,99 . --------- = 0,9        y        AVcs = -
0,9
                                                             Ris                                 30,15

Uno de los inconvenientes que presenta este circuito es que la resistencia de salida por colector resulta notoriamente
distinta a la resistencia de salida por emisor, así mientras la primera se ajusta a la ecuación (II.58) y por lo tanto resulta:

                                            RE                                           3,3
           Ro = hoe-1 . (1 + hfe . --------------------- ) = 71 . 103 (1 + 100 ----------------------- ) = 2,44 MOhm
                                    RE + Rs‘ + hie                             3,3 + 2,48 + 3,85

la resistencia de salida por emisor es mucho menor y responde a la ecuación (II.28) arrojando como resultado un valor igual
a:



                                                                                                                                            83
                                                                                 II - Amplificadores Monoetapa de Bajo Nivel

                         (Rs//RBT)           hie         2,47 . 103        3,85 . 103
                  Ro = --------------- + ------------- = ---------------- + --------------- = 62,6 Ohm
                         (1 + hfe )      (1 + hfe )       (1 + 100)        (1 + 100)

II.8.- AMPLIFICADOR SEGUIDOR BOOT STRAP - Ejemplo:

         Según hemos visto las particulares características de cada una de las configuraciones amplificadoras de bajo nivel
estudiadas hasta aquí, particularmente a través de los ejemplos numéricos y los problemas de aplicación resueltos, pueden
verse enmascaradas o modificadas por la presencia de las redes auxiliares de polarización del transistor. Las expresiones de
las ecuaciones transferencia, resistencias de entrada y de salida tienen en cuenta dichas influencias. En los problemas de
proyecto de etapas amplificadoras simples puede observarse como estos circuitos de polarización condicionan el desarrollo
o solución de los mismos.

          En el caso concreto de la configuración colector común, tal como la que se analizó en la figura II.12, por un lado
en la salida del amplificador el componente de polarización y estabilización RE produce influencia sobre el valor de la
resistencia de carga dinámica Rd y a través de ésta influye tanto sobre la ganancia AVA como en la resistencia de entrada Ri
ya que:
                                                                                                 (1 + hfe) . Rd‘
          Rd = RE // RL                      Ri = hie + (1 + h fe) Rd‘               AV = ------------------------------
                                                                                            [hie + (1 + hfe) . Rd‘]

         Además la condición de seguidor imponía que la etapa cumpliera con la relación:

                                                           (1 + hfe ) Rd   >>    hie

lo cual puede verse dificultado ya que al intervenir en el equivalente paralelo Rd , la resistencia RE puede llegar a
entorpecer el cumplimiento de dicha condición.

          Por otro lado, el circuito de polarización de la base del transistor a través de su equivalente RBT pone en evidencia
su influencia cuando se evalúa la resistencia de entrada del amplificador:

                                                 RiA = RBT // [hie + (1 + hfe ) Rd ]

y los requisitos de estabilización (que pueden llegar a requerir un cierto valor máximo de RBT ) pueden apantallar la
característica de etapa separadora inherente a su alto valor de resistencia de entrada. Pero no solo eso, esta influencia a su
vez puede llegar a anular la característica seguidora, ya que si bien AV puede llegar a hacerse próxima a la unidad, al
evaluarse la ganancia de tensión del sistema, la misma puede caer notoriamente, debido al divisor:

                                                                   RiA
                                                       AVs = AV . -------
                                                                   Ris

        Se comprende entonces que al considerarse las redes de polarización las mismas no solo pueden llegar a
comprometer un alto valor de Resistencia de Entrada sino que tampoco es posible conseguir una Transferencia de
Tensiones del tipo Seguidora.

          En algunas aplicaciones de muy bajo nivel, en donde es posible sacrificar requerimientos de estabilización y con
la finalidad de hacer prevalecer un comportamiento dinámico tan cercano como sea posible al de una etapa seguidora
pueden emplearse componentes y hasta configuraciones que no respeten las recomendaciones emanadas para un adecuado
comportamiento estático. Otras veces en donde a la par de la característica de alta resistencia de entrada se necesita buena
estabilización, es frecuente la utilización de otra configuración, también seguidora pero en donde se mejora la calidad
estabilizadora del circuito de polarización. Dicho circuito, denominado BOOT STRAP se representa en la figura II.31.

         De dicho circuito analizaremos en primer término las condiciones de polarización y estabilización. Para tal fin
llevamos a cabo un circuito equivalente estático resultado de abrir todos los capacitores físicos del circuito y
posteriormente aplicar el Teorema de Thevenin entre el Nodo (3) y (T) a lo largo de la malla constituida por Vcc, R1 y R2 .
El circuito resultante se ha representado en la figura II.32 y el generador y resistencia de Thevenin se calculan
seguidamente:

                            R2               120                                      R1 . R2         120 . 47 . 103
           V3T = Vcc . ------------- = 15 ------------- = 10,8 V;      y        R3T = -------------- = ------------------ =33,8 KOhm

                                                                                                                                 84
                                                                                    II - Amplificadores Monoetapa de Bajo Nivel

                         R1 + R2           120 + 47                                     R1 + R2        120 + 47

.        A partir del nuevo circuito equivalente, por similitud de la malla de entrada o (II) con los circuitos ya estudiados
se puede establecer que la corriente de reposo resultará:

                    VBT - VBEu                     10,8 - 0,7
      ICQ = ------------------------------- = ------------------------- = 2,05 mA       con hFE del Manual: 200 para IC = 2 mA
             RE + [(R3T +R3 )/hFE ]           (4,7 + 0,22) . 103




         La tensión de reposo se obtiene analizando la malla de salida o (I):

                                       VCEQ = Vcc - ICQ . RE = 15 - 2 . 4,7 = 5,6 V

         Con la corriente de reposo verificada y con idea de realizar seguidamente el estudio dinámico del circuito,
recurrimos al Manual para obtener los parámetros híbridos:

                                                                                                         1
                   hfe = 200 ;      hie = 3,7 Kohm ;        hoe = 17 . 10-6 (A/V)          así   ro = -------- = 58,8 KOhm
                                                                                                        hoe
con lo que el modelo dinámico para bajo nivel se indica en la figura II.33.

         En esta configuración, como en todo circuito seguidor de emisor, los bornes de entrada o de excitación en donde
se conecta la fuente de señal con su respectiva resistencia interna (Vs , Rs ) es el de la base (b) y tierra (t) pudiéndose
observar que para las señales, el colector (c) se halla vinculado con tierra (t), mientras que la carga RL se encuentra
conectada entre los terminales de emisor (e) y tierra (t); es decir que los terminales superiores de base (b) y emisor (e)
conforman respectivamente, los terminales de entrada y de salida del amplificador.

         Entre dichos terminales de entrada y salida se encuentra conectado el resistor R3 tal como se ilustra en la figura
II.34. en la que el cuadripolo representa al resto del circuito amplificador colector común con sus correspondientes
corrientes y tensiones de entrada y salida. En este esquema equivalente puede desarrollarse el Teorema de Miller que en
términos generales expresa la manera en que se refleja sobre la entrada y la salida del amplificador una impedancia
cualquiera conectada entre la entrada y la salida del mismo, tal como la R3 .

         Si aquí Ii circulara enteramente a través de R3 la misma puede determinarse haciendo:

                                                              Vi - Vo
                                                                                                                             85
                                                                                          II - Amplificadores Monoetapa de Bajo Nivel

                                                          R3 = --------------
                                                                    Ii

         En nuestro caso al tratarse de un amplificador colector común su resistencia de entrada es normalmente mucho
mayor a R3 por lo que con cierto error puede suponerse que toda la Ii circula por R3 . Además en dicha configuración
Vo = AV . Vi con AV aproximadamente igual a la unidad, con lo que:

                                                                 Vi ( 1 - AV )
                                                          R3 = -------------------
                                                                       Ii




          En el esquema estudiado, tal como se han planteado las cosas, el cociente (Vi / Ii ) representa la forma en que la
resistencia R3 se refleja sobre los terminales de entrada del amplificador y que llamaremos R3i . En nuestro caso:

            R3                                                                                                      R3
R3i = ----------------   (II.61.)     y analogamente, R3 reflejada sobre la salida resulta:             R3o = -----------------   (II.62.)
        ( 1 - AV )                                                                                            [ 1 - (1/AV )]

y si como se ha dicho AV posee un valor próximo a la unidad, ambas resistencias reflejadas resultan de valor tendiente a
infinito con lo que ya las características intrínsecas del colector común dejan de ser apantalladas por la presencia de la red
de polarización de base del transistor.

            Hagamos el análisis del circuito de la figura II.33.. En él definimos como resistencia dinámica de carga al
paralelo:
                               Rd = R3T // RE // RL = 33,8 K // 4,7 K // 1 K = 0,8 KOhm

Entonces en la entrada:

             R3
Ib = I . ------------     mientras que, en la salida:      Vo = (I + hfe . Ib ) . Rd       y la tensión de entrada Vi = Vo + I (R3 // hie )
          R3 + hie

luego reemplazando Ib y determinando los pertinentes cocientes se obtiene:


                                  R3
              Rd [1 + hfe . ------------]
                               hie + R3                                                    hie . R3                             R3
  AV = ------------------------------------------------     (II.63.)     y           Ri     = ------------ + Rd       [1 + hfe ------------]
(II.64.)
          hie . R3                         R3                                             hie + R3                   hie + R3
                                                                                                                                         86
                                                                                 II - Amplificadores Monoetapa de Bajo Nivel

          ------------ + Rd [1 + hfe ------------]
            hie + R3                  hie + R3

reemplazando los valores numéricos se obtiene:

                                     10
             800 [1 + 200 . ------------]
                                 3,7 + 10                                  3,7 . 104                  10
AV = ------------------------------------------------- = 0,98       y   Ri = ------------ + 800 [1 + 200 -----------] = 120,3
KOhm
      3,7 . 104                            10                             3,7 + 10                  3,7 + 10
    ------------ + 800 [1 + 200 ------------]
     3,7 + 10                           3,7 + 10

mientras que por Miller, la carga de R3 a la entrada y a la salida sería:

                        104                                                                104
          R3i = ----------------- = 500 KOhm                    y            R3o = ------------------- = 490 KOhm
                  ( 1 - 0,98 )                                                      [ 1 - (1/0,98 )]

que como puede comprobarse, casi no cargan sobre dichos circuitos.




                                                                                                                          87
