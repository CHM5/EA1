                                             V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

CAPITULO V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

V.1. - INTRODUCCIÓN:

        Al estado actual de la tecnología la electrónica lineal de los circuitos integrados fundamenta su desarrollo en
el empleo de arreglos circuitales y componentes que son de amplia utilización en la técnica de los circuitos integrados
y que son de aplicación en los circuitos amplificadores operacionales. Un ejemplo de lo expuesto es la incorporación
de las fuentes de corriente en sus diversas versiones, tal como las acabamos de estudiar, en reemplazo de
componentes pasivos, mecanismo conocido como “carga activa”.

          Con el objeto de justificar tales configuraciones resumiremos seguidamente algunas características comunes
a los circuitos integrados lineales y particularmente el comportamiento esperado de un amplificador operacional.

         Entre otras características, es deseable que un buen amplificador operacional disponga de una resistencia de
entrada muy grande (teóricamente infinita). Como dicho parámetro se corresponde con la resistencia de entrada de la
etapa diferencial de entrada, dicho requisito deriva en la necesidad de disponer de una resistencia de entrada
diferencial del mayor valor posible.

         Otro parámetro dinámico que debe maximizarse en un amplificador operacional es la ganancia de tensión o
ganancia de lazo abierto, la que teóricamente debe tender a infinito, por lo que además de la etapa de entrada
precedentemente nombrada dicho dispositivo se hallará constituido por un conjunto de etapas amplificadoras que
seguirán en cascada a la primera, tales que en conjunto proporcionen dicho alto valor de ganancia.

         La última etapa de dicha cascada es la responsable de asignarle al dispositivo su característica de baja
resistencia de salida, idealmente cero, en conjunto con una capacidad de excursión de señal compatible con las
oportunamente estudiadas en las etapas de gran señal o de potencia, así como un nivel de C.C. nulo en el terminal de
salida para evitar el uso de acoplamiento capacitivo.

         Algunas de las particularidades de la tecnología de los circuitos integrados, tales como la mayor facilidad
para integrar componentes activos tales como el transistor bipolar en lugar de diodos semiconductores o resistores de
relativamente altos valores de resistencia y mucho más para el caso de capacitores de tan solo algunos pico faradios
de capacidad, dan lugar a configuraciones que difícilmente se concebirían en la tecnología de los componentes
discretos.

         Asimismo el hecho de que en un dispositivo integrado, todos sus componentes constitutivos se hallan
dispuestos en la misma pastilla semiconductora y por lo tanto sometidos a los mismos cambios térmicos, así como la
mayor facilidad para conseguir identidad de componentes, facilita la aplicación del mecanismo de compensación
térmica.

        Otra característica deseable de todo circuito integrado es que el mismo sea capaz de mantener su
comportamiento tanto dinámico como estático para un buen rango de valores de tensión de alimentación de modo de
no condicionar su utilización a un particular valor de tensión de fuente de alimentación.

V.2.- UTILIZACIÓN DE FUENTES DE CORRIENTE COMO CARGAS ACTIVAS:

          A los efectos de introducir el tema consideraremos en primer lugar una configuración básica en la que se
aplica la técnica de carga activa a una etapa amplificadora tipo emisor común, tal como se representa en la figura V.1.
En dicho circuito el transistor T1 es el transistor amplificador en donde se aplica la señal de excitación Vi y se toma la
tensión de salida Vo, mientras que T2 y T3 conforman una fuente de corriente del tipo espejo, siendo precisamente T2
la Carga Activa de T1 .

       Supondremos que la ganancia estática de corriente hFE de los tres transistores es lo suficientemente elevada
como para que en la fuente espejo se pueda admitir:


                                                                     VCC - VBE2-3

                                                           148
                                             V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

                               IR = IC3    y por lo tanto     IC3 = ------------------
                                                                             R

en este análisis de primera aproximación, dada las características de la configuración espejo IC2 = IC3 y por
conexión directa de colector de T2 con colector de T1 , siempre que se establezca un circuito para la corriente de base
de T1 , se tendrá también que IC1 = IC2 = IC3 .




          En cuanto a las tensiones de reposo recordemos que, en general:

                                                      VCEQ = VCC - ICQ . REST

mientras que en este caso, al ser reemplazada la carga estática (o resistencia de colector de T1 ) por el transistor T2 ,
resulta que:

                                                      VCE1 = VCC - VCE2            (V.1.)

                                                                                           (VBE2 /VT)       VCE2
La relación entre la IC2 = IC1 con la VCE se establece a través de la relación: IC2 = Is . e          . (1 + --------)
                                                                                                             VAp

de la que obtenemos:                                      IC2
                                    VCE2 = VAp . ( ------------------- - 1 )
                                                         (VBE2 /VT)
                                                    Is .e

y como:

                                                                                            (VBE1 /VT)   VCE1

                                                            149
                                                V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

                                                                                       Is e         . (1 + ---------)
                         VBE1 /VT)          VCE1                                                             VAn
    IC1 = IC2 = Is . e               . (1 + --------)  resulta: VCE2 = VAp . ( ------------------------------------- - 1 )
                                              Van                                              (VBE2 /VT)
                                                                                            Is e
y simplificando:                                       VCE1
                                         VCE2 = VAp . --------    por lo que reemplazando en la expresión (V.1.):
                                                        VAn

                     VAp                           Vap                                                 VAn
VCE1 = VCC - VCE1 . -------      ;    VCE1 ( 1 + ------- ) = VCC         o sea:      VCE1 = VCC . -------------- (V.2.)
                     VAn                           VAn                                              VAn + VAp

        Si ambos transistores fuesen idénticos VAn = VAp y así la VCC se repartiría en partes iguales como

                                                              VCC
                                                VCE1 = VCE2 = -------
                                                                 2

pero como de hecho entre transistores PNP y NPN integrados en la misma pastilla semiconductora se tienen
diferentes tensiones de Early (VAn distinto a VAp ) se obtendrán distintas tensiones de reposo para T1 y T2.

        Esto no sería grave siempre que T1 opere en la zona activa y lineal con cierta capacidad de excursión y T2
opere fuera de saturación de modo que su resistencia de salida ro2 fuese lo suficientemente elevada.

         Pero lo que ocurre, tal como se observa en la figura V.2., es que al no tenerse rectas de cargas la curva
característica de salida de uno de los transistores es la “figura de carga estática” del otro y viceversa y lo
inconveniente es que la intersección ya no se produce de un modo transversal (como ocurría con una R.C.E.) sino
que lo hacen de una manera tangencial, originando un punto de reposo de alta inestabilidad. Una muy pequeña
variación en las características de funcionamiento de uno de los transistores genera, por esta razón, una gran
variación en la tensión de reposo de ambos.

         Aún para condiciones normales de trabajo el VCEQ del transistor de T1 es totalmente incierto. Para que el
circuito opere adecuadamente la carga debe hallarse bien definida y acoplada directamente de modo que sea ella la
encargada de fijar el potencial de continua del nodo de conexión entre los colectores de ambos transistores.

         Desde el punto de vista dinámico, la carga del transistor T1 para estas componentes es la resistencia de salida
del transistor T2 por lo que atento a que su valor es comparable con la resistencia de salida de T1, la resistencia de
carga dinámica de esta etapa resulta ser:

                           ro1 . ro2
                   Rd1 = -------------       y en consecuencia la ganancia de tensión:        Av1 = -gm1 . Rd1
                          ro1 + ro2

lográndose valores de ganancia mucho más altos que con resistencias de colector pasivas, ya que para igual VCC e ICQ
la resistencia de salida ro2 es mucho mayor que la mayor resistencia pasiva de colector que se pudiera conectar.

         La figura V.3. representa una aplicación práctica de la técnica de utilización de fuentes de corriente como
carga activa. Puede comprobarse que en dicho circuito T5 y T6 constituyen una fuente de corriente tipo espejo que
polariza a la etapa amplificadora diferencial compuesta por los transistores T1 y T2. La carga de esta etapa diferencial
se halla conformada por la fuente de corriente espejo compuesta por los transistores PNP T3 y T4 a modo de carga
activa, además de la carga propiamente dicha, denominada RL.

        Para las componentes estáticas y como ya se demostrara, se tendrá:

                                                    VCC + VEE - VBE6
                                       ICQ5 = IR = ---------------------------
                                                              R
                                                             150
                                             V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




mientras que por las ramas diferenciales T1 - T3 y T2 - T4 dicha corriente se dividirá en dos partes iguales, es decir:

                                                                        ICQ5
                                         ICQ1 = ICQ3 = ICQ2 = ICQ4 = ----------
                                                                          2

         En cuanto a las tensiones de reposo y dado que VET1-2 = -VBE1-2 = -0,6 V se tendrá lo siguiente:

                  VCEQ6 = -VCEQ3 = VBEu = 0,6 V         ;     VCEQ1 = VCC         y      VCEQ5 = VEE - 0,6 V

mientras que las tensiones de reposo de T2 y T4 podrán estar comprendidas entre 0 y (VCC + 0,6 V)
dependiendo del valor del potencial de C.C. que sobre el nodo unión de sus colectores imponga el circuito de carga
que en la figura se halla representada a través de la resistencia RL.

         En cuanto al comportamiento dinámico frente a una señal de excitación de modo diferencial vd = v1 - v2
el mismo se puede estudiar sobre el circuito equivalente de la figura V.4., en donde además se han marcado los
sentidos de referencia de todas las corrientes de modo diferencial que aparecen debido a dicha excitación. Tal como
se observa en ese circuito equivalente, sobre la carga se tendrá una corriente de modo diferencial total conformada
por:
                                                     Id = Icd2 + Icd4

y si consideramos identidad en los transistores de ambas ramas Id = 2 . Icd, y dichas corrientes de colector de modo
diferencial darán lugar a una tensión de salida para dicho modo que se podrá expresar de acuerdo a:

                                                     vod = 2 . Icd . Rd
         Para una mejor información se desea asociar el circuito equivalente indicado en la figura V.5. con el
comportamiento dinámico para la señal diferencial, por lo que debemos encontrar las relaciones de equivalencia entre
dicho circuito equivalente y el correspondiente a la representación de la figura V.4. En este último, la resistencia de
entrada es la resistencia de entrada diferencial, que como es sabido, resulta ser:
                                                            151
                                                   V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional


                                                       vd
                                              Rid = --------- = 2 . hie1-2               (V.3.)
                                                       Ibd

          Por otro lado, el parámetro que controla la corriente del generador de salida del último circuito equivalente,
es decir la transconductancia diferencial Gmd se define como:

                                                  Id (con la salida en corto circuito)
                                          Gmd = -------------------------------              (V.4.)
                                                                  vd

mientras que en el circuito de la figura V.4., imponiendo la condición de corto circuito en la salida, la corriente
diferencial en el cortocircuito resulta ser la suma de ambas corrientes de colector diferencial (la de los transistores T2
y T4), es decir:
                                              Id (con la salida en corto circuito) = 2 . Icd

