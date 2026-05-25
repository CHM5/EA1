                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




          Consideraremos seguidamente el error que se comete al tomar a esta corriente IR como la corriente de utilización
IC2 que proporciona la fuente de corriente Wilson:

-por una parte, la ecuación del nodo en que se hallan conectados base de T2 con colector de T3 expresa:             IR = IC3 + IB2

-asimismo debido a la configuración espejo integrada por T1 y T3 :            IC3 = IC1

-y también de acuerdo a la ecuación del nodo en que se hallan conectados emisor de T2 , base de T3 y colector y base de T1
:

                                                               2 . IC3                              2 . ( IR - IB2 )
                       IC1 = IE2 - 2 . IB1-3 = IE2         - ------------ =   IB2 . ( 1 + hFE2 ) - -----------------------
                                                                hFE3                                      hFE3

por lo tanto reemplazando en la primera y operando matemáticamente:

                                  2                             2 . IB2               IC2                   2
                   IR . ( 1 + -------- ) = IB2 . ( 1 + hFE2 ) + ------------ + IB2 = -------- ( 2 + hFE2 + ------- )
                                hFE3                               hFE3              hFE2                  hFE3

así despejando IC2 :
                               hFE2 . hFE3 + 2 . hFE2 + 2 - 2                                                 2
                  IC2 = IR . --------------------------------------------- = IR. ( 1 - -------------------------------------- )
                                hFE2 . hFE3 + 2 . hFE2 + 2                            hFE2 . hFE3 + 2 . hFE2 + 2
finalmente considerando hFE2 = hFE3 = hFE por simetría e identidad de componentes:

                                                                       2
                                        IC2 = IR . ( 1 - ------------------------------ )        (IV.43.)
                                                            hFE2 + 2 . hFE + 2

        En esta última expresión puede apreciarse que el error en considerar a la corriente de utilización de la fuente
como IC2 = IR dada por la ecuación (IV.42.) se encuentra ahora expresado en función de la inversa de la ganancia estática

                                                                 131
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

de corriente al cuadrado de modo tal que el mismo resulta despreciable sobre todo comparando con los que se obtuvieron
en los circuitos que precedieron.

          Esta apreciable ventaja se consigue, en términos de comportamiento dinámico con una pequeña disminución de la
resistencia de salida toda vez que ahora el transistor T1 conectado sobre el emisor de T2 se comporta como diodo y no
como ocurría en la fuente Cascode por lo que puede demostrarse que con buena aproximación:

                                                       hfe2 . ro2
                                                Ro2 = -------------      (IV.44.)
                                                           2

IV.5.- CONCEPTOS DE PROYECTO DE AMPLIFICADORES DIFERENCIALES:

IV.5.1.- Desarrollamos el tema bajo la suposición del requerimiento de proyecto de una etapa diferencial tal que realizada
con el conjunto de transistores integrados tipo CA3086 sea capaz de proporcionar una ganancia Avd superior a 50 con una
relación de rechazo de modo común ρ no inferior a 60 dB cuando se encuentra cargado con aislación de componente de
continua y con referencia de masa con una resistencia RL de 10 KOhm y sea excitado en ambas bases con generadores de
100 Ohm de resistencia interna (RB ).

         De acuerdo con los datos aportados queda totalmente definida la disposición de componentes del amplificador
diferencial en tanto que al disponerse en el integrado de otros tres transistores y en consideración a que el valor de ρ
requerido descarta la posibilidad de una polarización pasiva, en principio recurrimos a una fuente de corriente tipo espejo
condicionada a que mediante la misma se pueda conseguir los 60 dB solicitados. En conclusión el circuito que se propone
proyectar se ajusta al esquema indicado en la figura IV.26. precedente.

        Según lo estudiado en la fuente espejo, y en este caso en particular en la malla que contiene al transistor T4 que
