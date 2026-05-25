                                      IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


CAPITULO IV-Multietapas de Bajo Nivel Amplificador Diferencial y Fuentes de Corriente

IV.1. - INTRODUCCION:

         Como Multietapas denominamos a todos aquellos dispositivos amplificadores que se encuentran constituidos por
más de un elemento activo amplificador o etapa amplificadora, vale decir que en dichos amplificadores debe encontrarse
necesariamente un acoplamiento entre transistores (tanto bipolares como unipolares o una combinación de estos).

          A este nuevo tipo de dispositivos amplificadores se los suele clasificar de acuerdo al tipo de circuito de
acoplamiento que utilicen en: Amplificadores de Corriente Continua por un lado, en Amplificadores que no amplifican la
frecuencia cero y en aquellos que emplean el Optoacoplamiento. Dejando de lado a los que emplean optoacopladores, en el
primer grupo recién definido se utilizan circuitos de acoplamiento directo (que acoplan C.C. y señal simultáneamente),
mientras que en los restantes, principalmente en bajo nivel y bajas frecuencias se utiliza el llamado acoplamiento a
resistencia-capacidad (o acoplamiento a RC).

          El acoplamiento capacitivo entre etapas, que en lo precedente se ha utilizado y justificado ampliamente para
conectar Cargas o Excitadores a la etapa amplificadora, si bien presenta la ventaja de permitir independizar las condiciones
operativas de C.C. respecto al resto del circuito acoplado, presenta el inconveniente de una disminución de la ganancia a
medida que bajan las frecuencias de operación debido a la limitación práctica de lograr capacitores tan altos como para
permitir el paso de la frecuencia cero.

          En un gran número de aplicaciones no reviste importancia la información que puede hallarse contenida entre la
frecuencia cero y el límite inferior de frecuencias a partir del cual el acoplamiento a RC puede ser efectivo, en tanto que el
hecho de mantener independizadas a las componentes estáticas de cada parte o etapa acoplada hace sumamente ventajosa la
utilización de este tipo de configuraciones amplificadoras denominadas en general como Multietapas con Acoplamiento de
Alterna.

          Desde el punto de vista de su estudio este tipo de dispositivos de acoplamiento de alterna resultan sumamente
sencillos de analizar ya que solo bastará remarcar, respecto a lo visto en monoetapas, la importancia de haber definido a las
Resistencias de Entrada y de Salida de la etapa amplificadora (RiA y RoA) que al analizar una etapa contigua se deberán
interpretar como resistencia equivalente de carga o de excitación (RiA de la etapa siguiente se debe interpretar como RL de
la anterior y RoA de la etapa precedente debe estudiarse como la Rs de la etapa posterior). El Método de estudio es entonces
analizar etapa por etapa tanto las condiciones de operación estáticas como dinámicas, lo cual significa respecto a lo ya visto
solo un mayor volumen de trabajo.

         En cuanto a los amplificadores de continua puede anticiparse una muy importante desventaja respecto de los
anteriores en cuanto a que cualquier desplazamiento de las componentes de reposo de una etapa previa (debido a una
variación térmica por ejemplo) es amplificado por las etapas posteriores a causa del mismo tipo de acoplamiento y puede
llegarse a producir una operación en el corte o en la saturación en las etapas finales de la cadena. También es muy
importante la ventaja ya que un buen número de aplicaciones requiere que el amplificador procese linealmente a las
componentes de C.C.

          De hecho todos los circuitos amplificadores integrados lineales son de acoplamiento directo, debido además, a la
dificultad tecnológica de integrar valores apreciables de capacidad en volúmenes de integración adecuados.

         En este trabajo estudiaremos a ambos tipos de circuitos amplificadores multietapa, dedicándose con mayor énfasis
al estudio de aquellos con acoplamiento directo, ya que constituyen la base de la electrónica analógica integrada de
actualidad. Además por su simplicidad, la otra variante de acoplamiento será considerada a través de algunos ejemplos
típicos.

          Consecuentes con ello y entrando ya a la categoría de amplificadores multietapa de acoplamiento directo pueden
detectarse ciertas conexiones o arreglos muy frecuentemente utilizados y que proporcionan desempeños bien definidos y
particulares y es sobre la base de su comportamiento en que se hallan basados los circuitos lineales integrados; ellos son a
veces denominados subcircuitos y un ejemplo claro lo constituyen el Amplificador Diferencial y las Fuentes de Corriente
Activas, que por lo tanto pasaremos a estudiar seguidamente.