pero en cualquiera de los transistores:                                                                           vd
                                                   Icd = hfe . Ibd                  mientras que        Ibd = ---------
                                                                                                                2 . hie
con lo que reemplazando:
                                                                  2 . hfe
                           Id (con la salida en corto circuito) = ---------- . vd       y         Gmd = gm1-2      (V.4’.)
                                                                  2 . hie




         Por último, la resistencia de salida Ro del modelo equivalente propuesto es:     r02 . ro4
                                                                                  Ro = -------------    (V.5.)
                                                                                          ro2 + ro4
       Conocido el modelo equivalente, ya que en la misma figura V.5. se ha agregado la carga Rd , mediante el uso
del mismo se puede determinar la ganancia de tensión de modo diferencial:

                                         vod         Gmd . vd . (Ro // Rd )
                                  Avd = -------- = -------------------------------- = gm1-2 . (Ro // Rd )                 (V.6.)
                                                                    152
                                                V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

                                           vd                  vd

desprendiéndose que el sistema estudiado posee una ganancia de tensión de modo diferencial igual al doble de la que
presenta una etapa diferencial convencional, cargada en forma asimétrica como en nuestro caso.

         Si en una dada aplicación se tiene que      Rd << Ro       resulta    Avd = gm1-2 . Rd = 40 . ICQ1-2 . Rd

         En cambio si    Rd >> Ro se obtendría el mayor valor de ganancia posible:                    1
                                                                                           Avd = -------------
                                                                                                   ηN + ηP

que típicamente, de acuerdo a los valores de tensión de Early del semiconductor, variará entre unas 1000 y 2000 veces.

          Por otro lado en la figura V.6. se ha representado el circuito equivalente válido para el modo común y en el mismo
se han indicado asimismo los sentidos de referencia de las corrientes para este modo de excitación. Se desprende de dicho
análisis que, al menos teóricamente, es decir si existe simetría completa entre ambas ramas de la configuración diferencial y
su correspondiente carga activa, la corriente de salida o componente de modo común de la corriente en la carga sería nula
por lo que la C.M.R.R. sería de valor infinito.

         En la práctica tal simetría perfecta no es posible de obtener, de modo que la componente remanente de modo
común de la corriente en la carga entonces queda rechazada en función de la constancia en la corriente de la fuente de
polarización ICQ5 o sea en forma directamente proporcional al valor de Ro5 . Estas características hacen que el valor de la
C.M.R.R. para este caso solo puede obtenerse por medición.

          A lo largo del desarrollo de este capítulo veremos otras topologías prácticas en las que se utiliza esta técnica de
carga activa.

V.3.- ESTUDIO DE ETAPAS DE ENTRADA DE AMPLIFICADORES OPERACIONALES:

V.3.1.- Ejemplo genérico comparativo:

         Antes de iniciar el análisis específico del amplificador operacional 741 y con la finalidad de poder establecer
ciertas comparaciones, consideraremos el circuito amplificador que se indica en la figura V.7. En este circuito la
segunda etapa, indicada con A2 , debe proporcionar muy alta ganancia y también muy alta resistencia de entrada de
modo que la carga dinámica de la primera y por lo tanto la ganancia de la misma sea lo más grande posible. Al
respecto supondremos que esta segunda etapa presenta una resistencia de entrada cuyo valor típico es de Ri2 = 5,5
MOhm y que en la primera hFE = hfe = 240.

         Estudiaremos el comportamiento de este circuito particularmente para bajo nivel y desde frecuencias tan
bajas como “0” Hz y hasta frecuencias para las cuales los efectos capacitivos asociados a las junturas y a la difusión
de portadores en la base, inclusive los efectos de condensador físico C conectado en el circuito, son despreciables (a
este rango se lo conoce normalmente como frecuencias bajas y medias).

          La estructura de este circuito es similar a la del ejemplo estudiado en el apartado precedente ya que la única
diferencia es el tipo de transistor con que son realizados tanto el amplificador como el circuito de carga activa (en
este caso PNP y NPN respectivamente, a la inversa que en el circuito de la figura V.3.) por lo tanto si se deseara
asociarle a este amplificador un modelo equivalente en base al parámetro Transconductancia Diferencial (Gmd ) tal
como el de la figura V.8., la interpretación de los componentes de tal modelo serían las mismas que las obtenidas
para el circuito de la figura V.3., es decir:

                            Gmd = gm1-2 = 40 . ICQ1-2 = 40 . 4,75 . 10-6 = 190 . 10-6 A/V




                                                            153
                                                  V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




                                                    hfe1-2          240
                              Rid = 2 . hie1-2 = 2 . --------- = 2 . -------- . 106 = 2,52 MOhm
                                                    gm1-2           190

                  1                                                                  1
        ro2 = -------------        con      ηP = 5 . 10-4         ro2 = ------------------------- = 13,1 MOhm
               ηP . gm2                                          5 . 10-4 . 190 . 10-6

                  1                                                                  1
      ro4 = -------------        con     ηN = 2,5 . 10-4         ro2 = --------------------------- = 26,2 MOhm
             ηN . gm4                                                    2,5 . 10-4 . 190 . 10-6

                                              r02 . ro4       13,1 . 26,2 . 106
                                       Ro = ------------- = -------------------------- = 8,7 MOhm
                                             ro2 + ro4          13,1 + 26,2

en consecuencia:                         8,7 . 5,5 . 106
                            Ro // RL = ---------------------- = 3,75 MOhm       y la ganancia de tensión diferencial será:
                                          8,7 + 5,5

                                Avd = Gmd . (Ro // RL ) = 190 . 10-6 . 3,75 . 106 = 712,5

         Por otro lado estudiando el comportamiento del circuito para frecuencias suficientemente altas como para
observar los efectos de la presencia del condensador C = 30 pF, antes de que sea necesario tener en cuenta a los
efectos intrínsecos de las capacidades internas de los transistores, a medida que se incrementa la frecuencia, la
reactancia capacitiva de C va en disminución hasta hacerse de mucho menor valor que la resistencia de entrada de la
segunda etapa (Ri2 ), por lo que la mayor parte de la corriente diferencial de salida de la primera etapa se deriva por
C.



                                                               154
                                              V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

        Ante la necesidad de tal análisis es posible considerar que la segunda etapa es un amplificador tipo
operacional y por lo tanto su terminal inversor de entrada, tal como se justificará oportunamente, se comporta como
una Tierra Virtual (no toma corriente) y por lo tanto la tensión de salida del sistema es la caída que Id produce en XC ,
o sea:

                        1                                                                                       1
         Vo = Id . -----------      pero como       Id = Gmd . Vd               resulta       Vo = Gmd . ------------- . Vd
                    j.ω. C                                                                                  j.ω. C

con lo que la ganancia de tensión, en ese rango de frecuencias y de todo el sistema, en términos de módulo es:

                                                 ! Vo !            Gmd
                                      ! Avda ! = !-------- ! = --------------        (V.7.)
                                                 ! Vd !         2.π.F.C

cuya representación en función logarítmica de la frecuencia, arroja como resultado el diagrama indicado en la figura
V.9.

        Definiendo como Producto Ganancia por Ancho de Banda al producto entre el valor de la ganancia a una
dada frecuencia y ese valor de frecuencia, se tiene que, para el punto en que la ganancia !Avda ! es “0” dB (ó 1),
dicho producto PGB resulta ser:

                                                       PGB = 1 . Fu
y a partir de la ecuación (V.7.):
                                                        Gmd
                                             Fu = -----------------        (V.8.)
                                                    2 . π. C

por lo que para el caso en que C = 30 pF se obtiene un producto ganancia por ancho de banda de:

                                                   190 . 10-6
                                    PGB = Fu = ---------------------- = 1 MHz.
                                               6,28 . 30 . 10-12

debiendo aclararse que en este ejemplo se adecuó la corriente de la fuente de corriente de polarización en 9,5 µA a
fin de obtener el calculado PGB, para luego comparar con los resultados que obtendremos con el amplificador
operacional 741.

         Consideraremos por último, el caso en que a la etapa bajo estudio se le aplica una excitación diferencial de
gran amplitud, tal que produzca que la totalidad de la corriente de la fuente de corriente de polarización se vuelque
sobre una de las ramas del amplificador diferencial, mientras que en la otra rama la corriente resulte nula. Dicha señal
de excitación, además, tiene una relativamente alta velocidad de variación (puede ser una señal sinusoidal de alta
frecuencia o bien una señal tipo escalón de gran amplitud).

         Bajo tal condición se observará la forma o velocidad de variación de la tensión de salida identificándose que
dicha velocidad de variación se encuentra limitada y consecuentemente se produce una deformación o distorsión en
la señal amplificada. Para caracterizar dicha limitación se define y especifica para este tipo de etapas el parámetro
Velocidad de Excursión o en inglés SLEW RATE. Entonces, por definición:

                                                              dVo
                                             SLEW RATE = SR = --------                    (V.9.)
                                                               dt

          La figura V.10. es representativa de la condición de operación precedentemente descripta. En ella, volviendo
a atribuirle la característica de tierra virtual al terminal de entrada de la segunda etapa, la tensión de salida vuelve a
ser la diferencia de potencial que sobre el condensador C produce la corriente que lo atraviesa motivo


                                                            155
                                               V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




por el cual:
                                            4 . π . Fu . ICQ1-2
                                     SR = ------------------------------   (V.11.)
                                                    Gmd

de la que se deduce:
                       - El SR aumenta con el PGB del operacional;
                       - El SR aumenta disminuyendo la transconductancia de la etapa diferencial Gmd (*)
                       - El SR aumenta si se aumenta la corriente de polarización de la etapa diferencial ICQ1-2 (*)

(*) Ambas variaciones deben ser originadas por una característica de la estructura circuital de dicha etapa ya que de
lo contrario se compensarían mutuamente tal como ocurre en nuestro ejemplo, al ser Gmd = gm.

         Estas características sumado a la necesidad de obtener altas Rid y buenos rangos dinámicos de operación,
son las consideraciones que privan (hay otras que veremos más adelante) como lineamientos para el proyecto de las
etapas de entrada de los amplificadores operacionales, debiéndose encontrar una solución de compromiso como en
muchas otras situaciones de la práctica profesional.

V.3.2.- Etapa de entrada del Amplificador Operacional 741:

         Se ha seleccionado a este amplificador operacional para el desarrollo de esta temática en razón de que al
estado actual de la tecnología, en la electrónica lineal integrada es el componente de uso más generalizado para
aplicaciones de bajo nivel y de baja frecuencia. Es provisto por la mayoría de los fabricantes de componentes
semiconductores y se dispone de él la más amplia información, entre la que se puede contar el diagrama esquemático
de su circuito constitutivo.

        En razón de la citada multiplicidad de fuentes de provisión, no debe esperarse una uniformidad en la
información que los fabricantes proporcionan, particularmente en lo relacionado a algún parámetro específico así

                                                            156
                                            V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

como a partes de su circuito constitutivo. En la figura V.11. se ha representado el circuito correspondiente a su
primera etapa, incluyendo la parte de polarización. Puede observarse que en dicha figura se ha preferido contemplar
un ordenamiento diferente en las ramas constitutivas del circuito, de izquierda a derecha, pero el circuito en sí es
coincidente con la mayoría de los diagramas esquemáticos que proporcionan los fabricantes.

         A los efectos de realizar un estudio y verificación del circuito mediante cálculos numéricos, supondremos
que el mismo se alimenta con las tensiones VCC = VEE = 15 V y en primer lugar verificamos el comportamiento
estático del mismo.




         Puede observarse que los transistores T11 y T12 , al disponer de un cortocircuito entre sus terminales de base
y colector, funcionan como diodos, en un circuito serie en el que además se incluye al resistor de resistencia R5 = 39
KOhm y en donde las fuentes de alimentación los polarizan en forma directa. En consecuencia, suponiendo
despreciables a sus corrientes de base, las corrientes de colector de dichos transistores resulta:

                                          VCC + VEE - 2 . VBEu               30 - 1,2
                          ICQ11 = ICQ12 = -------------------------------- = -------------- = 0,723 mA
                                                     R5                     39 . 103

          Ya que los transistores T11 y T10 operan formando una fuente de corriente tipo WIDLAR, la corriente por
este último debe satisfacer la ecuación:
                                            VT            ICQ11      25 . 10-3          723 . 10-6
                                 ICQ10 = --------- . ln --------- = ------------- . ln -------------
                                            R4            ICQ10        5 . 103             ICQ10
y el valor de ICQ10 que cumple con dicha condición, obtenido luego de un proceso de aproximación sucesiva es
aproximadamente 18,5 µA. Considerando nuevamente que las corrientes de base resultan despreciables (2 . IB3-4 <<

                                                         157
                                              V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

ICQ10 ) debido a la conexión directa de colector de T10 con colector de T9              y dado que este último forma
conjuntamente con T8 una fuente de corriente del tipo espejo, se tendrá:

                                             ICQ8 = ICQ9 = ICQ10 = 18,5 µA

        Por razones de simetría y admitiendo que a través de los circuitos de excitación conectados a sus bases,
podrán establecerse las pequeñas corrientes de polarización (IB1-2 ), la corriente de colector de T8 , es decir ICQ8 = 18,5
µA debe subdividirse en dos partes iguales como corrientes de colector de T1 y T2, vale decir que aproximadamente:
                                                             ICQ8
                                            ICQ1 = ICQ2 = ---------- = 9,5 µA
                                                               2

y dado que sus emisores se hallan directamente unidos con los de T3 y T4, que a su vez poseen sus bases polarizadas
mediante la conexión directa con colector de T10 , se tendrá:

                                               ICQ3 = ICQ4 = ICQ1-2 = 9,5 µA

         Por idéntica razón, dado que T5 y T6 se unen por colector con los de T3 y T4 y además disponen sus bases
polarizadas a través de su conexión con emisor de T7, resulta que:

                                               ICQ5 = ICQ6 = ICQ3-4 = 9,5 µA

para lo que deberá cumplirse que:
                                      VR3 = VBE5 + ICQ5 . R1 = 0,6 V + 9,5 . 10-6 . 103 = 0,609 V

y consecuentemente, considerando que 2 . IB5 = 2 . IB6 resultan despreciables, la corriente por T7 es:

                                                     VR3          0,609
                                             ICQ7 = ---------- = ------------ = 12 µA
                                                       R3        50 . 103

         Desde el punto de vista de las tensiones de reposo además se observa:

                  VCEQ11 = -VCEQ12 = -VCEQ8 = VBEu = 0,6 V              y     VCEQ5 = VBEu5 + VBEu7 = 1,2 V

y suponiendo nulos los potenciales de continua de las bases de T1 y T2 a través de los circuitos de excitación, la
tensión continua del nodo (A) contra masa resulta:

                                             VAT = - (VBEu1-2 + VEBu5-6 ) = -1,2 V
con lo que:

VCEQ10 = VEE + VAT - ICQ10 . R4 = 15 - 1,2 - 18,5 . 10-6 . 5 103 = 13,7 V          y    VCEQ9 = -VCC + VAT = -16,2 V

VCEQ1-2 = VCC - VEBu8 + VBEu1-2 = VCC = 15 V y VCEQ3 = -VEE + VR3 + VBEu7 + VBEu1 = -15+0,609+2.0,6 = -13,2 V

mientras que las tensiones de reposo de los transistores T4 y T6 dependerán de la tensión continua que en la unión de
sus colectores imponga el circuito de carga o segunda etapa del amplificador operacional que verificaremos más
adelante.

          Los cálculos precedentes nos permiten apreciar que todos los transistores y aún aquellos que operan como
diodos, funcionan en la zona activa y lineal de sus características. Debe tenerse presente que estos dispositivos
bipolares poseen una VCE(sat) reducida, cercana a los 200 ó 300 mV por lo que al hallarse con una tensión de reposo
de tan solo 600 mV ello es suficiente como para que su resistencia de salida sea tan elevada como en el resto de la
zona activa y lineal (lo que es importante para los que desempeñan funciones de fuentes de polarización o de carga
activa), o bien como para permitir cierto rango de excursión en su punto dinámico de trabajo.



                                                           158
                                                V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

         Por este motivo a continuación pasamos a estudiar el comportamiento para una señal de bajo nivel, y como
siempre hasta ahora, de baja frecuencia. El nodo unión de las bases de los transistores T3 y T4 , nodo al que hemos
llamado (A), tiene conectada una fuente de corriente constante conformada por el transistor T10 (fuente WIDLAR)
que en consecuencia debe entregar una corriente: IB3 + IB4 + ICQ9 . Considerando una excitación diferencial
dispuesta entre las bases de los transistores T1 y T2 el balance total de corriente dinámica diferencial en dicho nodo es
nulo por lo que el mismo se comporta como una tierra virtual.

          En cambio para una señal de modo común debe considerarse que entre dicho nodo (A) y masa se dispone la
resistencia de salida de dicha fuente de corriente Widlar Ro10 , por la que circularán ambas corrientes de base de
modo común. Por otra parte, nuevamente para la señal diferencial la unión de los colectores de T1 y T2 , a donde se
halla conectada la fuente de corriente espejo conformada por T8 y T9, también se comporta como una tierra virtual y
el circuito fuente de corriente espejo realizado con T5 (con R1 ) y T6 (con R2 ) se desempeña como carga activa de la
configuración diferencial.

         El circuito equivalente para la señal diferencial se representa en la figura V.12. Se ha supuesto que para un
instante de tiempo dado la tensión de modo diferencial de excitación (vd ) es positiva, por lo que las corrientes de
colector diferencial en los transistores T1 y T2 (Icd), con los sentidos de referencia adoptados, también resultan
positivas e iguales en magnitud, dada la característica de simetría de ambas ramas.

         Debido a la conexión directa entre los emisores de T1 y T3 así como la de T2 y T4 , las corrientes de colector
diferencial en los transistores T3 y T4 se ven obligadas a seguir (en módulo y en fase) a las correspondientes a T1 y T2
respectivamente y también se han marcado en el circuito de la figura V.12.

          El transistor T3 tiene conectado como carga en su colector el circuito serie integrado por el diodo base-
emisor de T5 (ya que T5 tiene su juntura base-colector en corto circuito) y el resistor R1 de modo que la corriente por
esta última (y por lo tanto corriente de emisor de T5 ) no es otra que la misma corriente Icd (igual magnitud y fase).
Dado que el circuito base-emisor de T6 en conjunto con R2 es espejo del correspondiente a T5 - R1 , la corriente por
R2 o corriente de emisor y prácticamente corriente de colector de T6 es coincidente (en módulo y fase) con la de T5,
es decir Icd.

         Finalmente, por los sentidos que tienen las corrientes de colector diferencial de T4 y T6 , la corriente por la
carga Ri2 resulta ser:
                                            Id = Icd1 + Icd2 = 2 . Icd

         De la misma forma como se hizo para los circuitos amplificadores de las figuras V.3. y V.7. se desea
asociarle a la primera etapa del amplificador operacional 741, un modelo equivalente en base al parámetro
transconductancia (Gmd ) tal como el que se ha representado en la figura V.13. Para hallar los componentes del
mismo estudiamos el comportamiento del circuito de la figura V.12. En este último puede observarse que se aplica
una señal diferencial sobre la base de T2 que tiene su colector a masa y se halla cargado por emisor por el transistor
T4 operando en una configuración base común ya que la base del mismo está conectada con el nodo (A) que como
quedó dicho se comporta como una tierra virtual.

          Esta disposición puede relacionarse con las propiedades que introducía sobre el comportamiento diferencial,
la presencia del resistor Re en los emisores de ambas ramas diferenciales (ahora de valor hib = (1/gm) es decir    hib
= 106 /(40 . 9,5) = 2,6 KOhm) en cuanto a la ampliación del rango dinámico lineal de la etapa. Asimismo y en cuanto
a la resistencia de entrada diferencial de esta etapa que es la correspondiente al mismo amplificador operacional:

  Rid                                                     1
------- = hie1-2 + hfe1-2 . hib3-4 = hie1-2 + hfe1-2 . -------- = 2 . hie1-2   por lo tanto   Rid = 4 . hie1-2   (V.12.)
  2                                                    gm3-4

por lo que tomando como hfe = 240 para todos los transistores, numéricamente dicha resistencia de entrada resulta:
                                    hfe1-2          4 . 240
                        Rid = 4 . ------------ = --------------------- = 2,5 MOhm
                                    gm1-2        40 . 9,5 . 10-6



                                                              159
                                                     V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




que puede compararse con la especificación de los valores típicos que para dicho parámetro proporcionan los
fabricantes. Se comprueba que la estructura circuital de la etapa de entrada del amplificador operacional 741 se presta
para optimizar la resistencia de entrada del mismo a la par de lograr una muy buena linealización de la transferencia.

         Por otra parte, según la definición de la transconductancia diferencial (V.4.) debemos determinar la corriente
diferencial efectuando un corto circuito en la carga Ri2 . Como en el anterior circuito la corriente diferencial en el
corto circuito es 2 . Icd1-2 y para evaluarla en relación a la tensión de excitación de modo diferencial consideramos el
circuito equivalente de la parte T1 - T3 (que es coincidente con la parte T2 - T4), tal como se representa en la figura
V.14.a. y V.14.b. De la misma se deduce que:

           Vd               1              Vd         gm . Vd                                      gm                      gm
Icd1-2 = ------- . ------------------- = ---------- = -----------   por lo tanto   Id = 2 . Icd = ------ . Vd   y   Gmd = ------
            2        hib1-2 + hib3-4      4 . hib         4                                      2                   2

cuyo valor resulta:                                         40 . ICQ1-2
                                                    Gmd = ----------------- = 20 . 9,5 . 10-6 = 190 µA/V.
                                                                 2

         Puede constatarse que la etapa de entrada del amplificador operacional 741 estructuralmente dispone de una
resistencia de entrada igual al doble de la que se tenía en el ejemplo genérico comparativo del apartado anterior,
mientras que su tansconductancia diferencial resulta ser la mitad de la que se obtenía en el ejemplo anterior, motivo
por el cual en esta etapa se puede operar con una corriente de reposo del doble de valor, conservando los resultados
numéricos tanto de la resistencia de entrada diferencial (2,5 MOhm) como de la transconductancia diferencial (190
µA/V). Asimismo, como se demostrará más adelante, esta estructura circuital por la misma razón, permite conseguir
que con el mismo producto ganancia por ancho de banda de 1 MHz que se tenía en el ejemplo anterior, se obtenga
una velocidad de excursión (SR) de valor igual al doble de la de aquel circuito.

         Previamente determinaremos la resistencia de salida del modelo de transconductancia que le corresponde a
la etapa que estamos estudiando. Como puede observarse en el circuito de la figura V.12., siendo el punto de
conexión de la carga Ri2 la unión de los colectores de T4 y T6, la resistencia de salida de esta primera etapa del
amplificador operacional 741 resultará:

                                                               Ro = Ro4 // Ro6
                                                                    160
                                              V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




        Correspondiendo ello a un circuito equivalente como el indicado en la figura V.15., tanto Ro4 como Ro6
responden a configuraciones del tipo “Re sin puentear” cuyo valor, tal como lo expresa la ecuación (II.58.), puede
determinarse con la expresión general:
                                                              hfe . Re
                                          Ro = ro . ( 1 + -------------------- )
                                                           Re + hie + RT

         Para el caso particular de T4, en que RT = 0 (también para el caso en que RT << (hie + Re))

                 gm . hie . Re
Ro = ro . ( 1 + -------------------- )     y si en el mismo caso, además     Re << hie       Ro = ro ( 1 + gm . Re )
                   hie + Re

                                 Rid                                        1
entonces, para T4 :      hie = -------- = 625 KOhm             y     Re = hib2 = ------- = 2,6 KOhm
                                  4                                                 gm

                                                       1                       2                  2
por lo que Ro4 = ro4 (1+gm .hib2 ) = ro4 ( 1 + gm . ------ ) = 2 .ro4 = ------------ = ---------------------- = 10 MOhm
                                                      gm                 ηP . gm 5 . 10-4 . 380 . 10-6

          En cuanto al cálculo de Ro6 debe observarse que T6 en su base tiene conectado a R3 en paralelo con la
resistencia de salida de una configuración colector común de T7 y en paralelo a su vez con la resistencia de entrada de
T5 (del tipo Re sin puentear). De tal forma que para el caso de T6 , RT resulta ser más bajo que R3 por lo
que nuevamente se cumple que RT << (hie + R2). Pero simultáneamente R2 << hie por lo que:

                                 1                                     1
Ro6 = ro6 (1 + gm . R2 ) = ------------- . (1 + gm . R2 ) = ------------------------- . (1 + 380 . 10-6 . 103 ) = 18 MOhm
                            ηN . gm                           2 . 10-4 . 380 . 10-6
y en consecuencia la resistencia de salida de la primera etapa resulta:

                                           Ro4 . Ro6          10 . 18 . 106
                                    Ro = ----------------- = --------------------- = 6,5 MOhm
                                           Ro4 + Ro6             10 + 18

considerando ahora la resistencia de entrada de la segunda etapa, la resistencia de carga dinámica de la primera es:

                                                           161
                                                  V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional


                                                 Ro . Ri2           6,5 . 5,5 . 106
                                          Rd = ----------------- = --------------------- = 3 MOhm
                                                 Ro + Ri2             6,5 + 5,5

Ganancia de tensión diferencial:

                                     Avd = Gmd . Rd = 190 . 10-6 . 3 . 106 = 570 (55,1 dB)

Producto ganancia por ancho de banda:
                                                   Gmd                 190 . 10-6
                                        Fu = ----------------- = ------------------------- = 1 MHz.
                                                2 . π. C          6,28 . 30 . 10-12

y para señales fuertes, la Velocidad de Excursión:

                                      4 . π . Fu . ICQ1-2              4 . 3,14 . 106 . 9,5 . 10-6
                               SR = ------------------------------ = ----------------------------------- = 0,63 V/ µSeg.
                                              Gmd                            190 . 10-6

con lo que queda demostrado que la modificación de la estructura circuital permitió que manteniendo las restantes
prestaciones, en el 741 se logra mejorar la característica de velocidad de excursión. Asimismo puede compararse los
resultados numéricos obtenidos con las correspondientes especificaciones que proporcionan los fabricantes.

V.3.3.- Otra etapa de entrada de amplificador operacional :

         La figura V.16. muestra otra configuración utilizada como etapa de entrada de amplificador operacional
pudiéndose comprobar la utilización de una fuente espejo tipo NPN como carga activa y la introducción de sendos
resistores Re en los circuitos de emisor de los transistores dispuestos en forma diferencial.

         Como nuevamente la corriente diferencial en la carga es el doble de la corriente de colector diferencial y con
el objetivo de determinar la transconductancia diferencial de este amplificador consideramos el circuito equivalente
para la señal diferencial que se indica en la figura V.17. En él se tiene:

       Vd          1                                Vd                      1                gm
Icd = ----- . --------------   por lo que Id = 2 . Icd = ------------- y Gm = ----------------- = ------------------     (V.13.)
       2       hib + RE                                   hib + RE      (1/gm) + Re      1 + gm . Re

mientras que la resistencia de entrada diferencial es:                Rid = 2 . [ hie + (hfe + 1) . Re ]       (V.14.)

Si suponemos 2 . ICQ = 105 µA ; Re = 4,76 KOhm                               y      C = 30 pF        con este tipo de etapas se
obtienen los que se describen más adelante.

                                  gm = 40 . ICQ = 40 . 52,5 . 10-6 = 2,1 mA/V

                                                  2,1 . 10-3
                                   Gmd = -------------------------------- = 190 µA/V
                                         1 + 2,1 . 10-3 . 4,76 . 103




                                                                162
                                                    V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




                                   240
                    Rid = 2 . [ ------------- + (1 + 240) . 4,76 . 103 ] = 2,5 MOhm
                                 2,1 . 10-3

                               Gmd             190 . 10-6
                    Fu = ----------------- = ------------------------- = 1 MHz.
                            2 . π. C          6,28 . 30 . 10-12

                           4 . π . Fu . ICQ1-2           4 . 3,14 . 106 . 52,5 . 10-6
                    SR = ------------------------------ = -------------------------------------- = 3,5 V/ µSeg.
                                   Gmd                              190 . 10-6

como en esta etapa:

      roN . roP . (1 + gm Re)            [1/(2 . 10-4 . 2,1 10-3)] . [1/(5 . 10-4 . 2,1 . 10-3)] . (1 + 2,1 . 10-3 . 4,76 . 103)
Ro = ------------------------------ = ----------------------------------------------------------------------------------------------------
     roN + roP . (1 + gm Re)           [1/(2 . 10-4 . 2,1 10-3)] + {[1/(5 . 10-4 . 2,1 . 10-3)] . (1 + 2,1 . 10-3 . 4,76 . 103)}

                                                   Ro = 2,27 MOhm

resulta inferior, se puede obtener una ganancia inferior a los 55 dB de la etapa de entrada del 741.

          Esta configuración es utilizada en el amplificador operacional LM 118, en donde Re = 2 KOhm, C = 5 pF
y    2 . ICQ = 500 µA por lo que con él se puede conseguir:

                         Gmd = 476 µA/V - Rid = 1 MOhm                     - Fu = 15 Mhz.           - SR = 100 V/ µSeg

con una ganancia de tensión diferencial (así como otras prestaciones) inferior a la de las otras configuraciones.

V.3.4.- Etapas Diferenciales de Entrada Basadas en MOSFETS:

                                                                   163
                                                     V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional


             Debido a la alta densidad de integración que es posible lograr mediante la utilización del transistor MOS, desde su
descubrimiento hace ya algunos años atrás se hizo muy extendido el diseño de los circuitos integrados analógicos en base a este
componente activo, superando en tal sentido en lo que a grado de utilización se refiere, al transistor bipolar . En el tercer Capítulo
de este trabajo, y luego de una revisión de su principio de funcionamiento, se han estudiado a los circuitos amplificadores básicos
en base a MOS, asimismo en los últimos párrafos del Capítulo IV se analizó el amplificador diferencial basado en JFETs.

            Dado que un amplificador diferencial a base de MOSFETs y con carga resistiva no difiere en su comportamiento
respecto de lo ya conocido, no será objeto de estudio en esta oportunidad, en donde se pretende en cambio analizar las posibles
cargas activas y circuitos de polarización a base de este componente activo, que en conjunto con el par diferencial MOS son los
tres elementos de construcción más importantes en los circuitos integrados lineales con MOS.

V.3.4.1.- Estudio de la Linealidad de amplificador diferencial MOS en modo de vaciamiento:

           No obstante lo anticipado resulta sin embargo muy conveniente complementar los conocimientos adquiridos
analizando el rango dinámico de funcionamiento lineal que se puede esperar en un par diferencial MOS. A tal efecto
reconsideremos el circuito de la figura IV.35, si en él los transistores fueran NMOS de canal permanente (operando en modo de
vaciamiento), en su comportamiento para la señal diferencial se tendría que:
                                                            vg1 - vGS1 + vGS2 - vg2 = 0

recordando que por definición de señal diferencial:            vg1 - vg2 = vd

en tanto que de la física del MOSFET para canal bloqueado en un punto:
                                                                                     iD
                                                               vGS = VP . [ 1 - ( -------- )1/2 ]
                                                                                    IDSS

en donde vGS e iD son los llamados valores totales de tensiones y corrientes en los terminales del MOSFET. Así incorporando estas definiciones
puede describirse a la señal diferencial como:

                                                                        iD1              iD2
                                                     vd = VP . [ - ( -------- )1/2 + (--------)1/2]
                                                                       IDSS             IDSS

            Como la fuente de polarización (T3 ) siempre debe proveer la suma de las corrientes de ambas ramas del diferencial se
podrá expresar que:
                                                     iD1 = IDQ3 - iD2          e      iD2 = IDQ3 - iD1

por lo que reemplazando alternativamente en la ecuación anterior se podrá expresar a la tensión diferencial
normalizada    (vd /Vp) como una función de la corriente normalizada (iD /IDQ3) en cada una de las dos ramas, es
decir:

                                             vd
                                           ------ = -         (IDQ3 - iD2 ) / IDSS      +         (iD2 / IDSS )
                                             Vp

                                             vd
                                           ------ = +         (IDQ3 - iD1 ) / IDSS      -        (iD1 / IDSS )
                                             Vp

Entonces, para analizar estos resultados definiremos a dichas variables normalizadas como X = vd / Vp , Y1 = iD1 / IDSS        e
Y2 = iD2 / IDSS y pondremos a partir de estas últimas ecuaciones, a las corrientes Y como función de la tensión diferencial X en
forma similar a lo ya hecho para el caso de bipolares. Ello nos lleva finalmente a representar gráficamente a las siguientes dos
ecuaciones:


                                          Y1 = 0,5 . (1 + X .            [2 (IDSS/IDQ3) - (IDSS/IDQ3)2 . X2 ] )



                                          Y2 = 0,5 . (1 - X .           [2 (IDSS/IDQ3) - (IDSS/IDQ3)2 . X2 ] )


                                                                    164
                                                  V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional
Cosa que llevamos a cabo en el gráfico de la Figura V.17.1, tomando como parámetro a la relación (IDSS/IDQ3):




                                                           Figura V.17.1

             Cabe observar aquí que las zonas lineales para cada valor del parámetro (IDSS/IDQ3) se pueden identificar en:

                                        X < 0,3                       para               (IDSS/IDQ3) = 1

                                        X < 0,22                      para               (IDSS/IDQ3) = 2

                                        X < 0,1                       para               (IDSS/IDQ3) = 10

            Así, en el peor caso, cuando solo se aprovecha el MOSFET con una corriente del 10 % de su valor IDSS y por
consecuencia se opera con muy baja transconductancia, se puede conseguir un régimen de trabajo lineal para una excitación de
modo diferencial que puede alcanzar el valor de: vd < 0,1 . Vp y como las tensiones de bloqueo de canal pueden tomar valores
típicos comprendidos entre 1 y 5 Volt, estas excitaciones máximas podrán llegar hasta unos 100 a 500 mV, que se constituye en
un rango mucho más amplio que aquel que corresponde en las configuraciones bipolares con emisores directamente unidos,
aunque con mucho menor ganancia.

V.3.4.2.- Amplificador Diferencial NMOS de refuerzo:

              Su nombre tiene origen en que para su construcción se emplean solo transistores MOS de Canal N Inducido y una
configuración típica se presente en la Figura V.17.2. En dicho circuito si bien puede observarse la excitación de modo diferencial,
el análisis del mismo incluirá previamente la polarización y a posteriori su comportamiento también para el modo común.

-Análisis estático:

     a)   Por resultar idénticos los transistores, ya que se integran todos en un mismo semiconductor base, se desprende que:

                                                                      Io
                                        IDQ1 = IDQ2 = IDQ3 = IDQ4 = -------              (V.3.1)
                                                                       2

siendo Io la suministrada por la fuente de corriente de polarización indicada simbólicamente en el circuito. Cabe destacar que ello
es posible de afirmar ya que en esta etapa de análisis ambos generadores dinámicos (Vd/2) se están considerando en corto circuito
y por lo




                                                                165
                                                  V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




                                                                       Figura V.17.2

tanto el potencial de los terminales de compuerta de ambos transistores (T1 y T2) coincidirá con el de masa y como veremos más
adelante el circuito de polarización (Io – Ro) será responsable de polarizar a sus terminales de fuente, unidos entre sí con polaridad
negativa y en módulo superior a la tensión de formación de canal (VT). De este modo dado que Io es impuesta por el circuito de
polarización debido a la simetría de ambas ramas diferenciales corresponde aplicar la ecuación (V.3.1.) para determinar las
corrientes de reposo de estos dos transistores.

            Por otra parte se observará que las compuertas de T3 y de T4 se encuentran directamente conectadas a la fuente de
alimentación positiva (VDD ) o sea que reciben el potencial más positivo presente en el circuito y por ello seguramente más
positivo que los de sus fuentes y superando nuevamente la tensión de umbral de formación de canal de estos otros dos transistores,
permitiendo así cerrar a las corrientes de drenaje de los transistores T1 y T2 que ahora se transformarán en IDQ3 e IDQ4 .

              Para este tipo de MOSFETs de compuerta aislada, hemos visto en el Capítulo III que:

                  ID = B . (VGS - VT )2    para un canal bloqueado en un punto es decir      {VDS >[ (VGS - VT ) > 0]}

de modo que para nuestros cuatro transistores se tendrá:
                                                                            IDQ
                                                            VGSQ =        --------   + VT      (V.3.2)
                                                                             B

              En T3 y T4 el corto circuito entre sus terminales de compuerta y drenaje asegura el cumplimiento de la condición de
canal bloqueado en un punto. Mientras que para comprobar el cumplimiento de dicha condición en T1 y T2 debemos considerar
la ecuación de la malla formada por VDD , drenaje de T3 y/o T4 , VDS3 - VDS4, terminales de fuente de estos transistores que se
encuentran directamente unidos a los de drenaje de T1 y de T2 respectivamente, VDS1 - VDS2, terminales de fuente de estos
transistores, -VGS1 - -VGS2, terminales de compuerta de estos transistores y finalmente masa. En dichas mallas se puede plantear:

          VDD - VDS3-4 - VDS1-2 + VGS1-2 = 0 de donde             VDS1-2 = VDD - VDS3-4 + VGS1-2            pero   VDS3-4 = VGS3-4

por lo que finalmente                        VDS1-2 = VDD - VGS3-4 + VGS1-2 = VDD

resumiendo:
                                   VDS3-4 = VGS3-4         (V.3.3)    y       VDS1-2 = VDD        (V.3.4)

por lo que para lograr dicha polarización habrá que cumplir la condición VDD         > (VGS - VT ).

           De esta manera quedan determinadas las polarizaciones de todos los transistores, resultando compatibles con un
funcionamiento activo y lineal.
                                                                166
                                                    V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional


-Análisis dinámico de modo diferencial:

             En primer lugar se hace necesario analizar la carga dinámica de los transistores T1 y T2 . Para ello consideramos a
T3 y T4 que se encuentran operando con un cortocircuito entre sus terminales de compuerta (g) y drenaje (d) y con su fuente (s)
directamente conectada a los drenajes de los anteriores. El circuito de análisis se muestra en la figura V.17.3 y su correspondiente
circuito equivalente dinámico en la figura V.17.4




                                Figura V.17.3                                              Figura V.17.4

             En este último la intención es determinar la resistencia de entrada que presentan T3 y T4 entre compuerta (g) y
fuente (s) de modo que incluimos un generador de prueba Vx, tratando de determinar el cociente entre dicha tensión y la corriente
Ix que entregaría ese generador:

                          Vx                  Vx                                             Ix        1
                   Ix = -------- - gm vgs = -------- + gm Vx             por lo tanto     -------- = -------- + gm
                           rds       rds                                         Vx          rds

en consecuencia la resistencia de entrada buscada es:

                 Vx                1                             1                                                    1
              --------- = rds // ------    y como      rds >> ------     entonces finalmente               Rd1-2 = ------
                  Ix              gm                           gm                                                    gm

            En el Capitulo IV hemos analizado una etapa diferencial con FET y el resultado fue que para una carga de forma
diferencial la ganancia estaba dada por la ecuación (IV.53), mientras que en este caso, dado que se esta cargando a la etapa en
forma asimétrica el resultado sería:

             1                                                         1                                            1
     AVd = ------ . gm . Rd      por lo que en nuestro caso   AVd = ------ . gm . Rd1-2       o sea       AVd = ------     (V.3.5)
             2                                                         2                                            2

realmente baja como se puede constatar.

-Análisis dinámico para el modo común:

           Teniendo en cuenta que para este modo de excitación, los transistores T1 y T2 operan en una configuración de fuente
común con una Ro de fuente sin desacoplar y tal como se viera en el Capítulo IV, ecuación (IV.54):

          gm . Rd1-2                                                     1                                      1
AVc = ----------------------   con lo que reemplazando el mismo Rd1-2 = ------     se tiene     AVc = -----------------------   (V.3.6)
                                                                 167
                                                  V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional
       1 + gm . 2 . Ro                                                     gm                           1 + gm . 2 . Ro

             La observación de los resultados precedentes permite afirmar que si bien se cuenta con un mayor rango de linealidad
esta etapa de entrada tipo NMOS presenta una ganancia de modo diferencial muy baja debido a la configuración (carga
asimétrica) y debido a que la resistencia equivalente de carga es muy baja: el amplificador diferencial NMOS no permite asegurar
ganancias adecuadas. Se recurre entonces al amplificador diferencial CMOS o también llamado MOS Complementario que se
estudiará en los párrafos siguientes.

            Previo a ello vale la pena señalar una posible solución para llevar a la práctica el circuito de polarización que en la
figura V.17.2 se representó en forma esquemática. En la figura V.17.5 dicha solución se lleva a cabo en base a la misma
tecnología NMOS:




                            Rama de referencia
                                                                   Figura V.17.5

             Aquí los transistores de la rama de referencia son también idénticos y por tener la compuerta cortocircuitada con el
drenaje se cumple en ellos que:
                                                                                       VDD + VSS
                            VGS = VDS         y por ser los tres iguales       VGS = ------------------
                                                                                             3

ya que a igual corriente de polarización deben repartirse en igual proporción el total de la tensión de alimentación.

                                                                                                          VDD + VSS
    Luego dado que el par T5 y T8 comparten esa misma tensión de polarización resulta:           VGS5 = -----------------   (V.3.7)
                                                                                                                3

entonces la antes mencionada corriente de polarización resulta:                        VDD + VSS
                                                                        IDQ5 = B . ( ------------------ - VT)2    (V.3.8)
                                                                                             3

con lo que las corrientes de reposo en ambas ramas diferenciales resultan como se anticipara en (V.3.1):

                                                                        IDQ5
                                           IDQ1 = IDQ2 = IDQ3 = IDQ4 = -------              (V.3.1´)
                                                                          2

V.3.4.3.- Amplificador Diferencial CMOS:



                                                                  168
                                                 V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional
             En la figura V.17.6 se presenta la configuración correspondiente a un amplificador diferencial CMOS que emplea
transistores NMOS y PMOS de refuerzo en donde con el objetivo de presentar una resistencia de carga superior se están
empleando a los PMOS en una configuración espejo como carga activa del par diferencial realizado con NMOS y en donde la
tensión de polarización en el terminal de salida lo ajusta la etapa amplificadora subsiguiente por las mismas razones y de la misma
forma como ya viéramos para el caso de bipolares.




                                                               Figura V.17.6
-Análisis estático:

             Dada la identidad de los transistores y por las mismas razones que hemos considerado ya:

                                                                       Io
                                                 IDQ1 = IDQ2 =       -------         (V.3.9)
                                                                        2

             Con respecto a los transistores T3 y T4 las corrientes deberán ser iguales a las de sus pares NMOS no obstante en
rigor y considerando las corrientes salientes como negativas se tiene:
                                                                       - Io
                                                  IDQ3 = IDQ4 = -------     (V.3.10)
                                                                         2

           Para los transistores PMOS, dado que en ellos tanto VGS como VT resultan negativos y con la finalidad de
independizarnos de tales signos es posible aplicar la siguiente expresión:
                                                             ID = B . ( VGS - VT )2 (V.3.11)

recordando que la condición para su operación en la zona activa:
                                                                     VDS       > VGS       -   VT

Retornando al circuito, de la ecuación (V.3.11) para la corriente de la (V.3.10) ya conocida, es posible determinar la   VGS ,
Luego:
                                                                    VGS3 = VGS4 = -VT

y como el terminal de compuerta se encuentra directamente unido con el correspondiente al drenaje

                           VDS3 = VGS3         y en consecuencia                     VDS1 = VDD + VDS3 + VGS1

pues el terminal de fuente del transistor T1 queda a - VGS1 y en donde obviamente esta depende de la corriente ID1 según:


                                                                      B
                                                 VGS1 =            --------      +    VT
                                                               169
                                                 V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional
                                                                    ID1

             La determinación de VDS2 y VDS4 no es simple y depende mucho de la característica de los dispositivos y de la
corriente que toma la carga. Si los transistores fueran idénticos (obviando la cuestión de signos en sus parámetros) se puede
afirmar que:
                                               VDS1 = VDS12 = VDD + VDS3 + VGS1

                                                           VDS4 = VDS3 = VGS3

             No obstante la situación planteada es muy particular, la forma práctica más aconsejable para determinar los
potenciales es haciendo uso de programas de simulación, tal como el PSpice. Otra alternativa es asegurar la corriente de la etapa
siguiente haciendo uso de algún esquema apropiado de polarización, de modo de no requerir la tensión antes citada para el análisis
y permitir que ésta quede fijada por las necesidades de la etapa siguiente. Debe quedar claro que el potencial bajo análisis es muy
sensible a la carga y a las condiciones impuestas por la misma.

Análisis dinámico de modo diferencial:




                                       V.17.7                                                        V.17.8

             Para el análisis dinámico de modo diferencial y tal como hemos venido haciendo en los estudios de etapas de entrada
determinamos la corriente de salida con la carga en corto circuito, resultado de aplicar el teorema de Norton en dicho terminal de
salida, analizando las corrientes de modo diferencial que en el circuito se establecen. El transistor T3 modifica su vgs
(componente dinámica) de modo que circule a través de su canal la idd con el sentido indicado en la figura V.17.7 pero como
vgs3 = vgs4 por conexionado, al transistor T4 no le queda otra posibilidad de que la corriente de su canal sea idéntica a la de T3 ,
es decir idd tal como la indicada en dicha figura, con el mismo sentido que en el transistor T3 . Los transistores conectados como
esta indicado conforman entonces un espejo de corriente con tecnología MOS.

            Entonces la corriente y la resistencia de Norton pueden obtenerse con ayuda de la figura V.17.8.a, en donde:

                                                 IN = 2 . idd         -         RN = rds2 // rds4 =    rds / 2

            Luego si existe una carga RL para el circuito equivalente Norton indicado en la figura V.17.8.b puede definirse:

                           Rd = RN // RL         y la tensión diferencial a la salida será     Vod = 2 . idd . Rd    (V.3.12)

                                                                                             vd
            Pero                         idd = gm . vgsd        y como             vgsd = --------
                                                                                              2

dado que la unión de los terminales de fuente de los transistores T1 y    T2   queda a tierra virtual. La ecuación (V.3.12) resulta:
                               vd
                                                                170
                                                 V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional
            Vod = 2 . gm . ------- . Rd = gm . vd . Rd              y la ganancia de tensión diferencial    AVd = gm . Rd
                              2

            Se concluye entonces que también aquí la carga activa vuelve a duplicar la ganancia del amplificador diferencial, cosa
que no ocurría en un NMOS, dado que no existen espejos de corriente, pues dinámicamente nada obliga a que los transistores de
carga tengan igual vGS debiendo resaltarse nuevamente que la ganancia obtenida por una de estas etapas es importante siempre y
cuando la carga RL sea también alta. Si dicha      RL >> (rds / 2) entonces para tecnologías modernas es posible conseguir
ganancias de entre 20 y 100 veces.

Análisis dinámico de modo común:

             Las configuración descripta en la figura V.17.6 en base a la tecnología CMOS y haciendo uso del sistema de carga
activa, que como hemos visto duplica la corriente diferencial en la carga, al igual como ocurriera en los circuitos con transistores
bipolares si todo el circuito es simétrico anulan la corriente de modo común en la carga arrojando como resultado un rechazo
prácticamente infinito. También como en ese caso en la realidad las relaciones de rechazo de modo común que se obtienen son
valores finitos debido a las inevitables desigualdades en estos componentes que conforman la etapa de entrada.

             Estos desapareamientos entre ramas diferenciales son similares a los que aparecen en la tecnología bipolar y arrojan
como resultado la aparición de tensiones residuales en la salida del Op.Amp. de magnitud similar y serán estudiadas en el Capítulo
8 del presente trabajo.

             Sin embargo en las etapas de entrada CMOS debido a que tales desapareamientos entre transistores son raros por
naturaleza, se registra una tensión residual de entrada incluso si todos estos componentes semiconductores están perfectamente
igualados. Se trata en este caso de una tensión residual de característica sistemática y la única forma en que puede reducirse al
mínimo es mediante un diseño adecuadamente cuidadoso. Estas limitaciones no se presentan en la tecnología bipolar debido a que
en ella es posible conseguir un alto valor de ganancia por etapa.

V.3.5.- Amplificadores Operacionales de CMOS:

             La mayor parte de los Op.Amp. de CMOS están diseñados para utilizarse como parte de un circuito integrado de muy
alta densidad de integración (VLSI – muy alta escala de integración). En este entorno restringido de uso, a diferencia del
Op.Amp. tipo 741 por ejemplo (diseñado para propósitos múltiples), las especificaciones del dispositivo se pueden relajar siendo
menos estrictas, a cambio de un circuito más sencillo y  que como contrapartida ocupe un área de silicio mucho más pequeña.
Tal es así que la mayor parte de los Op.Amp. de CMOS no tienen etapa de salida de gran señal, pero si en un chip de VLSI, fuese
necesario que mediante este amplificador se exciten cargas fuera del chip, estos pocos Op.Amp. suelen estar equipados con una
etapa de salida del tipo clásico.

             En la figura V.17.9 se presenta una arquitectura de Op.Amp. CMOS conocida como configuración de dos etapas. El
circuito se alimenta con dos fuentes de alimentación simétricas que normalmente proveen tensiones comprendidas entre 2,5 y 5 V.
En el esquema el generador de corriente de referencia IREF puede ser externo al C.I. o bien puede ser resuelto en el mismo chip
por la solución presentada ya en la figura V.17.5. Así la fuente espejo conformada por los transistores T8 y T5 alimenta al par
diferencial T1 y T2 con la pertinente corriente de polarización. De acuerdo con la expresión (V.38) se diseña la constante B de
T5 a los efectos de obtener el valor adecuado para la etapa de entrada. Dicho par diferencial de entrada se carga con la fuente
espejo fomada por T3 y T4 de esta forma la etapa de entrada es idéntica a la estudiada precedentemente.

            La segunda etapa esta constituida por el transistor T6 en una configuración de fuente común, cargado mediante la
técnica de carga activa por medio del transistor T7 en una configuración fuente común. Como veremos oportunamente y tal
como ocurre en el 741, el circuito R – Cc tiene como objetivo llevar a la práctica la compensación necesaria para evitar las
oscilaciones. La ganancia diferencial de la primera etapa se vio ya que resulta ser

                                                 AVd1 = - gm1 . (rds2 // rds4 )




                                                                171
                                                  V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




                                                            Figura V.17.9

mientras que en la segunda etapa, el fuente común con la carga activa presentan una ganancia:

                                                   AV2 = - gm6 . (rds6 // rds7 )

con lo que la ganancia a lazo abierto, en C.C. y muy bajas frecuencias y con la salida a circuito abierto resulta:

                                                        A =     AVd1 . Av2

pudiéndose conseguir valores típicos comprendidos entre unas 3000 y 5000 veces.




                              Figura V.17.10                                              Figura V.17.11


                                                                 172
                                                 V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional
             En otros C.I. y para obtener ganancias más elevadas se puede utilizar como carga activa una fuente de corriente en
base a la fuente Wilson o bien cascodo y una configuración diferencial también en base al cascodo, todo ello realizado en
tecnología MOS, tal como se observa en el circuito de la figura V.17.10. En dicho circuito los transistores T1C y T2C son los
transistores cascodo para el amplificador diferencial formado por los transistores T1 y T2 y operan en la configuración
compuerta común (tierra virtual en sus terminales de compuerta unidos entre sí) y por ello elevan la resistencia de salida del
transistor T2 ya que de acuerdo a la ecuación III.36:

            Ro2C = rds2C + ( µ2C+ 1) rds2      que prácticamente se puede resumir como            Ro2C = (gm2C . rds2C ) . rds2

             Por otra parte los transistores T3 , T4          y     T3C , T4C conforman un espejo doble de corriente en una
configuración tipo Wilson si la observamos desde el terminal de salida de esta etapa, todo ello operando como carga activa de la
configuración diferencial recién analizada y por consecuencia logra duplicar la corriente diferencial en dicho punto de conexión
de la carga, tal como ocurría en la figura V.17.7. La diferencia es que ahora la resistencia de salida de esta configuración Wilson
(recordando la alta resistencia de entrada en la compuerta de T4 ) resulta ser también:

            Ro4C = rds4C + ( µ4C+ 1) rds3      que prácticamente se puede resumir como            Ro4C = (gm4C . rds4C ) . rds3

y la resistencia de salida de la etapa quedará como Ro = Ro2C // Ro4C pudiendo llegar a ser dos ordenes de magnitud superior
(100 veces superior ) a la del circuito de la figura V.17.7 (rds /2), con la consecuente mejora en la ganancia diferencial de esta
etapa.

Análisis dinámico de modo común:

             Las configuraciones descriptas en las figuras V.17.6, V.17.9 y V17.10 en base a la tecnología CMOS y haciendo uso
del sistema de carga activa, que como hemos visto duplica la corriente diferencial en la carga, al igual como ocurriera en los
circuitos con transistores bipolares, si todo el circuito es simétrico anulan la corriente de modo común en la carga arrojando como
resultado un rechazo prácticamente infinito. También como en ese caso en la realidad las relaciones de rechazo de modo común
que se obtienen son valores finitos debido a las inevitables desigualdades en estos componentes que conforman la etapa de
entrada.

Parámetros Residuales:

             Estos desapareamientos entre ramas diferenciales son similares a los que aparecen en la tecnología bipolar y arrojan
como resultado la aparición de tensiones residuales en la salida del Op.Amp. de magnitud similar y serán estudiadas en el Capítulo
8 del presente trabajo.

             Sin embargo en las etapas de entrada CMOS debido a que tales desapareamientos entre transistores son raros por
naturaleza, se registra una tensión residual de entrada incluso si todos estos componentes semiconductores están perfectamente
igualados. Se trata en este caso de una tensión residual de característica sistemática y la única forma en que puede reducirse al
mínimo es mediante un diseño adecuadamente cuidadoso. Estas limitaciones no se presentan en la tecnología bipolar debido a que
en ella es posible conseguir un alto valor de ganancia por etapa.

             Para comprender como se pude presentar una tensión residual de características sistemática retornemos al circuito de
la figura V.17.9 con los dos terminales de entrada cortocircuitados y conectados a masa (sin señal). Si la etapa diferencial de
entrada incluida su carga activa esta perfectamente balanceada entonces la tensión que aparece en el terminal de drenaje de T4
será igual a la de drenaje del transistor T3 que es (-Vss + VGS4 ) y como con este mismo potencial se encuentra alimentada la
compuerta de T6 , la corriente por el canal de este T6 estará relacionada con la del canal de T4 que es igual a I según:

                                                                   B6
                                                           ID6 = ------- . I
                                                                   B4

             Para que no aparezca tensión residual a la salida esta corriente debe ser exactamente igual a la corriente suministrada
por T7 en tanto que esta última, se encuentra relacionada con la corriente 2.I del transistor T5 que alimenta al amplificador
diferencial según:

                                                                   B7
                                                           ID6 = ------- . 2.I
                                                                   B5

quiere decir entonces que para que ambas corrientes de los transistores T6 y T7 sean idénticas debe satisfacerse que:

                                                              B6            B7
                                                            ------- = 2 . -------
                                                               173
                                                  V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional
                                                               B4            B5

y se esta condición no se satisface, aparece la nombrada tensión residual de característica sistemática.

             Entre otras las técnicas de diseño cuidadoso antes referidas sugieren disponer la menor cantidad de transistores
apilados entre las tensiones +VDD y -VSS que deban respetar la condición precedentemente señalada.

V.3.5.- El Amplificador Operacional de CMOS de cascodo doblado:

             Si en el circuito de la figura V.17.10 cada uno de los seis transistores ubicados debajo de T1 y T2 se sustituyen por
sus complementarios y al grupo de los seis se los desconecta de –VSS se “doblan” (los cables) y se los conecta al +VDD se
obtiene el circuito que se muestra en la figura V.17.11 en donde puede apreciarse que además del doblado se ha agregado otra
fuente de corriente, la conformada por los transistores T6 y T7 . El circuito resultante es llamado cascodo doblado y opera en
forma semejante al circuito cascodo de la figura V.17.10 .

           La diferencia es que ahora se conectan solo tres transistores apilados entre ambas fuentes e lugar de los cinco que se
pueden observar en el cascodo convencional, arrojando ello una ventaja en términos de residuo sistemático y rechazo del modo
común.

            Soluciones como esta pueden observarse en los diagramas esquemáticos suministrados por el fabricante de los
amplificadores operacionales CMOS tipo OPA705 , OPA2705 u OPA4705 (Texas Instruments – Burr Brown), tal como el que
se agrega en la figura V.17.12 a continuación:




                                                            Figura V.17.12

V.4.- CONFIGURACION D’ARLINGTON:

         Se trata nuevamente de un arreglo o conexión directa de transistores, tal que en su conjunto el dispositivo se
puede considerar como otro subcircuito, ya que posee características bien definidas y particulares. El diagrama de
conexionado básico para el caso de dos transistores unidos en D’Arlington se ha representado en la figura V.18. En
él se puede apreciar la utilización del acoplamiento de C.C. o directo entre el emisor de T1 con la base de T2 y la
unión directa de sus colectores.

         Teoricamente al menos, se pueden conectar “n” transistores de esta forma, aunque en la práctica y salvo
alguna rara excepción (fuentes reguladas), en los circuitos amplificadores lineales nunca se utilizan mas de dos
transistores en dicho conexionado, en cuyo caso se suele hablar del “par D’Arlington”. La limitación de orden

                                                                174
                                             V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

práctico se deriva del hecho de que al estar unido el emisor de T1 con la base de T2, la corriente de saturación inversa
del primer transistor (ICBo1 ) es amplificada (hFE2 veces) por el segundo transistor, en el cual en consecuencia
adquiere un valor semejante a la de los transistores de germanio, con sus consabidas limitaciones térmicas.

         Al circuito resultante del conexionado precedentemente aludido se lo puede considerar como un nuevo
transistor equivalente con sus correspondientes tres terminales: Base de T1 , unión de los colectores de T1 y T2 y
emisor de T2, tal que el mismo como veremos seguidamente, presenta una ganancia de corriente igual al producto de
las ganancias de corriente de cada transistor y si las mismas son iguales resulta hfe2 .

         En la misma figura V.18. se han marcado los sentidos de referencia de las corrientes y tensiones estáticas
que se definirían en el estudio de un circuito de polarización del par D’Arlington y en consecuencia puede deducirse
que:
                                                                                               ICQ2
     IE1 = IC1 = IB2       y como       IC2 = hFE2 . IB2        se tiene que:       ICQ1 = ---------   (V.15.)
                                                                                               hFE2

es decir que la corriente de polarización de T1 es muy inferior a la de T2 siendo esta la limitación para que ambos
transistores (en el caso que sean iguales) presenten la misma ganancia (hfe1 = hfe2 ).

        Asimismo, considerando la segunda Ley de Kirchoff se puede plantear:            VCEQ2 - VCEQ1 - VBEu2 = 0

por lo que despejando:                               VCEQ1 = VCEQ2 - 0,6 V           (V.16.)




V.4.1.- Aplicación de la Configuración D’Arlington - Ejemplo 1- D’Arlington Seguidor:

         En esta aplicación, se desea verificar el comportamiento del circuito amplificador representado en la figura
V.19. En primer lugar realizaremos el estudio de las condiciones de funcionamiento estático. Para tal fin llevamos a
cabo el circuito equivalente estático indicado en la figura V.20. , en donde:


                                          R1 . R2        500 . 500 . 103
                                   R3T = ------------- = ------------------------ = 250 KOhm
                                          R1 + R2            500 + 500

                                                       R2                     500
                                                          175
                                              V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

                                    V3T = VCC . ------------- = 12 . --------------------- = 6 V
                                                 R1 + R2               500 + 500

         Planteando la ecuación de las tensiones correspondiente a la malla de entrada de dicho circuitro se obtiene:

                                    V3T - IB3 . ( R3T + R3 ) - VBE3 - VBE4 - IE4 . RE = 0

y a partir de ella con el procedimiento que es de práctica se llega a establecer:

                                     V3T - 2 . VBEu3-4
                           ICQ4 = -----------------------------        en donde       hFED = hFE3 . hFE4
                                              R3T + R3
                                     RE + ---------------
                                                 hFED

         Como ganancia estática de corrientes del par D’Arlington es posible esperar un valor típico cercano a 104 ,
así, dado que R3T + R3 = 250 . 103 + 120 . 103 = 370 KOhm, el término:

                       R3T + R3                                                         RE
                     --------------- = 37 Ohm         resulta muy inferior a        -------- = 470 Ohm
                          hFED                                                          10

por lo que como una primera aproximación determinamos:

                                   V3T - 2 . VBEu3-4             ( 6 - 1,2 ) V
                           ICQ4 = -------------------------- = ----------------------- = 1 mA
                                            RE                     4,7 . 103

       Recurriendo ahora a la hoja de datos del circuito integrado CA3018 se obtiene que para un IC = 1 mA,
hFED = 7000 por lo que recalculando ICQ4 se obtiene:

                                          ( 6 - 1,2 ) V             4,8 V
                             ICQ4 = -------------------------- = ----------------- = 1 mA
                                       4,7 . 103 + 53             4753 Ohm

estabilizada ya que se comprueba que no depende en medida apreciable de los valores de hFED .

         Por otra parte, de la malla de salida del circuito de la figura V.20.:

                                VCEQ4 = VCC - ICQ4 . RE = 12 - 4,8 = 7,2 V.

con lo que quedan determinadas las condiciones de reposo de T4 .

        Volviendo a la malla de entrada del mismo circuito equivalente estático, y tal como se establece en la
ecuación (V.15.):
                      ICQ4                                                      1 mA
               IB4 = --------- = IEQ3 = ICQ3         por lo que      ICQ3 = ---------- = 10 µA
                      hFE4                                                       100

en tanto que por medio de la ecuación (V.16.) determinamos:

                                    VCEQ3 = VCEQ4 - 0,6 V = 7,2 - 0,6 = 6,6 V




                                                            176
                                             V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




         Atento a que pasaremos a verificar a continuación, el comportamiento dinámico del circuiuto, volvemos a
las hojas de datos del circuito integrado tipo CA3018 a fin de recabar los parámetros dinámicos tanto para T3 como
para T4 . Al respecto el fabricante especifica para una IC = 1 mA , VCE = 3 V , F = 1 KHz y T = 25ºC

                           hie = 3,5 KOhm        -    hfe = 100      -       hoe = 15,6 . 10-6 A/V

que por lo tanto se los debemos atribuir al transistor T4, mientras que para T3, dada su ICQ3 = 10 µA

         hie = 18 . 3,5 = 63 KOhm       -    hfe = 0,12 . 100 = 12       -     hoe = 0,23 . 15,6 . 10-6 = 3,59 µA/V

         En lo que hace al comportamiento dinámico haremos una serie de verificaciones con fines comparativos:

a) Excursión simétrica máxima:
                                                                              RE . RL        4,7 . 10 . 103
         En este circuito la resistencia de carga dinámica resultaría: Rd = ------------- = ----------------- = 3,2 KOhm
                                                                              RE + RL         4,7 + 10

que en este caso no es afectada por la resistencia equivalente R3T que, tal como se observa en el circuito equivalente
dinámico de la figura V.21., con C3 en corto circuito queda en paralelo con la carga, es decir:

                                                    Rd . R3T
                                             R’d = -------------- = Rd = 3,2 KOhm
                                                   Rd + R3T
luego la excursión hacia el corte es:
                                             Vomax = ICQ4 . R’d = 1 . 10-3 . 3,2 . 103 = 3,2 V
y hacia el lado de saturación:
                                             Vomax = VCEQ4 . VCE(sat) = 7,2 - 1 = 6,2 V

por lo que la excursión simétrica máxima se encuentra limitada por el corte y resulta ser            Vomax = 3,2 V

b) Resistencia de entrada de T4 :

                           Ri4 = hie4 + hfe4 . R’d = 3,5 . 103 + 100 . 3,2 . 103 = 323,5 KOhm

                                                          177
                                              V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional



c) Resistencia de carga dinámica de T3 :
                                                                        1             1
         Como la resistencia de salida de T3 es:              ro3 = --------- = --------------- = 279 KOhm
                                                                       hoe3       3,59 . 10-6

al resultar comparable a la carga (Ri4 ), la resistencia de carga dinámica de T3 resulta ser:

                                                    Ri4 . ro3         323,5 . 279 . 103
                                             Rd3 = -------------- = ---------------------- = 149,8 KOhm
                                                   Ri4 + ro3           323,5 + 279

d) en consecuencia la resistencia de entrada del D’Arlington seguidor cargado resultará:

                            Ri3 = hie3 + hfe3 . Rd3 = 63 . 103 + 12 . 149,8 . 103 = 1,86 MOhm

