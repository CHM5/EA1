                              Universidad Nacional de Rosario
                   Facultad de Ciencias Exactas, Ingeniería y Agrimensura
                              Escuela de Ingeniería Electrónica
                                Departamento de Electrónica


                            ELECTRÓNICA III




               RECTIFICACIÓN
                                 Federico Miyara




                                     AÑO 2002
                                          B05.02



Riobamba 245 bis                                               http://www.fceia.unr.edu.ar/enica3
2000 Rosario                                                                 TEL 0341 4808543
Argentina                                                                    FAX 0341 4802654
Código interno de publicación: B05.02
Publicado en Internet
http://www.fceia.unr.edu.ar/enica3/rectif.pdf
Rosario, Argentina
Año 2002
         5. Rectificación

       Tanto la generación como la transmisión y conversión de energía eléctrica se
realizan de una manera más simple y eficiente en corriente alterna. En efecto, la
generación de corriente alterna no requiere contactos móviles (colectores, escobillas)
susceptibles de causar pérdidas energéticas y de sufrir desgastes. Asimismo, debido a la
resistencia de los conductores que forman una línea de transmisión, es conveniente que
la corriente sea lo menor posible, lo cual requiere, para una potencia dada, aumentar la
tensión. Es sabido que los transformadores de corriente alterna permiten llevar a cabo
esta conversión con alto rendimiento (bajas pérdidas energéticas). Luego, con un
transformador en destino es posible reducir nuevamente la tensión a valores aceptables.
       Sin embargo, dejando de lado los motores y los sistemas de iluminación, la gran
mayoría de los equipos con alimentación eléctrica funcionan con corriente continua. Se
plantea entonces la necesidad de convertir la corriente alterna en continua, lo cual se
logra por medio de la rectificación.


         5.1. Circuitos rectificadores ideales con carga resistiva

      La rectificación se lleva a cabo por medio de uno o más diodos. Como es sabido,
estos dispositivos idealmente permiten el paso de la corriente en un sentido y lo
bloquean en el otro. Existen varios tipos de configuraciones rectificadoras elementales,
que analizaremos a continuación.


         5.1.1. Rectificadores de media onda

      En la figura 1 se representa esquemáticamente un rectificador de media onda en el
cual un diodo se interpone entre la fuente y la carga. Cuando la tensión vS de la fuente
es positiva, el sentido de la corriente es favorable y se produce la circulación, por lo



                                      +                     +
                                 vS                 RL          vL
                                                            -


                        Figura 1. Un sencillo rectificador de media onda.



cual suponiendo el diodo ideal (y por lo tanto sin caída de tensión), será vL = vS.
Cuando, en cambio, vS < 0, el diodo no conduce y entonces vL = 0. Esto se ilustra en la
figura 2 para una típica señal senoidal. Se ha indicado tanto la tensión en la carga como
la corriente que circula por ella y por la fuente (la tensión y las corrientes en este caso
difieren únicamente en un factor de escala). Invirtiendo el diodo se logra una tensión
negativa.

B05.02                                                                                   1
Electrónica III                                                                                      Rectificación



              vS



                                                                                                       t



         vL , i L , i S



                                                                                                       t

                    Figura 2. Entrada y salida del rectificador de media onda de la figura 1.



      Es interesante destacar que la tensión en la carga es unidireccional (positiva) pero
no continua (constante). Esta forma de onda no es la deseable para alimentar
dispositivos electrónicos, que generalmente requieren una alimentación constante. Este
problema se solucionará más adelante con el empleo de filtros.


       5.1.2. Rectificadores de onda completa tipo puente

      El circuito rectificador de media onda tiene como ventaja su sencillez, pero
adolece de dos defectos: 1) no permite utilizar toda la energía disponible, ya que los
semiciclos negativos son desaprovechados; 2) en el caso típico en el que la fuente es el
secundario de un transformador tiende a producirse una magnetización del núcleo
debido a que el campo magnético es unidireccional. Esta magnetización se traduce en
que la saturación magnética se alcanza con valores menores de corriente, produciéndose
deformaciones en la onda.
      Estos inconvenientes se resuelven con los rectificadores de onda completa. El
primer ejemplo es el rectificador tipo puente, ilustrado en la figura 3.



                                                   D3              D1
                               +                                                          +
                          vS                                                         RL         vL
                                                                                          −

                                                   D2               D4



                                   Figura 3. Rectificador de onda completa tipo puente.



      Cuando vS > 0, los diodos D1 y D2 están polarizados en forma directa y por lo
tanto conducen, en tanto que D3 y D4 no conducen. Despreciando las caídas en los

2                                                                                                           B05.02
Federico Miyara                                                                                       Año 2002


diodos por ser éstos ideales, resulta vL = vS > 0. Cuando la fase de la entrada se invierte,
pasando a ser vS < 0, serán D3 y D4 quienes estarán en condiciones de conducir, en tanto
que D1 y D2 se cortarán. El resultado es que la fuente se encuentra ahora aplicada a la
carga en forma opuesta, de manera que vL = −vS > 0. Las formas de onda de la entrada y
la salida se muestran en la figura 4.


           vS , i S



                                                                                                  t



           vL , i L



                                                                                                  t

                  Figura 4. Entrada y salida del rectificador de onda completa de la figura 3.



      Puede verificarse que ahora se aprovecha la totalidad de la onda de entrada, y,
además, la corriente por la fuente ya no es unidireccional como la que circula por la
carga, evitando la magnetización del núcleo del transformador.


         5.1.3. Rectificadores de onda completa con punto medio

      Un inconveniente de los rectificadores tipo puente es que no existe una referencia
común de tensión (masa circuital) entre la fuente y la carga, resultando ambas flotantes
entre sí. Una manera de resolver esto es utilizar dos fuentes en contrafase en lugar de
una sola, y colocar en cada una de ellas un rectificador de media onda. Las fuentes en
contrafase se logran con un transformador cuyo secundario está dividido en dos
mitades, tomándose el punto medio como masa común, como se muestra en la figura 5.


                                                       D1

                                             +
                      +                                                                  +
                                                 vS
                                             −
             vi                                                                  RL          vL
                                             +
                                                 vS                                      −
                      −
                                             −

                                                       D2

                          Figura 5. Un rectificador de onda completa con punto medio.


B05.02                                                                                                      3
Electrónica III                                                                                           Rectificación



      Cuando vS > 0, el diodo D1 conduce y D2 no, por lo tanto la tensión vS se aplica
directamente a la carga a través de D1 y vL = vS > 0. Cuando vS < 0, conduce D2, por lo
cual se aplica −vS a la carga, resultando vL = −vS > 0.
      En este caso, por cada mitad del arrollamiento secundario circula corriente sólo en