IV.2.- AMPLIFICADORES DIFERENCIALES:


                                                            107
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

         Analizaremos la configuración circuital más sencilla, aunque no práctica, correspondiente a un amplificador
diferencial bipolar, tal como se muestra en la figura IV.1.

         El circuito presentado, un tanto elemental y teórico, no incluye al circuito de polarización comúnmente llamado
Fuente de Corriente ya que estas serán motivo de un estudio particular y por ahora la representamos mediante un circuito
equivalente de Norton: es decir un generador de corriente ICQ3 en paralelo con su respectiva resistencia interna Ro3, circuito
que sin mayor análisis puede asociarse con la salida de un tercer transistor.

          Asimismo, para este estudio asumiremos que existe una exacta simetría entre las dos ramas del amplificador
diferencial, sobre todo en lo que respecta a los transistores y a las resistencias del circuito de base de los mismos. Si bien en
esta oportunidad supondremos también que ambas resistencias de colector son igualmente coincidentes, veremos más
adelante que este aspecto de la simetría no es en realidad muy necesario y de hecho muchos circuitos prácticos no lo
respetan.




IV.3.1.- Estudio del Comportamiento Estático:

          Al iniciar el estudio comenzaremos por determinar las condiciones estáticas de funcionamiento de los transistores
T1 y T2 . En tal sentido, dadas las condiciones de simetría impuestas para las mallas de entrada de ambos transistores y la
identidad en las características base-emisor de los mismos, la corriente ICQ3 se dividirá en dos partes exactamente iguales,
una para cada una de las ramas diferenciales. Dicho lo cual puede aceptarse que:

                                                                          ICQ3
                                                          ICQ1 = ICQ2 = ---------     (IV.1.)
                                                                            2

         Si bien lo que sigue resulta dependiente de los valores que adopten los componentes RB1 = RB2 , ocurre
regularmente que las pequeñas caídas que producen las corrientes de base de ambos transistores resultan despreciables,
sobre todo si las ganancias estáticas de corriente de los mismos es apreciable, tal es así que en la totalidad de los casos
pueden despreciarse frente a la tensión base-emisor de umbral de los transistores (VBEu), de modo que con muy pequeña
cuota de error puede afirmarse que planteando las ecuaciones de ambas mallas equivalentes estáticas (v1 = v2 = 0) de
entrada:
                                               VET1 = VET2 = -VBEu1-2 = -0,6 ó -0,7 V         (IV.2.)



                                                              108
                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

            Por otra parte, si planteáramos las ecuaciones de las mallas equivalentes estáticas de salida de ambos transistores
se tiene:
                                                             VCT1-2 = VCC - ICQ1-2 . RC1-2

y dado que:
                                                             VCEQ1-2 = VCT1-2C - VET1-2

teniendo en cuenta la (IV.2.):
                                                 VCEQ1-2 = VCC + 0,6 (V) - ICQ1-2 . RC1-2         (IV.3.)

quedando claro que tanto los valores absolutos como las condiciones de estabilización de dichas componentes de reposo
resultan dependientes de las características del circuito de la Fuente de Corriente que proporciona ICQ3 .

          Puede observarse asimismo que si las resistencias del circuito de colector de ambas ramas diferenciales no fueran
idénticas como se ha planteado, lo único que ocurriría es que los transistores, trabajando ambos a la misma corriente de
polarización, se hallarían sometidos a diferentes tensiones colector-emisor de reposo (VCEQ1 diferente a VCEQ2 ), lo cual,
dentro de límites aceptables, no introduciría diferencias apreciables en el comportamiento dinámico de ambos transistores,
ya que como se vio dichos parámetros dinámicos no son fuertemente dependientes de dicha tensión de reposo VCEQ, por lo
menos no como lo son respecto de la corriente ICQ.

IV.3.2.- Análisis del Comportamiento Dinámico:

          Con la finalidad de encarar el estudio del funcionamiento del circuito frente a señales de bajo nivel, en este caso