opera como diodo, se tiene:
                                                                             VEE - VBEu4
                 VEE - IR . R - VBE4 = 0           por lo que:      IR = --------------------   (IV.30'.)
                                                                                   R

como el proyecto se encara haciendo IR >> ( 2 . IB3-4 ) y al tratarse de una configuración espejo:       IR = ICQ4 = ICQ3 .

          Luego por conexión directa de colector de T3 con la unión de los emisores de T1 y T2 y además por la simetría
de los circuitos de estos dos transistores, especialmente de sus mallas de entrada o base-emisor:

                                                                ICQ3
                                                ICQ1 = ICQ2 = --------     (IV.45.)
                                                                  2

         Desde el punto de vista dinámico, dado que T3 tiene su emisor a masa y atento a los valores típicos de tensión de
Early de estos transistores NPN integrados (100 á 120 V), la resistencia de salida de este fuente de corriente resulta ser:

                                     1                     1               4 . 103           102
                  Ro3 = ro3 = ----------------- = --------------------- = ------------- = ----------   (IV.46.)
                               ηNPN . gm3           2,5 . 10-4 . gm3         gm3            ICQ3

         Considerando la expresión (IV.16.) y dado los valores de RB1-2 en todo proyecto en principio puede estimarse
que la C.M.R.R. se aproxime a:

                                                 Ro3
                                          ρ = --------- = gm1-2 . Ro3 = 40 . ICQ1-2 . Ro3
                                                hib1-2

reemplazando Ro3 por (IV.46.) y teniendo en cuenta (IV.45.):

                                                                    102
                                           ρ = 40 . ICQ1-2     . ---------- = 2 . 103 = 66 dB
                                                                   ICQ3



                                                              132
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

resultado este último muy importante, ya que nos expresa que seleccionada la fuente de corriente espejo como fuente de
polarización de un amplificador diferencial, independientemente de la corriente de polarización, la Relación de Rechazo de
Modo Común queda fijada como una constante dependiente únicamente de la tensión de Early del transistor T3 que
conforma a dicha fuente espejo. Así con transistores NPN como en nuestro caso el mejor valor esperable oscila en los 66
dB aclarándose que si se tratara de transistores PNP, que en el mismo tipo de circuito integrado presentan tensiones de
Early inferiores (50 a 60 V) típicamente, se obtendrían C.M.R.R. del orden de los 60 dB (103 ) que aún así cumpliría con el
requerimiento del proyecto.

          Concluimos entonces que una etapa diferencial polarizada con fuente de corriente tipo espejo opera con valores
típicos de C.M.R.R. del orden de 60 dB (1000 veces) independientemente de la corriente de polarización.

         Para continuar con la valorización de los componentes del circuito procedemos a considerar el otro dato
suministrado, es decir la ganancia Avd , la que de acuerdo con la ecuación (IV.14.) y despreciando nuevamente el término
dependiente de RB1-2 resulta:
                                   - Rd                      gm1-2
              Avd = ----------------------------------- = - ---------- . Rd = -20 . ICQ1-2 . Rd  (IV.47)
                       2 . [ hib1-2 +(RB1-2 / hfe1-2)]         2

expresión esta última que por su simplicidad resulta muy útil para la resolución de los problemas de proyecto. En nuestro
caso y sin considerar la fase, introduciendo el valor de la ganancia pedida se obtiene:

                                                   ICQ1-2 . Rd > 2,5   (A)

         Hasta aquí se han considerado la totalidad de datos del proyecto y a partir de (A) es posible plantear una ecuación
pero la misma posee dos incógnitas: ICQ1-2 y RC1-2 (ya que Rd = RC1-2 // RL ). Esta situación que como sabemos es muy
común en todo problema de proyecto nos obliga a plantear otras relaciones ( condiciones estáticas de trabajo por ejemplo) y
adoptar con criterio algún otro componente de modo tal de poder llegar a plantear otra ecuación más con las mismas dos
incógnitas y conseguir la resolución del sistema.

          En tal sentido del estudio del comportamiento estático de las mallas de salida de T1 y T2 y teniendo en cuenta la
ecuación (IV.3.):
                                       ICQ1-2 . RC1-2 = VCC + 0,6 (V) - VCEQ1-2
que, como se observa, nos permitiría plantear la otra ecuación buscada si se valoriza numéricamente su segundo miembro.
Por ello a partir de la información del Manual consideramos que al ser BVCEomin = 15 V y al tener en cuenta que si T1 o
T2 quedaran cortados la máxima tensión a la que estarían sometidos sería (VCC + 0,6 (V)), con el acostumbrado factor de
seguridad adoptamos:
                              VCC + 0,6 (V) < 0,7 . BVCEomin = 0,7 . 15 = 10,5 V , es decir         VCC < 10 V

         Asimismo y dado que para la condición de corte de T3 su máxima tensión colector-emisor sería ( VEE - 0,6 (V))
para una alimentación simétrica, la misma limitación es válida para VEE . Con dicho criterio y con la condición de verificar
luego su consistencia, tal como ocurre en todo proceso de aproximaciones sucesivas, es posible adoptar:

                                                   VCC = VEE = 9 V

          Como veremos más adelante, a los fines de conservar un funcionamiento lineal el par de transistores diferenciales
deben observar una excursión muy limitada alrededor de su punto de reposo. Asimismo debe considerarse el bajo valor de
tensión colector-emisor de saturación que los fabricantes aseguran para estos transistores (del Manual VCEsat < 0,23 V) .
Esto motiva la inquietud de asegurar que con solo 2 ó 3 V de tensión VCEQ1-2 se haría operar a los mismos lo
suficientemente alejados de la zona de saturación permitiendo simultáneamente un aceptable modo común de pico positivo
(VM+ ).

         En consecuencia, a partir de la ecuación (IV.3.) en nuestro caso se puede considerar:

VCC + 0,6 (V) - VCEQ1-2 = (9 + 0,6 - 3 ) = 6,6 V por lo tanto                         ICQ1-2 . RC1-2 < 6,6     (B)

         Se logra así plantear un sistema de dos ecuaciones (A) y (B) con dos incógnitas ( ICQ1-2 y RC1-2 ) que debe ser
resuelto mediante algún método eficaz. En nuestro caso elegimos el camino de dividir (B) por (A):

                  ICQ1-2 . RC1-2         6,6                                                    RC1-2 . RL
                 ------------------- = ---------          o sea :      RC1-2 = 2,64 Rd = 2,64 . ----------------
                    ICQ1-2 . Rd          2,5                                                    RC1-2 + RL

                                                               133
                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


con lo que en definitiva:
                                RC1-2 = 1,64 RL        y como RL = 10 KOhm                     RC1-2 = 16,4 KOhm

         Para adoptar el valor comercial debemos tener presente que si adoptamos por exceso privilegiamos el
cumplimiento de la condición (A) vale decir mayor facilidad para cumplir con la ganancia, mientras que se adoptamos por
defecto facilitamos el hecho de que el par de transistores del diferencial operen adecuadamente separados de la zona de
saturación (condición (B)). Supongamos privilegiar esto último y adoptemos:

                                                           RC1-2 = 15 KOhm
                                                                                         10 . 15 . 103
Continuando ahora con la resolución del sistema de dos ecuaciones determinamos RL = -------------------- = 6 KOhm
                                                                                          ( 10 + 15 )
                                 2,5          2,5
y de la ecuación (A) ICQ1-2 > ---------- = ------------- = 0,42 mA por lo que adoptamos un valor superior: ICQ1-2 = 0,5 mA
                                  Rd        6 . 103

          En consecuencia la fuente de corriente espejo debe diseñarse para una corriente ICQ3 = 2 . ICQ1-2 = 1 mA por
lo que a partir de la ecuación (IV.30'.) calculamos:
                                                        VEE - VBEu4            9 - 0,6
                                                 R = -------------------- = ---------------- = 8,4 KOhm
                                                             ICQ3                10-3

entonces elegimos un valor comercial cercano, por ejemplo R = 8,2 KOhm y llevamos a cabo todo el proceso de
verificación de lo planteado hasta aquí.

                  VEE - VBEu4             9 - 0,6                                           ICQ3        1,024 mA
          ICQ3 = -------------------- = ---------------- = 1,024 mA           ;      ICQ1-2 = ---------- = ---------------- = 0,512
mA
                            R             8,2 . 103                                    2             2
                   VCEQ1-2 = VCC       + 0,6 (V) - ICQ1-2 . RC1-2    = 9 + 0,6 - 0,512 . 10-3 . 15 . 103 = 1,92 V

que si bien es inferior a lo previsto, aún así hace operar al par diferencial dentro de su zona lineal por lo que continuamos la
verificación. Para tal fin a partir del manual:

Para f = 1 KHz, VCE = 3 V e IC = 1 mA              se especifica hie = 3,5 KOhm         - hfe = 100 - hoe = 15,6 . 10-6 (A/V)

mientras que para IC == 0,5 mA y VCE = 3 V:              hie = 1,8 . 3,5 KOhm = 6,3 KOhm                y    hfe = 1 . 100 = 100
luego la ganancia de tensión diferencial resultará:

                                           - Rd                             - 6 . 103                 -60
                        Avd = ----------------------------------- = - -------------------------- = ------------- = -46,9
                               2 . [ hib1-2 +(RB1-2 / hfe1-2)]          2 [63 +(100/100)]             1,28

constatándose que también en este parámetro estamos por debajo de lo previsto. Por ello en tanto la aplicación del factor de
seguridad lo permite y continuando con el procedimiento de aproximaciones sucesivas, reajustamos los valores de las
tensiones de alimentación VCC = VEE = 10 V y recalculamos:

                   VEE - VBEu4            10 - 0,6                                           ICQ3       1,146 mA
          ICQ3 = -------------------- = ---------------- = 1,146 mA       ;       ICQ1-2 = ---------- = ---------------- = 0,57 mA
                          R               8,2 . 103                                           2               2

                   VCEQ1-2 = VCC + 0,6 (V) - ICQ1-2 . RC1-2          = 10 + 0,6 - 0,57 . 10-3 . 15 . 103 = 2 V

ahora, para IC == 1,2 mA y VCE = 3 V:             hie = 0,9 . 3,5 KOhm = 3,15 KOhm            -     hfe = 1 . 100 = 100     y

                                hoe = 15,6 . 10-6 . 1,1 = 17,16 . 10-6 (A/V)          y ro = 58 KOhm

y para IC == 0,6 mA y VCE = 3 V:            hie = 1,5 . 3,5 KOhm = 5,25 KOhm              y       hfe = 1 . 100 = 100      luego:

                                hoe = 15,6 . 10-6 . 0,65 = 10,14 . 10-6 (A/V)          y ro = 98,6 KOhm

                                                               134
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


                                           - Rd                            - 6 . 103                 -60
                        Avd = ----------------------------------- = - -------------------------- = ------------- = -55,5
                               2 . [ hib1-2 +(RB1-2 / hfe1-2)]          2 [53 +(100/100)]             1,08

que ahora si supera el valor mínimo solicitado. Por otro lado la C.M.R.R. con los conceptos de verificación resultará ser:

                                                       Ro3                     58 . 103
                                      ρ = ------------------------------ = -------------------- = 1074 = 60,6 dB
                                            hib1-2 + (RB1-2 / hfe1-2)       53 +(100/100)

           Para completar la verificación de la etapa determinaremos la resistencia de salida del amplificador diferencial RoAd
y la resistencia de entrada diferencial Rid .

                                                             98,6 . 15 . 103
                                      RoAd = ro2 // RC2 = ------------------------ = 13 KOhm
                                                               98,6 + 15

                                         Rid = 2 . hie1-2 = 2 . 5,25 . 10 = 10,5 KOhm

IV.5.2.- Como nuevo ejemplo de aplicación supondremos enfrentar la necesidad de incrementar la ganancia diferencial a
un valor de 100 como mínimo, manteniendo el valor de la resistencia de entrada diferencial verificada precedentemente y
sin utilización de otro componente activo que no sea el circuito integrado de cinco transistores CA3086 que empleamos en
el problema anterior.

        En primer término verificamos si con la estructura de circuito utilizada en el ejemplo anterior es posible lograr
dicho comportamiento:
                         - de acuerdo con la ecuación (IV.47.) la ganancia solicitada solo se podrá
                           obtener únicamente si se aumenta ICQ1-2 o bien Rd .

                            - dado que hie es inversamente proporcional a ICQ y habiéndose requerido mantener
                              Rid = 2 . hie1-2 debe descartarse la solución por el camino de aumentar ICQ1-2 .

         Así entonces en el mismo circuito proyectado en el apartado anterior, la resistencia de carga dinámica mínima Rd
que satisface el nuevo requerimiento de ganancia será:

                                                             Avd                    100
                                                 Rd > ------------------- = ------------------------- = 8,8 KOhm
                                                        20 ,. ICQ1-2         20 . 0,57 . 10-3

y considerando que RL = 10 KOhm significa el requerimiento de un RC mínimo del orden de unos 73 KOhm sobre los
cuales se desarrollaría una caída de C.C. (ICQ1-2 . RC1-2) del orden de unos 42 V imposibles de suministrar ya que como se
ha visto precedentemente por condiciones de ruptura colector-emisor las fuentes de alimentación se encuentran limitadas
por debajo de 10 V. La solución se torna impracticable con la estructura de circuito que fue calculada en el apartado
anterior.

         Por tal motivo puede pasarse a utilizar el quinto transistor que dispone el circuito integrado que se esta usando, de
modo de "separar" la carga mediante una etapa que presente elevada resistencia de entrada. El circuito que se propone
entonces, se indica en la figura IV.27.

         Para un primer cálculo manteniendo las fuentes de alimentación ya seleccionadas VCC = VEE = 10 V, las
corrientes de reposo ICQ1 = ICQ2 = 0,57 mA y con el objetivo de incrementar las tensiones de reposo VCEQ1 = VCEQ2
propiciamos una disminución de las resistencias de colector RC1 = RC2 a un valor de 12 KOhm en lugar de los 15 KOhm
que se habían seleccionado en el problema anterior. Así las nuevas tensiones de reposo se ubicarán en:

                   VCEQ1-2 = VCC + 0,6 (V) - ICQ1-2 . RC1-2          = 10 + 0,6 - 0,57 . 10-3 . 12 . 103 = 3,8 V




                                                               135
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




         Según se determinó con anterioridad, para la nueva ganancia Rd > 8,33 KOhm . Con la modificación circuital
el cambio es que ahora dicha resistencia de carga se compone por el paralelo de la RC2 recién reajustada con la resistencia
de entrada del transistor T5 en su configuración colector común (Ri5 ). Por lo tanto:

              Rd . RC2          8,3 . 12 . 103
      Ri5 > --------------- = ----------------------- = 27 KOhm     perfectamente posibles con la etapa C.C. propuesta.
             RC2 - Rd              12 - 8,3

         Desde el punto de vista de las condiciones de reposo, para T5 se puede adoptar una ICQ5 = 0,5 mA, Por otra parte
en la malla de salida de T2 se tiene:

                             VCT2 = VBT5 = VCC - ICQ2 . RC2         = 10 - 0,57 . 10-3 . 12 . 103 = 3,16 V

luego en la malla de entrada de T5 :
                                       VET5 = VBT5 - VBEu5 = VR5 = 3,16 - 0,6 = 2,56 V y

                                          VCEQ5 = VCC - VET5        = 10 - 2,56 = 7,44 V
en consecuencia:

                VR5           2,56 V
         RE5 = -------- = ------------------ = 5,12 KOhm        siendo su comercial mas cercano   RE5 = 4,7 KOhm
                ICQ5       0,5 . 10-3 A
                                                                                             4,7 . 104
         La resistencia de carga dinámica de esta etapa agregada resulta: Rd5 = RE5 // RL = -------------- = 3,2 KOhm
                                                                                              4,7 + 10
en consecuencia la resistencia de entrada de esta etapa resultará:

                             Ri5 = hie5 + hfe5 . Rd5 = 6,3 . 103 + 100 . 3,2 . 103 = 326 KOhm

y su ganancia:                                 hfe5 . Rd5           320
                                       Av5 = ------------------ = ------------- = 0,98
                                                   Ri5              326
por lo que en la etapa diferencial se tendrá:

                                           Ri5 . RC2         326 . 12 . 103
                                   Rd2 = --------------- = ----------------------- = 11,6 KOhm
                                          RC2 + Ri5             12 + 326

                                  - Rd2                         -11, 6 . 103             -116

                                                              136
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

              Avd1-2 = ----------------------------------- = - -------------------------- = ------------- = - 107,5
                        2 . [ hib1-2 +(RB1-2 / hfe1-2)]         2 [53 +(100/100)]              1,08

y la ganancia del sistema amplificador:

                            Avtot = Avd1-2 . Av5 = -107,5 . 0,98 = -105,35 = 40,4 dB con fase 180º

que satisface los requerimientos del proyecto.

          El circuito propuesto queda así totalmente definido, con el conocimiento de todos sus componentes, con la
verificación del cumplimiento de la Rid y la ganancia solicitada. Cabe agregar asimismo que, dado que no se ha modificado
la estructura de la fuente espejo, la C.M.R.R. se ha mantenido en su valor antes verificado y comprendido entre los 60 y 66
dB, cosa que igualmente hubiera ocurrido aún si se hubiera modificado la corriente de dicha fuente.

         Es frecuente que del esquema estudiado también interese conocer la magnitud de la resistencia de salida. En el
último ejemplo, dado que la etapa de salida es del tipo seguidora, se tendrá:

                                                    RC2
                            Ros5 = Rd5 // (hib5 + --------) = 3,2 . 103 // (63 + 120) = 173 Ohm
                                                    hfe5

IV.5.3.- Continuando el ejemplo de aplicación, supondremos tener la necesidad de modificar el circuito precedente de
modo de incrementar la resistencia de entrada diferencial (Rid ) por encima del valor de 60 KOhm.

         Recordemos que              Rid = 2 . hie1-2           por lo que             hie1-2 > (Rid / 2) = 30 KOhm.

         En consecuencia dado que hie1-2         = hfe1-2 / gm1-2 = hfe1-2 / (40 . ICQ1-2 )     deberá imponerse una corriente de
reposo en T1-2 que no supere el valor de:
                                                              hfe1-2             100
                                                 ICQ1-2 < --------------- = ------------------ = 0,08 mA
                                                           40 . hie1-2      40 . 30 . 103

por lo que puede adoptarse un valor cercano a ICQ1-2 = 0,05 mA          y por lo tanto al ser ICQ3 = 2 . ICQ1-2 = 0,1 mA

          Para permitir el gobierno de una coriente de tan baja magnitud es necesario modificar la estructura de la fuente de
corriente usada para la polarización de la etapa diferencial, pasando a una fuente tipo WIDLAR tal como se aprecia en la
figura IV.28. En el mismo circuito puede observarse la modificación incluida en la etapa colector común de salida, en la
cual ahora su resistencia de emisor se retorna conectada a la fuente de alimentación negativa y mediante un sistema
potenciométrico se conecta la carga RL sin la utilización del condensador de acoplamiento en un punto con nivel de
contínua nulo.




                                                                137