valor que no es afectado por la presencia del resistor de polarización R3 dado que su efecto reflejado sobre la entrada
arroja un nivel muy superior.

e) Resistencia de salida:

         Para este caso del D’Arlington seguidor la resistencia de salida resulta:

                    Rs             hie3        hie4       50 . 103          63. 103         3,5 . 103
         Ro4 = ------------ + ------------- + --------- = -------------- + -------------- + ------------ = 130 Ohm
                hfe3 . hfe4    hfe3 . hfe4     hfe4        12 . 100        12 . 100           100

f) Ganancia de Tensión:

         En función de la elevada resistencia de entrada determinada en el punto d), desde el punto de vista de la
relación de división en la entrada, la tensión en base de T3 es practicamente la tensión en el emisor de T4 para
cualquier generador de excitación que no sobrepase los 190 KOhm de resistencia interna, de este modo Vi = Vs .

         Luego, desde el punto de vista de la salida, dada la característica seguidora del BOOT STRAP, se tendrá:

                          Vo         Vo        Vi           R’d                  3,2
                  AVs = -------- = ------- . ------- = -------------- . 1 = ---------------- = 0,96
                          Vs         Vi       Vs       R’d + Ro4            3,2 + 0,13

V.4.2.- Aplicación del D’Arlington - Ejemplo 2- D’Arlington Seguidor con Carga Activa:

          Aprovechando el principio de funcionamiento de Carga Activa, atento a que el circuito integrado que se