previamente haremos algunas definiciones que resultan imprescindibles, entre otras razones, para permitir una
simplificación de la tarea, a la par de hacer uso de ciertos parámetros un tanto particulares que los propios fabricantes de
circuitos integrados utilizan para describir y valorizar el funcionamiento de sus productos.

         Llamaremos entonces TENSIÓN DE MODO DIFERENCIAL DE ENTRADA o simplemente Modo Diferencial
de Excitación o modo diferencial, a la diferencia entre las dos tensiones de excitación dispuestas en el circuito. Ello con
independencia de que ambas existan simultáneamente en una aplicación real o bien con independencia de su valor. En
consecuencia dadas las v1 y v2 por definición la tensión de excitación de modo diferencial vd es:

                                                                                 v1 + v2
                              vd = v1 - v2         (IV.4.)                  vc = -------------   (IV.5.)
                                                                                      2

         La expresión (IV.5.) representa otra definición, la correspondiente a la TENSIÓN DE MODO COMÚN DE
ENTRADA que como se ve puede interpretarse como el promedio entre las dos tensiones de entrada. Cabe aclarar al
respecto que puede encontrarse bibliografía en donde tales definiciones difieran respecto a lo precedentemente expresado y
que en este trabajo se optado por ellas para ajustarla a las especificaciones más comunes de los Manuales de los fabricantes
de componentes.

        En la figura IV.2. se lleva a cabo una interpretación gráfica de una situación dada y arbitraria en un instante de
tiempo determinado para ambas tensiones de excitación v1 y v2 y los modos recién definidos.

.        Como corolario de tal observación las tensiones de excitación originales de ambas bases pueden ser descriptas en
función de ambos modos ya definidos:
                                                          vd                          vd
                                             v2 = vc + ------        y    v1 = vc - ------      (IV.6.)
                                                           2                           2

          Volviendo a nuestro circuito amplificador diferencial digamos que en él se busca por sobre cualquier otra
característica, que:

                                                                   vo = K . vd

          Desafortunadamente ello es solo posible en un amplificador diferencial ideal, ya que en la práctica, en la salida de
dicho circuito se tendrá en general una tensión de salida formada por una parte proporcional a la tensión diferencial vd y
otra parte proporcional a la tensión de modo común vc, vale decir:

                                                                  vo = vod + voc

                                                                109
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


        Llamando Ganancia de Tensión de Modo Diferencial o simplemente Amplificación Diferencial                        (Avd) y
Ganancia de Tensión de Modo Común o bien Amplificación de Modo Común (Avc ), a la relaciones:

                                              vod                                          voc
                                      Avd = -------        (IV.7.)        y         Avc = -------         (IV.8.)
                                              vd                                            vc

la tensión de salida de la etapa diferencial puede expresarse según:
                                                                                                        vc / vd
                            vo = Avd . vd + Avc . vc            o bien:         vo = Avd . vd . ( 1 + ------------- )
                                                                                                      Avd / Avc

         Esta última expresión detalla lo dicho respecto a la conformación de la tensión de salida de la etapa y puede
observarse que tal como se adelantara, los resultados obtenidos a la salida del circuito amplificador difieren notoriamente
respecto de lo esperado, ya que además de la parte de vo dependiente de la señal diferencial de excitación vd (Avd . vd ) ,
se incluye un error (relativo) ε expresado por:
                                                                 vc / vd
                                                         ε = ---------------
                                                                Avd / Avc

y que para minimizarlo, cualquiera sea el tipo de excitación presente (vc / vd ) debe conseguirse que:

                                                               Avd >> Avc

      Para poder cuantificar esta característica del circuito, se define el parámetro llamado RELACION DE RECHAZO
DE MODO COMUN (C.M.R.R. = ρ ):
                                                                            Avd
                                                       C.M.R.R. = ρ = --------          (IV. 9)
                                                                            Avc

con lo cual la expresión de la tensión de salida de la etapa diferencial resulta:
                                                                                vc / vd
                                                     vo = Avd . vd . ( 1 + ------------- )          (IV.10.)
                                                                                  ρ

         En dicha relación, el término dependiente de la C.M.R.R. expresa la característica real del circuito y su
valorización en la práctica permitirá determinar la medida en que el amplificador diferencial real (C.M.R.R. finito) se
aparta del circuito ideal para el cual C.M.R.R. resulta infinito.

         La realidad práctica si bien no permite en la actualidad obtener comportamientos diferenciales ideales, consigue