una mitad del ciclo, pero lo hace en sentidos opuestos, y como ambos arrollamientos
rodean a un mismo núcleo y son simétricos, el núcleo recibe un campo magnético
alternativo que no produce magnetización neta permanente.
      El punto medio del secundario puede utilizarse como masa circuital común entre
el secundario y la carga.


       5.1.4. Ripple (rizado) y factor de ripple

      Si bien el objetivo último de un rectificador es obtener una tensión continua, es
inevitable que superpuesta a ésta aparezcan componentes armónicos. Se define el ripple
o rizado como la suma de estos componentes:

                                      v(t) = Vmed + vripple(t).                                                    (1)

      Para cuantificar el ripple se introduce el factor de ripple, definido como el
cociente entre el valor eficaz del ripple y el valor medio de la señal, expresado
normalmente en forma porcentual:

                                                            Vripple rms
                                            FR =                          ,                                        (2)
                                                              Vmed

donde
                                                             1 T
                                        Vmed            =
                                                             T 0∫
                                                                v(t ) dt                                           (3)

y
                                      1 T
               Vripple rms    =
                                        ∫
                                      T 0
                                          (v(t ) − Vmed )2 dt                 =       Vrms 2 − Vmed 2 .            (4)


En el caso de la rectificación de media onda se tiene:

                      1 T /2                                 Vp                                   Vp
        Vmed      =
                        ∫
                      T 0
                             V p sen ω t dt             =
                                                             ωT
                                                                    (cos 0        −   cos π ) =
                                                                                                    π
                                                                                                                   (5)


                                            1 T /2 2                                      Vp
                         Vrms     =
                                            T 0 ∫ Vp sen 2 ω t dt                     =
                                                                                          2
                                                                                                                   (6)


Entonces:
                                                2
                                            π
                             FR =                   −       1 = 1,21 = 121%                                        (7)
                                            4

4                                                                                                                B05.02
Federico Miyara                                                                     Año 2002


      Este factor de ripple es muy alto, ya que implica que hay más energía (no
aprovechable) en los armónicos que en la componente de continua.
      En el caso de un rectificador de onda completa los mismos cálculos arrojan los
valores siguientes:

                                                         2
                                            Vmed    =        Vp                          (8)
                                                         π

                                                         Vp
                                            Vrms    =                                    (9)
                                                             2

                                        2
                                    π
                      FR =                   −     1 =       0,483 =       48,3%        (10)
                                     8

    En este caso los armónicos contienen un 23% de la energía correspondiente a la
componente continua.


         5.2. Circuitos rectificadores ideales con filtros de salida

      Como se ha señalado anteriormente, los rectificadores ideales producen formas de
onda unidireccionales pero de ninguna manera constantes, como sería deseable para su
uso como fuente de alimentación. Dado que el problema es equivalente al de eliminar
las componentes frecuenciales diferentes de la continua, la solución consiste en utilizar
un filtro pasabajos cuya frecuencia de corte esté suficientemente por debajo de la
frecuencia de la onda rectificada (igual a fS para un rectificador de media onda y a 2fS
para uno de onda completa).
      Dicho filtro puede implementarse mediante capacitores o inductores, tal como se
analizará en las secciones que siguen.


         5.2.1. Rectificador de media onda con filtro capacitivo

     En la figura 6 se ilustra el circuito de un rectificador de media onda con filtro
capacitivo.



                               +                                       +
                          vS                        C             RL       vL
                                                                       -



                   Figura 6. Un rectificador de media onda con filtro capacitivo.



      El capacitor y la resistencia configuran un filtro pasabajos. Sin embargo, debe
tenerse en cuenta que debido a la no linealidad del circuito que lo precede, el filtro no se

B05.02                                                                                    5
Electrónica III                                                                            Rectificación


limita a mantener el valor de continua (valor medio) de la onda rectificada y rechazar
los armónicos.
       Con referencia a la figura 7, supongamos que inicialmente el capacitor está