utiliza en el ejemplo de aplicación precedente dispone, además del par internamente conectado en D’Arlington, tres
transistores más, recurrimos a los mismos con el objetivo de llevar a cabo el circuito indicado en la figura V.22. de
modo de reemplazar al resistor de emisor RE mediante una fuente de corriente tipo espejo.

         Como veremos luego, dicha fuente de corriente no solo reemplaza al componente de polarización RE sino
que con la sola condición de que el circuito de excitación sea capaz de proporcionar la corriente de base de T3
también se puede economizar el circuito ya que no resulta necesario incorporar los componentes de polarización de
base de dicho transistor.

          Para encarar el proyecto de un circuito reemplazante de superiores prestaciones, supongamos tener que
utilizar una fuente de alimentación simétrica respecto de tierra cuyo valor de tensión es de VCC = VEE = 6 V.
Recordemos que el nivel de excursión de la anterior configuración era de Vomax = 3,2 V y por lo tanto es el que
debe satisfacer la nueva configuración como mínimo. Ahora, admitiendo que la resistencia de salida de T2, vale decir
ro2 que se desempeña como carga activa sea muy superior a la resistencia de carga RL = 10 KOhm , la resistencia
de carga dinámica de T4 será unicamente RL = 10 KOhm .
                                                       178
                                                V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional


         En consecuencia para cumplimentar la excursión mínima hacia el corte se requerirá:

                                                          Vomax        3,2 V
                                                ICQ4   > --------- = ---------- = 0,32 mA
                                                            RL          104

         Para una mayor seguridad y previéndo que no pueda lograrse una ro2 >> RL debemos adoptar una corriente