circuitos amplificadores diferenciales que presentan C.M.R.R. suficientemente elevadas como para poder tolerar
perfectamente los pequeños errores que subsisten.

          Es así que a la fecha resultan incontables las aplicaciones que se pueden encontrar en la utilización de los circuitos
amplificadores diferenciales, cuya característica dinámica de funcionamiento quedó representada por la ecuación (IV.10.)
precedente. Desde su desempeño como dispositivo de mezcla o comparación entre una señal de referencia y otra exterior en
cualquier sistema de control, pasando por el empleo como etapa separadora de una señal útil entre otras interferentes, hasta
llegar a convertirse en la etapa de entrada de cualquier Amplificador Operacional, como veremos más adelante en este
trabajo.

         Por ahora nos interesa encontrar cuales son las relaciones que vinculan a los parámetros dinámicos recién
definidos y las constantes de los componentes del circuito bajo estudio. Con ese objetivo y al imponer las condiciones de
funcionamiento de bajo nivel y bajas frecuencias, representamos a dicho circuito haciendo uso del modelo híbrido
simplificado para reemplazar a ambos transistores, resultando un circuito equivalente tal como el representado en la figura
IV.3.




                                                             110
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente




           A partir de este circuito, desdoblando las fuentes controladas Ic2 (hfe . Ib2 ) e Ic1 (hfe . Ib1 ) según procedimiento
ya estudiado con anterioridad, despreciando la parte de salida de T1 (ya que su colector no se carga para la señal), y
absorbiendo los generadores (tanto para T1 como para T2) del circuito de entrada por modificación de las corrientes de
malla y cambio de las impedancias correspondientes, es posible pasar a estudiar el circuito equivalente representado en la
figura IV.4. En este último además se reemplazaron los generadores de excitación de acuerdo a las definiciones de los dos
modos de excitación, se tuvo en cuenta que la resistencia de carga dinámica es Rd = RL // RC2 // ro y que la expresión
(II.45.) establece una relación entre los parámetros hib y hie .

          Obtenemos así un circuito en donde intervienen dos fuentes de excitación dinámicas ( vc y vd /2 ) por lo que para
estudiar su comportamiento total, dada la condición de linealidad impuesta, es posible aplicar el principio de superposición.
En tal sentido, en primer lugar analizamos su comportamiento frente a la acción de la señal de modo común (vc ), anulando
simultáneamente a la señal de modo diferencial (vd ) con lo que la parte de entrada del circuito resultante se reduce al
esquema representado en la figura IV.5.

         En dicho circuito las corrientes de ambas mallas, es decir las que hemos llamado Iec1 e Iec2 (corrientes de emisor
para el modo común de excitación) serán idénticas en magnitud y fase atento las condiciones de simetría de ambas mallas,
de modo que por la resistencia Ro3 se tendrá una corriente total que puede ser:

                                                          2 . Iec1 = 2 . Iec2




         Entonces nuevamente se podrá pasar a otro circuito equivalente, valido únicamente para la señal de modo común,
que solo represente la parte correspondiente al transistor al cual se halla conectada la carga (T2 ) pero sin dejar de
considerar la presencia y actividad del transistor restante. Esto se ha logrado en el circuito equivalente indicado en la figura
IV.6. en donde para tener en cuenta lo dicho en el último párrafo se ha duplicado la resistencia de la rama central del

                                                              111
                                      IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

circuito de la figura IV.5. (2 . Ro3 ) que permite mantener la caída de tensión en dicha rama cuando actúa un solo transistor.
Debe observarse asimismo que en el último circuito se ha agregado la parte de salida del transistor T2 , dado que
seguidamente procedemos a determinar la tensión de salida para el modo común (voc ).

                                                                                             vc
                            voc = - Iec2 . Rd            con         Iec2 = ----------------------------------------
                                                                            2 . Ro3 + hib1-2 +(RB1-2 / hfe1-2)

esta última expresión, dado los valores usuales que adoptan tanto Ro3 como los restantes dos términos del denominador,
puede aproximarse con error despreciable y entonces describir a la tensión de salida como:

            vc . Rd                                                                                - Rd
   voc = - -----------     (IV.11.)    y la ganancia de tensión de modo común:             Avc = -----------           (IV.11.)
            2 . Ro3                                                                              2 . Ro3