descargado. Mientras vS crece hacia valores positivos, el diodo se polarizará en forma
directa y por lo tanto conducirá. Dado que la resistencia de la fuente y la resistencia
dinámica del diodo se han considerado idealmente nulas, la tensión de salida (igual a la
caída en el paralelo RL//C) seguirá a la de la entrada. Este proceso continuará hasta el
momento t1 en que la tensión de entrada disminuya más rápidamente que la descarga de
C a través de RL, ya que en ese caso el diodo pasará a estar polarizado inversamente y
dejará de conducir. A partir de ese momento la tensión de salida se desvincula de la de
la entrada, siguiendo la evolución exponencial de la descarga del capacitor a través de la
resistencia de carga. Mientras tanto, la entrada continuará con su variación senoidal, se
hará negativa y luego volverá a ser positiva. En un instante t2 la caída exponencial de la
salida se cruzará con el ascenso senoidal de la entrada, y a partir de entonces el diodo
volverá a conducir, repitiéndose el proceso anterior. Obsérvese que el diodo conduce
sólo durante una fracción del período, por lo cual tanto su corriente de pico Ip como su
corriente eficaz Irms pueden llegar a ser varias veces superiores a la corriente media, Imed.
lo cual en general implica sobredimensionar los diodos.


            vS



                                                                                             t




          vL , i L

                            τ = RLC


                                                                                             t
                     t1                     t2      t3                     t4
                           vS


            iS




                                                                                             t
                     t1                     t2      t3                     t4
                           vS



              Figura 7. Entrada y salida del rectificador de media onda con filtro de la
              figura 6.


6                                                                                                 B05.02
Federico Miyara                                                                                 Año 2002


      Puede sorprender el hecho de que la corriente eficaz por el diodo sea mayor que la
corriente eficaz por la carga (que para un rectificador con bajo ripple es
aproximadamente igual a la corriente media). Esto se debe a que la fuente no está
cargada siempre con la misma resistencia, a diferencia del rectificador completo
incluido el capacitor, que está cargado con RL. Por eso, a pesar de que la fuente entrega
a través del diodo la misma potencia media que termina recibiendo la resistencia de
carga, su corriente eficaz es mayor.
      En el análisis del funcionamiento de este rectificador con filtro no nos detuvimos
en la influencia de la constante de tiempo τ = RLC, cuestión que trataremos ahora.
Evidentemente, cuanto mayor sea τ, más lenta será la caída durante el intervalo de corte
del diodo, lo cual significa que el valor alcanzado en el instante t2 será más alto,
aproximándose, para τ >> T, al valor de pico Vp. Esta situación se ilustra en la figura 8.


          vL
                  Vp
                              τ bajo


                                                                                            t
                    t1                     t2        t3                    t4
                         vS


          vL
                  Vp
                              τ medio



                                                                                            t
                  t1’                           t2’ t3’                         t4’
                         vS


          vL
                  Vp            τ alto




                                                                                            t
                  t1”                            t2” t3”                              t4”
                         vS




            Figura 8. Forma de onda en la carga para tres valores de la constante de
            tiempo τ = RLC. Conforme τ va aumentando, la tensión media en la carga se
            aproxima a Vp, el ripple disminuye y el intervalo de conducción del diodo se
            reduce.



      Lo anterior tiene varias consecuencias. En primer lugar, el ripple disminuye y la
tensión media en la carga se aproxima a la tensión de pico. En segundo lugar, tanto t1
como t2 se aproximan a los instantes donde hay picos, lo cual reduce el tiempo de
conducción del diodo e incrementa su corriente eficaz y su corriente de pico, lo cual
exige cuidado en el dimensionamiento del diodo para evitar su destrucción térmica. Por
B05.02                                                                                                7
Electrónica III                                                                        Rectificación


último, permite aproximar la caída por un segmento de recta, lo cual facilita el
tratamiento analítico simplificado.


       5.2.2. Cálculo aproximado del factor de ripple

      El cálculo exacto del factor de ripple no tiene solución explícita, ya que para
determinarlo haría falta conocer t3 y t4, lo cual implica resolver las siguientes ecuaciones
trascendentes:

                                 tg ω t1       =   ω (t1          +     τ),                    (11)

                               sen ω t 2       =       e t 2 / τ sen ω t1 ,                    (12)

                                       t3 = t1 + T.                                            (13)

Si bien estas ecuaciones se resuelven numéricamente, es preferible contar con fórmulas
cerradas que permitan resolver problemas inversos de diseño. Para el caso típico en que
τ >> T, la caída exponencial puede aproximarse por una recta. Una aproximación
bastante fina consiste en reemplazar la zona de los picos de la senoide por arcos de
parábola que permite resolver las intersecciones mediante ecuaciones de segundo grado.
Para ello se plantea una recta y(t) que tenga en el instante incógnita t1 igual valor y
pendiente que la senoide, cumpliendo a su vez la pendiente con la condición

                                                             y (t1 )
                                     y ' (t1 ) =         −              ,                      (14)
                                                                  τ

correspondiente a la pendiente inicial de una exponencial con constante de tiempo τ. El
valor aproximado de t1 reemplazando la zona del primer pico por una parábola es

                                           T                     1 T
                                t1    ≅       1 +                       .                    (15)
                                           4                 π
                                                                      2 τ
                                                                         

Este valor es apenas ligeramente mayor que T/4, ya que T << τ. Por ejemplo, para un
valor típico τ = 200T, el error es de un 0,013% del periodo T, por eso en general puede
tomarse como aproximación bastante buena

                                                          T
                                           t1      ≅        .                                  (15)
                                                          4

Esto significa que la recta arranca exactamente en el primer pico de la senoide, es decir:

                                                            1               T 
                           v(t ) = V p  1 −                 t       −                     (16)
                                                            τ               4  

Con la recta así obtenida se calcula la intersección con la parábola que aproxima el
siguiente pico, resultando

8                                                                                             B05.02
Federico Miyara                                                                                                                          Año 2002



                                                           5T                 T          T
                                         t2           ≅            −                             ,                                           (17)
                                                            4                     2π     τ

valor algo menor que el instante correspondiente al segundo pico, 5T/4. En este caso
conviene conservar el desplazamiento ya que para el ejemplo anterior es del orden de
1,6% del periodo. Finalmente, t3 se obtiene de la ecuación 13, que es exacta:

                                                            5T                    T T
                                             t3       ≅                +                     ,                                               (18)
                                                             4                4π 2 τ

Con estos valores puede aproximarse el valor medio así:

                          V p  t2                       1                T                                5T / 4     
           Vmed       ≅       
                                ∫      1 −
                           T  T / 4 
                                                           t
                                                          τ
                                                                   −            dt
                                                                            4  
                                                                                                 +
                                                                                                          ∫    sen ω t dt  .
                                                                                                              t2
                                                                                                                          
                                                                                                                          
                                                                                                                                             (19)


Resulta, conservando los términos hasta el de orden (T / τ)2,

                                       T                  2T 
                                                                       3/ 2
                                                                                       1                        1   T  
                                                                                                                          2
         Vmed     ≅   V p 1    −             +                                 +                −                       .           (20)
                                       2τ                3π  τ                       4                     2π 2   τ  
                          

Para calcular el valor eficaz del ripple se aplica la ecuación 4, para lo cual obtenemos
primero el valor eficaz de vL(t), es decir:


                      V p  t 2                 1               T 
                                                                              2                          5T / 4                  
                                                                                                                  sen 2 ω t dt  .
                            ∫                                                                        ∫t
           2
    Vrms        ≅                 1 −             t          −       dt              +                                                   (21)
                       T  T / 4                τ               4                                                          
                                                                                                         2                      

Efectuando el cálculo y reteniendo los términos hasta el de orden (T / τ)2, se obtiene

                                       T                 2 2T 
                                                                           3/ 2
                                                                                         1                       1   T  
                                                                                                                           2
     Vrms   2
                  ≅   V p2 1       −             +                              +                −                          .       (22)
                                        τ                 3π  τ                        3                    2π 2   τ  
                           

Entonces, aplicando la ecuación 4 y despreciando en todo momento los términos
superiores a (T / τ)2, resulta:

                                                                              Vp T
                                             Vripple rms           =                     .                                                   (23)
                                                                                  12 τ

Para el cálculo de Vmed la expresión 20 puede simplificarse despreciando los términos
superiores (lo cual no puede hacerse para el cálculo de Vripple rms debido a que
corresponde a una ecuación en la cual se restan términos muy similares). Entonces



B05.02                                                                                                                                         9
Electrónica III                                                                            Rectificación


                                                                      T 
                                          Vmed    ≅    V p 1 −           ,                       (24)
                                                                      2τ 

de donde
                                                       1          T
                                      FR% =                           100% .                       (25)
                                                           3 2τ − T

Cabe insistir en que estas expresiones aproximadas son válidas para el caso habitual en
que τ >> T.

     NOTA: Una manera más simple de obtener lo mismo es reemplazar el arco de
parábola entre t2 y t3 por un arco de recta, como se muestra en la figura 9. La mayor


            vL      Vp
                                      τ




                                                                                             t
                    t1                                t2     t3                       t4
                            vS




              Figura 9. Aproximación segmento-lineal para el cálculo simplificado del
              ripple. En este caso los valores tk son irrelevantes.



simplicidad se logra porque en este caso los valores de t1, t2 y t3 son irrelevantes, ya que
el valor medio y el valor eficaz de una onda triangular no dependen del ciclo de trabajo.
Este enfoque permite un cálculo rápido, pero al no proporcionar información sobre t2 no
permite evaluar la corriente por el diodo.


       5.2.3. Determinación de la corriente por el diodo

     Una vez determinados los puntos característicos de la forma de onda es posible
determinar la corriente que circula por el diodo. Para ello tengamos en cuenta que si el
diodo es ideal, la tensión de entrada, es decir

                                               vS(t) = Vp sen ωt,                                  (26)

quedará aplicada directamente al paralelo RLC mientras el diodo conduce, es decir entre
t2 y t3. Por consiguiente,

                                          Vp
                         i S (t ) =              1 + ω 2 C 2 RL 2 sen (ω t     +   ϕ ),            (27)
                                           RL

10                                                                                                B05.02
Federico Miyara                                                                                  Año 2002



donde ϕ es el ángulo de fase de la impedancia ωCRL, es decir:

                                              ϕ   = arctg ωCRL.                                       (28)

En el caso que estamos analizando, RLC >> T, por lo cual ωCRL >> 1, de donde puede
eliminarse el término 1 dentro de la raíz, y puede aproximarse el ángulo por π/2.1
Entonces:

                                         iS(t) ≅ Vp ωC cos ω t.                                       (29)

En otras palabras, durante ese tiempo la corriente por el capacitor predomina
ampliamente por sobre la corriente de carga, lo cual es lógico, ya que el capacitor es
muy grande y para variar su tensión se requiere mucha corriente. En estas condiciones,
el valor de pico se da en t2 y vale:

                                                                             2T
                                     I S, p       ≅       V p ω C sen              ,                  (30)
                                                                             τ

o bien, aproximando el seno linealmente y teniendo en cuenta que Imed ≅ Vp/RL,

                                                                            2τ
                                       I S, p         ≅    I med 2π            .                      (31)
                                                                            T

Análogamente,
                                                                        π       8τ
                                    I S , rms     ≅        I med 2          4      .                  (32)
                                                                        3       T

Estas fórmulas habitualmente dan valores bastante más altos que los que se verifican en
la práctica, debido a que por la idealidad supuesta inicialmente no se ha tenido en cuenta
la resistencia conjunta de la fuente y de los diodos, RS. Aun con valores moderados de
esta resistencia la reducción de la corriente de pico y de la corriente eficaz por el diodo
es bastante considerable. El estudio analítico es bastante tedioso y se omitirá, ya que en
la práctica del diseño se utilizan las curvas de Schade, que tienen en cuenta la presencia
de RS. Estas curvas se estudiarán más adelante.


         5.2.4. Rectificador de onda completa con filtro capacitivo

     En la figura 10 se ilustra el circuito de un rectificador de onda completa con filtro
capacitivo.

1
    Debe observarse que estamos utilizando una solución por medio de la transformada de Laplace, que
    estrictamente sería aplicable a un régimen permanente. En este caso el régimen no es permanente, ya
    que el sistema es lineal a intervalos, por lo que corresponde analizar cada intervalo como un nuevo
    régimen transitorio. Sin embargo, en este caso particular la solución completa en el tramo entre t2 y t3
    coincide con la solución permanente que se obtendría si a partir de ese momento se reemplazara en
    forma definitiva el diodo por un conductor. Esto se debe a que la fuente es ideal y su régimen, que es
    permanente, se transfiere directamente a la carga.

B05.02                                                                                                   11
Electrónica III                                                                                        Rectificación



                                                            D1

                                                   +
                  +                                                                           +
                                                       vS
                                                   −
            vi                                                              C      RL             vL
                                                   +
                                                       vS                                     −
                     −
                                                   −

                                                            D2

                         Figura 10. Un rectificador de onda completa con filtro capacitivo.



      El funcionamiento de este circuito, ilustrado en la figura 11, es enteramente
similar al de media onda, con la única diferencia de que la caída exponencial (o su
aproximación lineal) se encuentra con el pico negativo rectificado, en lugar de con el
siguiente pico positivo.


            vS



                                                                                                         t




          vL , i L
                                τ = RLC



                                                                                                         t
                           t1           t2    t3
                                   vS


            iS




                                                                                                         t
                           t1        t2      t3
                                   vS


              Figura 11. Entrada y salida del rectificador de onda completa con filtro de la
              figura 10.

12                                                                                                            B05.02
Federico Miyara                                                                  Año 2002


      Todas las conclusiones correspondientes al rectificador de media onda con filtro
son cualitativamente aplicables a este caso, cambiando sólo las fórmulas. Puede
observarse por simple inspección que para una misma constante de tiempo (compárese
con la figura 7) el ripple disminuye y el valor medio aumenta. En este caso el valor de t1
responde a la misma fórmula 15

                                           T                     1 T
                                t1     ≅      1 +                     .             (33)
                                           4                  π
                                                                    2 τ
                                                                       

y para τ >> T también puede aproximarse por

                                                            T
                                           t1       ≅         ,                       (34)
                                                            4
en tanto que t2 está dado por

                                               3T               T     T
                                t2     ≅                −                  .          (35)
                                                4               2π     τ

El valor medio está más cerca del valor de pico y vale, para τ << T,

                                                                     T 
                                Vmed       ≅    V p 1 −                 ,           (36)
                                                                     4τ 

y el valor eficaz del ripple es, similarmente, la mitad del correspondiente al rectificador
de media onda:

                                                                Vp T
                                Vripple rms             ≅                  .          (37)
                                                             2 12 τ

Por último, el factor de ripple porcentual se calcula como

                                                1           T
                                FR% ≅                                100% .           (38)
                                                    3 4τ − T



         5.2.5. Doblador de tensión

      En la figura 12 se ilustra el circuito de un rectificador de media onda con filtro a
capacitor. Estos circuitos permiten obtener una tensión continua del orden del doble de
la tensión de pico de la onda senoidal de entrada. No hay una referencia común entre la
entrada y la salida, lo cual limita sus aplicaciones. En la actualidad se los ha
reemplazado por fuentes conmutadas, que transforman continua en continua de otro
valor de tensión (menor o mayor) con gran rendimiento, transformando primero la
continua en alterna (en general, onda cuadrada de frecuencia relativamente alta),
haciéndola pasar por un transformador con núcleo de ferretee, y luego rectificando y
regulando.

B05.02                                                                                  13
Electrónica III                                                                                       Rectificación


                                                      D1

                                                                    C1             +
                                                                            RL         vL
                               +                                    C2             -
                         vS
                                                      D1

                              Figura 12. Un doblador de tensión. Se toma C1 = C2.



            vS



                                                                                                        t




            vC1   τ = RLC/2          τ = R LC   τ = RLC/2




                                                                                                        t
                    t1         t2         t3            t4 t1’           t2’ t3’            t4’ t1”

                                     vS

            vC2



                    t1         t2
                                                                                                        t
                                          t3            t4 t1’           t2’ t3’            t4’ t1”
                              − vS


      vL = vC1 + vC2
                                                            ≅ 2Vp



                  ≅ Vp




                                                                                                        t
                    t1         t2         t3            t4 t1’           t2’ t3’            t4’ t1”

              Figura 13. Formas de onda correspondientes al doblador de tensión de la
              figura 12.


14                                                                                                           B05.02
Federico Miyara                                                                     Año 2002


      Para analizar funcionamiento del circuito doblador de tensión supongamos que
ambos capacitores son iguales (C1 = C2 = C ) y que inicialmente están descargados.
Cuando vS > 0 el diodo D1 conduce y el capacitor C1 empieza a cargarse. Debido a que
la fuente se ha supuesto ideal, la tensión en C1 es igual a vS, y dado que τ = RLC >> T,
durante un ciclo la tensión en C2 no puede cambiar demasiado y entonces prácticamente
toda la tensión vS cae directamente en RL. Una pequeña tensión cae no obstante en el
capacitor C2, que se descarga lentamente con una constante de tiempo RLC. Cuando vS
llega al pico, ambos diodos están cortados, y a partir de allí los capacitores pasan a estar
en serie, descargándose algo más rápidamente, con una constante de tiempo RLC/2.
Cuando la tensión en el capacitor C2 es superada por el valor de −vS, el diodo D2
conduce, forzando la tensión de C2 a −vS. Mientras dura el ascenso de −vS hacia el pico
positivo, C1 se descarga con constante de tiempo RLC. Cuando −vS alcanza el pico,
nuevamente dejan de conducir los dos diodos, y los capacitores se descargan ahora
nuevamente con constante de tiempo RLC/2.
      Debido a que por ley de Kirchhoff las tensiones de los capacitores se suman, se
observa que la tensión alcanzada es aproximadamente 2Vp, con las fluctuaciones
debidas al ripple.
      Al igual que en los casos anteriores, la corriente por cada diodo tiene un valor
bastante alto durante el breve tiempo en que conduce.


         5.2.6. Rectificadores con filtros inductivos

       También es posible realizar el filtrado por medio de inductores. En la figura 14 se
ilustra un rectificador de media onda con filtro inductivo.

                                         D            L        i

                            +                                          +
                       vS                                     RL           vL
                                                                       -


                   Figura 14. Un rectificador de media onda con filtro inductivo.



       La corriente por el inductor cumple con la condición de que no puede cambiar en
forma brusca. Inicialmente la corriente por el inductor es 0, por lo cual la tensión en la
resistencia de carga es 0. Al comenzar a hacerse positiva vS, el diodo D comienza a
conducir y la corriente por el inductor fluye a través de la resistencia, haciendo que la
tensión en la carga vL también suba. Sin embargo, lo hace con cierto retardo, dado que
al crecer la corriente por el inductor se establece una caída en éste proporcional a la
derivada de la corriente. Llamando i(t) a la corriente, la ecuación diferencial que se
cumple mientras el diodo conduce es:

                                    di
                                L        +   RL i = V p sen ω t .                       (39)
                                    dt

Esta ecuación tiene por solución

B05.02                                                                                   15
Electrónica III                                                                                         Rectificación



                                                                                           −
                                                                                                RL 
                                        Vp                                                      L ,
                                                                                                  t
                    i (t ) =                  sen (ω t − ϕ )              +      sen ϕ e                      (40)
                                     2   2 2                                                       
                                   RL + ω L                                                        

donde
                                                                  ωL
                                                ϕ     =   arctg        .                                        (41)
                                                                  RL

La expresión 40 se traslada a la tensión sobre la carga multiplicando simplemente por
RL. Dicha expresión vale entre t = 0 y t = t1, donde t1 es el instante en el que la corriente
vuelve a 0, lo cual sucede cuando
                                                                               RL
                                                                           −      t1
                                   sen (ω t1 − ϕ ) =         − sen ϕ e          L    .                          (42)

Esta ecuación es trascendente y por lo tanto no admite solución cerrada, pero puede
resolverse numéricamente. Más allá de t1, la corriente intentaría fluir en sentido inverso
por el diodo, por lo cual éste se corta. Dado que en ese momento el inductor tiene
corriente nula, no hay conflicto y a partir de ese momento la corriente y la tensión en la
carga se mantienen nulas hasta cumplirse el período T, como se ilustra en la figura 15.

            vS

                               Vp sen ωt

                                                                                                          t
                                                    T                                    2T



           vL , i



                                           τ = L/RL

                                                                                                          t
                                           t1       T                            t1+T 2T
                     Vp sen( ωt − ϕ )
                     |Z|

              Figura 15. Entrada y salida del rectificador de media onda con filtro
              inductivo de la figura 14. En este caso ωL = 5RL.



      Obsérvese que en el arranque de cada ciclo, como la tensión en el inductor no
cambia bruscamente, la derivada de su corriente (que es proporcional a la tensión)
tampoco, de allí que la pendiente inicial sea nula. La entrada al corte, en cambio, sí
supone un salto de tensión, ya que en ese momento la tensión de entrada es negativa y la
de salida nula.

16                                                                                                             B05.02
Federico Miyara                                                                                  Año 2002


       Al aumentar L de modo que sea ωL >> RL, el ángulo ϕ se aproxima a 90º y la
exponencial tiende a ser una recta levemente inclinada hacia abajo. Por esta razón, la
corriente se transforma prácticamente en una cosenoide negativa desplazada por sobre
el eje t. Dado que la tensión en la carga sigue la evolución de la corriente, vemos que en
ningún momento se obtiene una tensión ni siquiera aproximadamente constante.
Además, conforme la inductancia se hace mayor, la corriente media se va reduciendo,
por lo cual también disminuye la tensión en la carga. Este circuito es, por lo tanto,
inherentemente peor que el de filtrado capacitivo y por eso no se utiliza.
       En la figura 16 se representa la versión inductiva del rectificador de onda
completa.
                                                     D1                L       i
                                            +
                +                                                                       +
                                                vS
                                            −
           vi                                                                 RL            vL
                                            +
                                                vS                                      −
                −
                                            −

                                                     D2

                    Figura 16. Un rectificador de onda completa con filtro inductivo.



      Este circuito exhibe una diferencia esencial con respecto, al de media onda recién
estudiado, y es que la corriente por el inductor no se interrumpe nunca. En efecto, de no
aparecer el segundo semiciclo rectificado, la tensión en el inductor seguiría la misma
evolución de la tensión de entrada, internándose en la región negativa (como sucedía en
el rectificador de media onda). Esto es posible porque por la naturaleza reactiva del
inductor, puede tener tensión negativa y corriente positiva. Si ahora permitimos la
aparición del segundo semiciclo rectificado, el diodo D2 se encontrará con una tensión
que tiende a ser positiva en su ánodo (la de entrada rectificada) y negativa en su cátodo
(la del inductor), por lo tanto estará en condiciones de conducir, inyectando en el
inductor una corriente apropiada para mantener las condiciones de continuidad. En ese
momento, el diodo D1 dejará de conducir, pues su polarización se volverá inversa,
desvinculándose del inductor.
      En resumen, el inductor estará expuesto, ya sea por uno u otro diodo, a una fuente
de tensión ideal correspondiente a una senoide rectificada. El análisis puede proceder
ahora de acuerdo con la teoría de circuitos lineales, según el modelo indicado en la
figura 17.
                                               L      i
                                                                   +
                                        +
                                   vS                                  vL
                                                            RL
                                                                   −


            Figura 17. Modelo lineal del rectificador de onda completa con filtro
            inductivo.


B05.02                                                                                                17
Electrónica III                                                                                                           Rectificación


      Este circuito cumple una ecuación diferencial similar a la 39, sustituyendo sen ωt
por su valor absoluto:

                                            di
                                       L           +        R L i = V p sen ω t .                                                  (39)
                                            dt

El régimen permanente correspondiente a esta ecuación puede resolverse aplicando la
función transferencia

                                                            I (s)                              1
                                    H ( s) =                                 =                                                     (40)
                                                           Vs ( s )                   RL       +       Ls

al desarrollo de Fourier de sen ωt. Por ser una función par, sus armónicos son
cosenos:

                                                                                  ∞

                                   sen ω t         =        a0        +
                                                                                 ∑ an cos nω t ,                                   (40)
                                                                                 n= 0
donde

                                                           2 T /2                                  2
                                        a0         =
                                                           T 0∫
                                                              sen ω t dt                   =
                                                                                                   π
                                                                                                       ,                           (41)


                                                                             
                                                                                0                          n impar
                             4 T /2                                          
               an    =
                               ∫
                             T 0
                                sen ω t cos nω t dt                  =       
                                                                              4   1
                                                                                                                      .            (42)

                                                                             −                              n par
                                                                              π n −1
                                                                                  2


De la ecuación 41 se obtiene el valor medio

                                                                         2
                                                  Vmed         =             Vp .                                                  (43)
                                                                         π

Aplicando a cada armónico la función de transferencia (divisor de tensión LR) calculada
en jk w, se concluye que2

                                       ∞                                                                                   
                     2                                                                                                     
                                     ∑ 1 + (2kω L / R )2 4k 2 − 1 cos (2kω t
                                                                 1                             1
     vL    =    Vp           1 −   2                                                                                 − ϕ k ) ,    (44)
                     π                                                                                                    
                                      k =1                                      L                                          



                                                                          2kω L
                                              ϕ        =    arctg               .                                                  (45)
                                                                           RL


2
     Para representar sólo los números pares se sustituyó n = 2k.

18                                                                                                                                B05.02
Federico Miyara                                                                                       Año 2002



La amplitud de los armónicos disminuye rápidamente. Para ωL >> RL la relación entre
las amplitudes de los primeros armónicos es de 1 : 1/10 : 1/35 : 1/84, lo cual significa que la
forma de onda resultante es prácticamente senoidal. El factor de ripple se aproxima
entonces por
                                              RL
                                   FR ≅                                                   (46)
                                            3 2ω L

       En la figura 18 se ilustran las formas de onda en régimen permanente para
ω L = 5R. Se observa que la tensión en la carga oscila ligeramente alrededor de 2Vp/π.
Por otra parte, la corriente por los diodos es proporcional a dicha tensión, y por lo tanto
carece de los picos característicos de los filtros capacitivos, lo cual hace especialmente
útil esta opción en los casos de rectificadores de alta corriente.



               vS
                      Vp


                             Vp sen ωt




                                                                                                  t
                                                T                                2T




         |vS|, vL
                      Vp
                                                                                        |Vp sen ωt|
         2Vp
          π




                                                                                                  t
                                               T                               2T


                Figura 18. Entrada y salida del rectificador de media onda con filtro
                inductivo de la figura 16, según el modelo lineal de la figura 17. En este caso
                ω L = 5RL.




B05.02                                                                                                     19
Electrónica III                                                                                Rectificación


      También es posible combinar los filtros inductivos y capacitivos, lo cual permite
aprovechar los beneficios de ambos tipos de filtro. También permite independizar el
ripple de la carga, ya que el mismo dependerá del producto LC. Sin embargo, en general
no es necesario llegar a un filtrado tan sofisticado y no profundizaremos el análisis.


          5.3. Circuitos rectificadores reales con filtros de salida

       Analizaremos únicamente los rectificadores reales con filtros capacitivos. En el
caso ideal estudiado anteriormente, se supuso que la resistencia interna de la fuente y la
resistencia dinámica del diodo eran nulas. Una de las consecuencias era la presencia de
picos de corriente por los diodos inusitadamente grandes. En el caso real aparece al
menos una pequeña resistencia RS debida al arrollamiento del transformador, a los
conductores y a los diodos, como se indica en la figura 19.

                                                   RS

                         +                                                       +
                    vS                                          C        RL          vL
                                                                                 -



                                            D1          RS
                                  +
          +                                                                                      +
                                      vS
                                  −
     vi                                                                         C         RL         vL
                                  +
                                      vS                                                         −
          −
                                  −

                                            D2          RS

               Figura 19. Rectificadores reales de media onda y de onda completa con filtro
               a capacitor, en el que se ha tenido en cuenta la resistencia de la fuente RS.



      El estudio analítico de estos casos no es conceptualmente complejo pero es
tedioso, ya que exige resolver el régimen transitorio entre t2 y t3, que es complicado. A
los efectos prácticos del diseño puede obviarse ese cálculo recurriendo a una serie de
curvas publicadas por Schade en 1943 (Proc. I.R.E., pp. 342-346) que proporcionan
diversos parámetros de interés en función de ωCR L y RS/RL. En las figuras 20 a 24 se
muestran estos juegos de curvas.
      Las curvas de la figura 20 permiten obtener el capacitor requerido para
cumplimentar determinado factor de ripple dadas RL y RS. Si, por ejemplo, la resistencia
de carga es de 500 Ω y la de la fuente, 0,5 Ω, y se pretende obtener un factor de ripple
del 1% mediante un rectificador de onda completa, debemos entrar en la curva
correspondiente a RS /RL = 0,1%. Resulta ωCR L ≅ 80. Para una frecuencia de 50 Hz
resulta:

20                                                                                                    B05.02
Federico Miyara                                                                                      Año 2002



                                           80                  80
                             C       =           =                        =       509 µ F .                 (47)
                                          ω RL            2π ⋅ 50 ⋅ 500

El valor considerable de la capacidad se debe a que se requiere un factor de ripple muy
bajo con una carga bastante exigente. En situaciones como ésta a veces conviene diseñar
un rectificador con factor de ripple menos exigente e intercalar entre éste y la carga un
regulador de tensión electrónico.

                                                                                                    RS/RL [%]
      2000                                                                                              0,1
                                                                                                        1
                                                                                                        10
                                                                                                        30
      1000
                                                                                                        0,1
                                                                                                        1
                                                                                                        10
          500                                                                                           30



          200


          100


           50
  ω CRL




           20


           10


            5
                                     10
                              0,1


            2


            1


          0,5
            100      50             20      10        5             2         1        0,5    0,2     0,1

                                                     Vrms/Vmed [%]


                  Figura 20. Curvas de Schade para rectificadores de media onda (rojo),
                  dobladores de tensión (verde) y rectificadores de onda completa (azul). Se
                  indica el valor de ωCRL necesario en función del factor de ripple Vrms/Vmed
                  requerido. Se da una curva para cada valor porcentual del parámetro Rs/RL.


B05.02                                                                                                        21
Electrónica III                                                                                          Rectificación



      Las figuras 21 y 22 proporcionan, para rectificadores de media onda y de onda
completa respectivamente, el valor porcentual del valor medio en la carga referido al
valor de pico. Para el caso del ejemplo anterior utilizamos la figura 22. Para ωCRL = 80
y RS /RL = 0,1% resulta, interpolando, un porcentaje del 98%.


                    100                                                                                     0,05

                                                                                                            0,5
                     90                                                                                     1

                                                                                                            2

                     80                                                                                     4

                                                                                                            6
                     70                                                                                     8




                                                                                                                    RS / RL [%]
                                                                                                            10

                     60                                                                                     12,5
                                                                                                            15
     Vmed /Vp [%]




                                                                                                            20
                     50
                                                                                                            25
                                                                                                            30
                    40
                                                                                                            40
                                                                                                            50
                    30                                                                                      60
                                                                                                            70
                                                                                                            80
                                                                                                            100
                    20



                    10


                     0
                     0,1    0,2      0,5   1      2       5    10     20     50   100    200    500 1000
                                                              ω CRL


                           Figura 21. Curvas de Schade para rectificadores de media onda. Se indica el
                           valor porcentual de Vmed /Vp obtenido en función de ωCR L. Se da una curva
                           para cada valor porcentual del parámetro Rs/RL.




22                                                                                                                B05.02
Federico Miyara                                                                                          Año 2002



                 100                                                                                     0,05
                                                                                                         0,5
                                                                                                         1
                  90                                                                                     2

                                                                                                         4
                                                                                                         6
                  80
                                                                                                         8
                                                                                                         10
                                                                                                         12,5




                                                                                                                RS / RL [%]
                  70                                                                                     15
                                                                                                         20
                                                                                                         25
                  60
                                                                                                         30
  Vmed /Vp [%]




                                                                                                         35
                                                                                                         40
                  50
                                                                                                         50
                                                                                                         60
                                                                                                         70
                 40                                                                                      80
                                                                                                         90
                                                                                                         100
                 30



                 20



                 10


                  0
                   0,1     0,2     0,5    1      2       5    10     20      50   100    200    500 1000
                                                             ω CRL


                         Figura 22. Curvas de Schade para rectificadores de onda completa. Se indica
                         el valor porcentual de Vmed /Vp obtenido en función de ωCR L. Se da una curva
                         para cada valor porcentual del parámetro Rs/RL.



       La figura 23 da el cociente (porcentual) entre la corriente eficaz y la corriente
media por los diodos (que corresponde a la corriente por la carga) en función de ωCRL y
RS /nRL, donde n = 0,5, 1 ó 2 para dobladores de tensión, rectificadores de media onda y
rectificadores de onda completa respectivamente.
       Este porcentaje permite evaluar la corriente eficaz por los diodos que, a su vez,
coincide con la corriente eficaz por el secundario del transformador. Es útil para el
dimensionamiento del transformador.
       Si en el ejemplo anterior suponemos que la tensión de pico es de 24 V, entonces la
corriente media será 24/500 A = 48 mA. De la figura 23, con n = 2 resulta que


B05.02                                                                                                            23
Electrónica III                                                                                       Rectificación


                                                      ID rms /IL = 4,1
de donde
                                                  ID rms = 197 mA.

Debe notarse que en el caso de un elemento no lineal como el diodo (resistencia
dependiente de la corriente) la corriente eficaz no es representativa de la potencia por él
disipada. La potencia media en los diodos es proporcional, en cambio, a la corriente
media, ya que mientras el diodo conduce, su tensión es prácticamente constante e igual
a VD, y cuando no conduce, el valor de la tensión es irrelevante y puede asignársele un
valor igual a VD al solo efecto del cálculo, resultando

                                                   PD = VD ID med.                                                      (48)
En este ejemplo,
                                       PD = 24 mA × 0,7 V = 16,8 mW.


                         7



                         6
                                                                                                 0,02


                         5                                                                       0,05




                                                                                                         RS /nRL [%]
                                                                                                 0,1
        Irms/Imed [%]




                         4                                                                       0,2

                                                                                                 0,5

                         3                                                                       1
                                                                                                 2
                                                                                                 5
                                                                                                 10
                         2                                                                       30
                                                                                                 100


                         1



                         0
                             1   2        5      10      20      50      100   200     500    1000
                                                           n ωCRL

                        Figura 23. Curvas de Schade para el cociente entre la corriente eficaz y la
                        corriente media por cada diodo en función de ωCR L. El valor de n es 2 para
                        rectificadores de onda completa, 1 para rectificadores de media onda y 0,5
                        para dobladores de tensión. Se da una curva para cada valor porcentual del
                        parámetro Rs/RL.



    Finalmente, la figura 24 proporciona la corriente de pico repetitivo, en general
mucho más alta que la corriente eficaz. En el ejemplo anterior,

24                                                                                                                     B05.02
Federico Miyara                                                                                  Año 2002


                                                IDp /IL ≅ 22
de donde
                                               ID p = 1,06 A.

Esto implica la necesidad de sobredimensionar los diodos para admitir esta corriente,
que no debe ser confundida con la corriente eficaz, que es mayor que la media pero no
tan alta.

                                                   RS/nRL [%]




                                                                      0,05
                                                                             0,02
                                         100




                                               0,5
                                                               0,2
                                                               0,1
                                         30
                                               10
                                               5
                                               2
                                               1
             1000

                  500


                  200

                  100

                   50


                   20
         n ωCRL




                   10

                    5


                    2

                    1

                  0,5


                  0,2

                  0,1
                        1      2     3    4 5 6     8 10         20      30 40 50 60 80

                                                   Ip / Imed
                  Figura 24. Curvas de Schade para el cociente entre la corriente de pico y la
                  corriente media por cada diodo en función de ωCR L. El valor de n es 2 para
                  rectificadores de onda completa, 1 para rectificadores de media onda y 0,5
                  para dobladores de tensión. Se da una curva para cada valor porcentual del
                  parámetro Rs/RL.

      El uso de las curvas de Schade permite así una selección segura de los diversos
componentes. Sin embargo, sus resultados deben tomarse con precaución en el caso de
tensiones pequeñas, ya que no contemplan las caídas de tensión en los diodos.

B05.02                                                                                                25
Electrónica III                                                                              Rectificación




        5.4. Rectificadores con carga no resistiva

      Las fórmulas y gráficas anteriores suponen que la carga es una resistencia. Hay
algunos casos interesantes en los que la carga no es resistiva sino una combinación de
componentes. Un caso típico es el de los reguladores que utilizan un diodo zener para
estabilizar la tensión de salida (figura 25).

                                D                      RZ

                       +                                                         +
                  vS                    C                     DZ          RL         vL
                                                                                 -



               Figura 25. Un rectificador de media onda con filtro cargado con un diodo
               regulador.



      En este caso, la resistencia de carga a utilizar en las gráficas y fórmulas no es RL,
ya que está cortocircuitada por el zener, ni RZ, pues está conectada a un potencial
diferente de 0. Para determinar una resistencia equivalente apropiada hay que observar
que lo importante no es el valor de la resistencia sino la pendiente de descarga. En la
figura 26 se ilustra este fenómeno.

          vL

        Vp
        VZ

                                                                                                  t
                   t1                        t1 + τ                                  t1 + τeq

               Figura 26. Evolución de la descarga del capacitor a través de RZ suponiendo
               que VZ = 0 (abajo) y que VZ > 0 (arriba)



      Supondremos dos casos. En el primero la tensión del zener es 0; en el segundo es
VZ > 0. En ambos la resistencia es RZ. En el primer caso, similar a los que ya hemos
analizado, la descarga se produce con una constante de tiempo τ = RZC. Dicha descarga
se caracteriza por una pendiente al origen tal que prolongada hasta la recta
correspondiente al valor final (en este caso, 0)3 la intersecta un tiempo τ después. En el
segundo caso se cumple la misma condición, sólo que el valor final es, ahora, VZ.
      Vista desde el diodo, y teniendo en cuenta que en la práctica sólo tiene
importancia el principio de la descarga ya que enseguida viene el segundo ciclo, esta

3
     Cuando se habla de valor final, como es costumbre se hace referencia al valor final en ausencia de
     otros elementos que pueden interferir con esa evolución.

26                                                                                                    B05.02
Federico Miyara                                                                                                     Año 2002


descarga es equivalente a la descarga a través de una resistencia pura con otra constante
de tiempo τeq. Como en este caso el valor final equivalente vuelve a ser 0, basta
prolongar esta descarga. Para determinar τeq, aplicamos semejanza de triángulos:

                                     Vp                    Vp           −        VZ
                                                   =                                     ,                              (49)
                                     τ eq                               τ
de donde
                                                                        Vp
                                    τ eq       =       τ                                 .                              (50)
                                                           Vp            −       VZ

Como se aprecia, τeq > τ, y es tanto mayor cuanto más próximo sea VZ a Vp. De este
valor puede deducirse la resistencia equivalente a utilizar por simple división por C:

                                                                         Vp
                                  Req          =       RZ                                     .                         (51)
                                                               Vp            −       VZ

      Un segundo ejemplo importante es cuando se carga al rectificador con un
regulador de tipo serie, que para una carga fija se comporta como una fuente de
corriente. Esta situación se ilustra en la figura 27.

                              D                                iL

                   +                               +                                                       +
              vS                      C                 vC                                            RL       vL
                                                   -                                                       -



            Figura 27. Un rectificador de media onda con filtro cargado con un regulador
            serie.



      En este caso, la descarga es lineal, ya que la tensión del capacitor es la integral de
la corriente. En otras palabras

                                                                    iL
                               vC     =        Vp          −           (t            −       t1 ) .                     (52)
                                                                    C

La constante de tiempo equivalente τeq será tal que la correspondiente pendiente inicial
coincida con la pendiente constante de la descarga que estamos analizando. En otras
palabras,

                                               Vp                         i
                                           −                   =        − L ,                                           (53)
                                               τ eq                         C
de donde
                                                                        Vp
                                            τ eq        =           C            .                                      (54)
                                                                        iL

B05.02                                                                                                                   27
Electrónica III                                                                          Rectificación


Finalmente,
                                                        Vp
                                           Req     =         .                                    (55)
                                                        iL

       Las fórmulas 50, 51, 54 y 55 son válidas tanto para rectificadores de media onda
como de onda completa.
       A modo de ejemplo, calculemos el capacitor necesario para filtrar un rectificador
de onda completa que alimenta un regulador serie de 12 V cargado con una resistencia
de 6 Ω . La tensión de pico de entrada es de 18 V, la resistencia de la fuente es de 0,5 Ω
y se requiere un factor de ripple de 10 %.
       Para resolverlo, vemos primero que la corriente requerida por la carga es
12/6 = 2 A. Mediante la ecuación 46 se obtiene una resistencia equivalente de 9 Ω.
Corresponde aplicar la figura 20, para lo cual necesitamos saber RS/RL, que vale
0,5 / 9 = 0,056 ≅ 6 %. Dado que no hay una curva para 6 %, interpolamos. Resulta un
valor ωCRL ≅ 6, de donde

                                               6
                                C    =                  ≅    2100 µ F .
                                          2π ⋅ 50 ⋅ 9

Al aceptar un ripple tan alto como el 10% se ha logrado un valor de capacidad
perfectamente manejable teniendo en cuenta la elevada corriente. El ripple
efectivamente transmitido a la carga se reducirá considerablemente debido a la acción
del regulador serie.



       Referencias

Millman, Jacob; Halkias, Christos. “Dispositivos y circuitos electrónicos”. Editorial Pirámide. Madrid,
      España, 1978. Capítulo 20.
Schade, O. H. “Analysis of Rectifier Operation”. Proc. I.R.E. Vol. 31, Julio 1943. Págs. 341-361.




28                                                                                              B05.02