de reposo ICQ4 superior. En ese sentido adoptamos ICQ4 = 0,5 mA y debido a que el emisor de T4 se encuentra
directamente unido al colector de T2, en este último se tendrá la misma corriente y será el encargado de gobernar la
polarización del D’Arlington.

         Como T1 y T2 al estar integrados en la misma pastilla son idénticos y comparten la misma malla de entrada,
es decir son espejo a través de su tensión de polarización VBE sus corrientes de polarización son iguales, es decir ICQ2
= ICQ1 = 0,5 mA , por lo que:

        VCC + VEE - 0,6 V          12 - 0,6
 R1 = ------------------------ = -------------- = 22,8 KOhm            adoptando un valor comercial    R1 = 22 KOhm
          ICQ1                    0,5 . 10-3

por lo que verificamos que:                          VCC + VEE - 0,6 V           12 - 0,6
                                      ICQ2 = ICQ1 = ------------------------ = ---------------- = 0,54 mA
                                                              R1                 22 . 103

         Para este nuevo nivel de corriente los parámetros de los transistores resultan:

         hie = 1,8 . 3,5 = 6,3 KOhm         -    hfe = 1 . 100 = 100     -    hoe = 0,6 . 15,6 . 10-6 = 9,36 µA/V

        A continuación pasamos a verificar el comportamiento dinámico del nuevo circuito, en base a los mismos