es decir que la ganancia de tensión de modo común, además de ser proporcional a la carga dinámica del transistor, resulta
inversamente proporcional a la resistencia de salida de la fuente de corriente de polarización.

         Volvamos ahora al circuito equivalente completo y pongamos en práctica el segundo paso del principio de
superposición, anulando ahora a la señal de modo común y estudiando el comportamiento del circuito frente a la señal de
excitación de modo diferencial. El circuito equivalente que representa esta condición se indica en la figura IV,7,

          En este circuito, dada la oposición de fase entre los generadores de tensión de excitación de modo diferencial, en
la entrada, por la rama central que contiene a Ro3 no se registra ninguna corriente por lo que en ella no se desarrolla
diferencia de potencial alguna debido a este modo, en razón de que el balance de ambas ramas es perfecto. Si en Ro3 no se
desarrolla diferencia de potencial diferencial, se puede realizar otro circuito equivalente al precedente pero de uno solo de
los transistores, nuevamente el T2 que es el que se halla cargado, pero otra vez sin dejar de considerar la presencia del
transistor restante. Ello se concreta en el circuito equivalente de la figura IV.8.




         Puede constatarse que en la figura IV.8. se ha tenido en cuenta la presencia del transistor T a través de la
consideración de que el nodo unión de emisores (E) se comporta como una "Tierra Virtual", derivado de que al no existir
caída en Ro3 dicho nodo se encuentra virtualmente conectado a masa para dicha señal diferencial. El estudio de las mallas
de entrada y de salida de dicho circuito equivalente dinámico nos permite escribir las siguientes ecuaciones:

                                                                                          vd
                            vod = - Ied2 . Rd            con         Ied2 = ---------------------------------
                                                                            2 . [ hib1-2 +(RB1-2 / hfe1-2)]

luego reemplazando Ied2 en vod se obtiene:


                                                               112
                                         IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

                    vd . Rd                                                                          - Rd
vod = - -----------------------------------        (IV.13.)        y así la ganancia           Avd = -----------------------------------
(IV.14.)
         2 . [ hib1-2 +(RB1-2 / hfe1-2)]                                                      2 . [ hib1-2 +(RB1-2 / hfe1-2)]

que también puede escribirse como:
                                                           - hfe1-2 . Rd
                                                  Avd = ------------------------        (IV.14'.)
                                                         2 . ( hie1-2 + RB1-2)

arrojando como resultado una ganancia igual a la mitad de la que le correspondería a una etapa emisor común con igual
carga.

         Continuando con la aplicación del principio de superposición, llevamos a cabo ahora el tercer paso, es decir que
hallamos el total de la tensión de señal a la salida sumando los productos de dicha componente para cada uno de los modos
de entrada que nos proporcionan las expresiones (IV.11.) y (IV.13.), vale decir:

                                                  vo = voc + vod

                                            - Rd                  - hfe1-2 . Rd
                              vo = vc . ------------ + vd . -------------------------          (IV.15.)
                                         2 . Ro3             2 . ( hie1-2 + RB1-2)

que resulta concordante con lo expresado por la ecuación (IV.10.) de modo que reemplazando en la definición de la
Relación de Rechazo de Modo Común se obtiene:

                                                                   Ro3
                                         C.M.R.R. = ρ = -----------------------------           (IV.16.)
                                                          hib1-2 + (RB1-2 /hfe1-2 )

          Algunas conclusiones pueden mencionarse al analizar los resultados obtenidos hasta aquí:

a) el apartamiento o error existente entre el comportamiento del amplificador diferencial real y el ideal ( ε ) no solo
depende
   de la relación de rechazo de modo común (C.M.R.R. = ρ) sino que igualmente es función de la relación entre los
   valores que asuman los modos diferencial y común de excitación (vc / vd ). Algunos ejemplos numéricos desarrollados
   más adelante nos ilustran al respecto.
b) es posible reducir dicho apartamiento, independientemente de la relación de los modos de excitación, haciendo al
    rechazo todo lo grande como sea posible (idealmente infinito), para lo cual resulta necesario polarizar a la configuración
   diferencial con fuentes de corriente de gran resistencia de salida (idealmente Ro3 infinito).

          Observemos algunos resultados numéricos. Supongamos en tal sentido los siguientes casos:

1º) v1 = 50 mV ; v2 = -50 mV. Para: a) ρ = 10 ; b) ρ = 100 ;                            c) ρ = 1000. Se pide determinar el error
   debido a la eventual presencia de modo común de excitación.

    Dado que vd = -100 mV y vc = 0 , independientemente de los valores de ρ el error es nulo, es decir:

                                                              εa = εb = εc = 0

    a la salida del amplificador diferencial solamente se obtendrá señal proporcional a la tensión de entrada de modo
    diferencial.

2º) v1 = 150 mV ; v2 = 50 mV. Para iguales valores de ρ de acuerdo a lo indicado en el punto anterior, se solicita
   también ahora determinar el error debido a la presencia de modo común de excitación.

   Nuevamente vd = -100 mV. mientras que ahora vc = 100 mV por lo que los errores serán, para cada relación de
   rechazo:

                                                  εa = 10 % - εb = 1 % - εc = 0,1 %

                                                                 113
                                       IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente

3º) v1 = 1050 mV ; v2 = 950 mV. y nuevamente para iguales valores de una vez mas se requiere determinar los errores
   en cada caso.

   En este caso se tiene vd = -100 mV y ahora la tensión de modo común de excitación resulta vc = 1000 mV. Los
   errores resultantes son:

                                                εa = 100 % - εb = 10 % - εc = 1 %

   Debiéndose notar que para disminuir estos errores por debajo del 0,1 % se deben conseguir relaciones de rechazo de 104
   o más.

         Estudiaremos ahora las Resistencias de Entrada y de Salida del Amplificador Diferencial. Para tal fin recordemos
uno de los primeros circuitos equivalentes que hemos realizado en la figura IV.3. A partir de dicho circuito y con la
finalidad de estudiar su transferencia, en los estudios realizados hasta aquí se procedió a uniformar la corriente de las
mallas de entrada a nivel de corriente de emisor ( Ie ).

         Pretendemos ahora estudiar la resistencia de entrada del circuito amplificador y dado que los puntos de excitación
los hemos definido en los terminales de base de los transistores, al intentar uniformar las corrientes en las dos mallas de
entrada lo haremos tomando como referencia a la corriente de base ( Ib ). Tal procedimiento lo pondremos en práctica para
cada uno de los dos tipos de señales de excitación.

         En primer lugar, para la señal diferencial, atento a la característica de TIERRA VIRTUAL del terminal de unión
de los emisores ( Nodo E ), la malla de entrada uniformada, solo para la corriente de base diferencial se representa en la
figura IV.9.

         A partir de allí, la resistencia de entrada Diferencial del amplificador resultará:

                                                          Rid = 2 . hie1-2        (IV.17.)




mientras que si consideramos a la resistencia interna de los generadores de excitación, la resistencia de entrada Diferencial
del sistema amplificador será:
                                                  Rids = 2 . ( hie1-2 + RB1-2 )    (IV.18.)

          Para la señal de modo común en cambio, el circuito equivalente de las mallas de entrada, uniformado a nivel de
corriente de base de modo común ( Ibc ) se representa en la figura IV.10. y entonces las resistencias de entrada de Modo
Común, tanto para el amplificador como para el sistema amplificador resultan ser:

         Ric = hie1-2 + 2 . hfe1-2 . Ro3      (IV.19.)        -      Rics = RB1-2 + hie1-2 + 2 . hfe1-2 . Ro3   (IV.20.)

                                                              114
                                        IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


IV.3.3.- Ejemplos de Amplificadores Diferenciales:

a) Polarización con elementos pasivos

          En este caso el circuito amplificador diferencial se encuentra polarizado mediante un resistor llamado RE que se
conecta entre la unión de los dos emisores y la fuente de alimentación, (en este caso de polaridad negativa al tratarse de
transistores del tipo NPN), tal como se indica en la figura IV.11.




          Dado dicho circuito, nos proponemos verificar el comportamiento del mismo, especificando particularmente la