parámetros estudiados en el ejemplo anterior:

a) Excursión simétrica máxima:
                                                                  1             1
         Como la resistencia de salida de T2 es:        ro2 = --------- = --------------- = 107 KOhm
                                                                hoe2        9,36 . 10-6

la resistencia de carga dinámica de T4 resultará:

                                                       RL . ro2          10 . 107 . 103
                                                Rd4 = -------------- = ---------------------- = 9,15 KOhm
                                                      RL + ro2             10 + 107

y la excursión hacia el corte será ahora:
                                                Vomax = ICQ4 . Rd4 = 0,54 . 10-3 . 9,15 . 103 = 4,94 V

        Suponiendo que el circuito de carga así lo imponga, o bien por simetría de T2 y T4 la tensión de la fuente de
alimentación se repartirá en partes iguales como:
                                                               VCC + VEE
                                             VCEQ4 = VCEQ2 = ---------------- = 6 V
                                                                    2




                                                             179
                                             V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional




y como la tensión de saturación de estos transistores se ubica alrededor de 200 á 300 mV la excursión máxima hacia
saturación alcanzará también el valor
                                                     Vomax = 5,7 V

por lo que la excursión simétrica máxima se hallará limitada por el corte en el valor de Vomax = 4,94 V

b) Resistencia de entrada de T4 :
                                    Ri4 = hie4 + hfe4 . Rd4 = 6,3 . 103 + 100 . 9,15 . 103 = 921,3 KOhm