excursión simétrica máxima potencial y la tensión de salida proporcional a la señal diferencial de entrada, así como el error
debido al eventual modo común de entrada frente a las siguientes dos condiciones de excitación: 1) v2 = 10 mV ;
v1 = -10 mV y 2) v2 = 110 mV ; v1 = 90 mV. Asimismo se solicita verificar cual sería la limitación que se presentaría
si se pretende disminuir el error antes determinado por debajo de un 0,3 % sin modificar el esquema de circuito. Finalmente
se solicitan las resistencias de entrada frente a los dos modos de excitación.

          Para el análisis estático, particularmente su malla de entrada puede ser estudiada mediante el circuito equivalente
presentado en la figura IV.12. Se debe constatar que el mismo solo representa la entrada de uno cualquiera de los dos
transistores y para tener en cuenta la presencia del restante se ha duplicado el valor de RE . Así, en dicho circuito
equivalente:
                                                             VEE - VBEu
                                                   ICQ = ------------------------
                                                          2 RE + (RB / hFE )
          Del Manual obtenemos que para una IC = 1 mA estos transistores integrados presentan un valor típico de hFE de
100, en consecuencia dado los valores de RB y de RE , al reemplazarlos en la expresión anterior nos queda:

                                                          10 - 0,6
                                                 ICQ = ----------------- = 0,47 mA
                                                            2 104
que es tanto válida para T1 como para T2 .

         Asimismo, a partir del estudio de las mallas de salida de ambos transistores se tiene que:

  VCEQ1-2 = VCT1-2 - VET1-2       en donde      VET1-2 = -VBE1-2 - IB1-2 . RB1-2 = - 0,6 - (0,47/85) . 300 . 10-3 = -0,6 V

                                                            115
                                      IV - Multietapas de Bajo Nivel: Amplificador Diferencial y Fuentes de Corriente


mientras que      VCT1 = VCC = +10 V            y     VCT2 = VCC - ICQ . RC2 = 10 - 0,47 . 10-3 . 2,2 . 103 = 9 V

en consecuencia: VCEQ1 = 10,7 V           y      VCEQ2 = 9,7 V

          Verificamos en consecuencia que ambos puntos de reposo son prácticamente iguales y así los consideraremos a
los efectos de obtener, a partir del Manual, los parámetros dinámicos de los transistores.

         La excursión simétrica máxima posible y que para este tipo de amplificador hemos definido como "potencial", ya
que como se verá más adelante la misma puede ser acotada por requerimientos de linealidad de la etapa, se obtiene
analizando la separación del punto de reposo recién hallado con las zonas alineales del corte y saturación. Así

         -por saturación   Vodmax    < ( VCEQ2 - VCE(sat) ) = 9,7 - 1 = 8,7 V

         -por corte        Vodmax    < I . R = 0,47 . 10-3 . (2,2 Kohm//2 Kohm) = 0,9 V

         -la menor de las dos constituye la excursión simétrica máxima: Vodmax = 0,9 V

         En las figuras IV.13. y IV.14. se han realizado una vez más, los circuitos equivalentes respectivamente para la
señal diferencial y para la señal de modo común. De dichos circuitos equivalentes se obtienen las expresiones de las
ganancias de tensión, tanto de señal diferencial como de señal de modo común que utilizaremos seguidamente para las
determinaciones numéricas. Previamente y a partir de las especificaciones del Manual obtenemos:

Para    IC == 0,5 mA y VCE = 3 V:          hie = 1,8 . 3,5 KOhm = 6,3 KOhm              y     hfe = 1 . 100 = 100       luego:

                                               -Rd                          -1900
                           Avd = ----------------------------------- = ---------------------- = - 14,4
                                 2 . [ hib1-2 +(RB1-2 / hfe1-2)]        2 . ( 63 + 3 )


                                               -Rd                               -1900
                           Avc = ----------------------------------------- = ---------------------- = - 0,0947
                                  2 . RE + hib1-2 +(RB1-2 / hfe1-2)          20 . 103 + 66

         Entonces la relación de rechazo de modo común resulta:

                                                      RE                       104
                            C.M.R.R. = ρ = ----------------------------- = --------------- = 151,5
                                             hib1-2 + (RB1-2 /hfe1-2 )        63 + 3

En consecuencia , dado que para el caso 1) vd = 20 mV         y   vc = 0 ; y para el caso 2) vd = 20 mV          y   vc = 100 mV
y teniendo en cuenta que:

                                              vc / vd
                      vo = Avd . vd . ( 1 + ------------- )       para cada caso se tendrá:
                                                 ρ




                                                               116