c) Resistencia de carga dinámica de T3 :
                                                               1             1
         Como la resistencia de salida de T3 es:     ro3 = --------- = --------------- = 279 KOhm
                                                             hoe3       3,59 . 10-6

no cambia apreciablemente a pesar que la corriente de reposo es ahora inferior al caso precedente y al resultar inferior
a Ri4 , ahora condiciona más todavía a la resistencia de carga dinámica de T3 , por lo que ésta resulta ser:

                                                    Ri4 . ro3         921,3 . 279 . 103
                                             Rd3 = -------------- = ---------------------- = 214,1 KOhm
                                                   Ri4 + ro3            921,3 + 279

d) en consecuencia la resistencia de entrada del D’Arlington seguidor cargado resultará:

                            Ri3 = hie3 + hfe3 . Rd3 = 63 . 103 + 12 . 214,1 . 103 = 2,63 MOhm
e) Resistencia de salida:

         Para este caso del D’Arlington seguidor la resistencia de salida resulta:

                    Rs             hie3         hie4       50 . 103         63. 103         6,3 . 103
         Ro4 = ------------ + ------------- + --------- = -------------- + -------------- + ------------ = 157 Ohm
                hfe3 . hfe4    hfe3 . hfe4     hfe4        12 . 100         12 . 100          100


                                                          180
                                                 V - Multietapas de Bajo Nivel: Carga Activa y Amplificador Operacional

f) Ganancia de Tensión:

         Nuevamente dada la elevada resistencia de entrada determinada en el punto d), desde el punto de vista de la
relación de división en la entrada, la tensión en base de T3 es prácticamente la tensión en el emisor de T4 para
cualquier generador de excitación que no sobrepase los 260 KOhm de resistencia interna, de este modo Vi = Vs .

         Luego, desde el punto de vista de la salida, dada la característica seguidora del circuito, se tendrá:

                           Vo         Vo        Vi           Rd4                 9,15
                   AVs = -------- = ------- . ------- = -------------- . 1 = ---------------- = 0,986
                           Vs         Vi        Vs      Rd4 + Ro4            9,15 + 0,13

        Pudiéndose notar las mejoras que el sistema de carga activa a incorporado, con una fuente de alimentación
de menor tensión y con igual consumo de la misma (1 mA). A este respecto, si se deseara reducir este consumo
podría modificarse la fuente de corriente a Widlar agregando resistencia en el circuito de emisor de T1 .

V.5.- AMPLIFICADOR CASCODE:

         Se trata de otra configuración utilizada en acoplamiento directo de dos transistores. El circuito que
estudiaremos en primer lugar se observa en la figura V.23. en donde se han escogido valores típicos para todos sus
componentes:

T1 = T2 = CA3096 , VCC = 15 V ; R1 = 82 KOhm ; R2 = 56 KOhm ; R3 = 33 KOhm ; RE = 2,2 KOhm ;

RC1 = 1 KOhm ; RC2 = 3,8 KOhm ; RL = 5 KOhm ; Rs = 1 KOhm .

V.5.1.- Comportamiento Estático:

                     R3                         33
VB1T = VCC . -------------------- = 15 . --------------------- = 2,9 V   y       VE1T = VB1T - VBE1 = 2,9 - 0,7 = 2,2 V
              R1 + R2 + R3               82 + 56 + 33

          Planteando la ecuación de las tensiones correspondiente a la malla de entrada de T1 y descontando que el
circuito estabiliza la polarización se obtiene:
                                                                       VB1T - VBE1            2,9 - 0,7
                   VB1T - VBE1 - ICQ1 . RE = 0       o sea   ICQ1 = --------------------- = ---------------- = 1 mA
                                                                            RE                 2,2 . 103

y dada la conexión directa de colector de T1 con emisor de T2 debe ser ICQ1 = ICQ2 = 1 mA

                 R2 + R3                     56 + 33
VB2T = VCC . -------------------- = 15 . --------------------- = 7,8 V       y   VE2T = VB2T - VBE2 = 7,8 - 0,7 = 7,1 V
              R1 + R2 + R3               82 + 56 + 33

                             VCEQ1 = VE2T - ICQ1 . RC1 - VE1T = 7,1 - 10-3 . 103 - 2,2 = 3,9 V

                             VCEQ2 = VCC - ICQ1 . RC2 - VE2T = 15 - 10-3 . 3,8 . 103 - 7,1 = 4,1 V

V5.2.- Comportamiento Dinámico:

        Desde el punto de vista de la señal, el circuito puede ser interpretado como un acoplamiento directo en
cascada de una etapa emisor común conformada por T1 con una etapa de base común que incorpora a T2. Por tal
motivo el circuito equivalente en este caso se indica en la figura V.24.




                                                               181
