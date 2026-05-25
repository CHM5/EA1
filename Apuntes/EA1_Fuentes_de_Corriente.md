                                     FUENTES DE CORRIENTE

FUENTE DE CORRIENTE ESPEJO
        Esquema del circuito




        Análisis de continua, la corriente de referencia IR, esta determinada por la expresión
                                                     V CC  V BE 2
                                              IR 
                                                          R
                                                                                       IC2
                     I R  I C 2  I B 2  I B1  I C 2  2 I B2  I C 2  2
                                                                                       h FE
                                                                IR
                                               IC2 
                                                                     2
                                                          1
                                                                 h FE
                               2
Si consideramos que 1           tenemos I C 1  I C 2
                              hFE
                                                       V BE 1
                                                        VT               V CE 1
                                    I C 1  I S 1 .e            .( 1           )
                                                                          VA
                                                       V BE 2
                                                        VT               V CE 2
                                    I C 2  I S 2 .e             (1            )
                                                                          VA
                                                  V CE 1
                                                1
                                       IC1         VA
                                             
                                       IC2        V
                                               1  CE 2
                                                   VA
                                                       VCE
Aquí en forma análoga si consideramos que 1              tenemos I C 1  I C 2
                                                       VA
        Por lo tanto la corriente de salida nos queda
                                                  IR
                                        I c1 
                                                     2
                                               1
                                                    hfe




Ing. Edgardo Comas                                                                               Pág. 1
        Ejemplos:
        La diferencia entre IC1 e IR debida al hFE es:
                                                                IC1
                 Tomando un      h FE 100                           0 , 98039
                                                                IR
        Y por las tensiones de colector emisor, si
                       V CE 1  15 v y V CE 2  0 , 65 v                   ; V A  130 v

                                IC1    1  15 / 130
                                                                 1 ,109835
                                IC2   1  0 , 65 / 130

Análisis de la sensibilidad de la fuente respecto de Vcc , se define la sensibilidad de una variable respecto de
otra como:
                                                                  I c1
                                            x y                  I        V I
                                     S xy            SVIccc1  c1  cc c1
                                            y x                 Vcc I c1 Vcc
                                                                 Vcc
Como:
                                                V  VBE Vcc             I    1
                                    I c1  I R  cc               c1  
                                                    R          R        Vcc R

                                                     Vcc 1 Vcc 1     1
                                         SVIccc1                 R 1
                                                     I c1 R I R R    R

Toda variación porcentual de la fuente de alimentación se transmite en un 100% a la corriente de salida.

FUENTE DE CORRIENTE ESPEJO MEJORADA

       Para mejorar la diferencia entre I C 1 e I R incorporamos un tercer transistor a la fuente para
reducir la corriente que las bases de T1 y T2 extraen a IR hacemos.




Ing. Edgardo Comas                                                                                        Pág. 2
                                                                                V CC  V BE 3  V BE 2
       En este caso la corriente de referencia esta dada por        IR 
                                                                                          R
                     I E 3  I B1  I B 2  2 I B                                  IE3
                                                                            IB3 
                                                                                   h FE
                                                               IE3          2IB
                     IR  IC 2  IB3  IC 2                         Ic2 
                                                               h FE         h FE
                                        2 IC 2                 2
                         IR  IC2        2
                                                I c 2 .( 1  2 )
                                        h FE                 h FE
                                                                    2
                                                  IR              h FE
                                     IC1                       2
                                                                          .I R
                                                       2       h FE    2
                                             1      2
                                                   h FE
                                               2                               2
                                             h FE                            h FE
                 I C 1  I R .{ 1  1      2
                                                     }  I R .{ 1  ( 1    2
                                                                                     )}
                                          h FE    2                      h FE    2
                                              2         2
                                             hFE  2  hFE                   2
                         I C 1  I R .{1  (     2
                                                           )}  I R .(1   2
                                                                                  )
                                                hFE  2                   hFE  2
                                                                        2
                                      I C 1  I R .( 1            2
                                                                                  )
                                                               h   FE        2
En este caso por diferencias de tensiones emisor colector tenemos, para una V CE 1  15 v y una
                                          IC1    1  15 / 130
                 V CE 2  1 , 3 v                                                1 ,10434
                                          IC 2   1  1 , 3 / 130

Circuito práctico que mejora la relación de corriente de referencia a corriente de salida aumentando el hfe
del transistor T3




Ing. Edgardo Comas                                                                                       Pág. 3
        Análisis Dinámico




      Dado que la corriente de base del transistor 1 es nula el generador de corriente controlado del mismo
también es nulo resultando la resistencia de salida igual a la resistencia de salida del mismo transistor.

                                               R O  ro 1

FUENTE DE CORRIENTE WIDLAR




                                                     V  V BE 2
                                              IR 
                                                        R
                                                                      I
V BE 2  V BE 1  V RE        y como           V BE  V T . ln
                                                                      IS
                                  IC 2            I                   1
                       V T . ln         V T . ln C 1  I C 1 .( 1       ). R E
                                  IS2             I S1               h FE
                                        I C 2 . I S 1                 1
                            V T . ln                    I C 1 .( 1       ). R E
                                        I C 1 . I C 2                h FE
                                                                  1
                                                  I C 1 .( 1              ). R E
                                          I                      h FE
                                       ln C 2 
                                          IC1                VT

               Expresión de la relación de corrientes cuya solución se obtiene por medio de aproximaciones
        sucesivas


Ing. Edgardo Comas                                                                                  Pág. 4
Análisis de la sensibilidad de la fuente respecto de Vcc , recordando:
                                                               I c1
                                            x y               I     V I
                                     S xy          SVIccc1  c1  cc c1
                                            y x              Vcc I c1 Vcc
                                                              Vcc
                                         IR           IR         I c1
                       RE I c1  VT ln         VT       ln   RE
                                         I c1      Vcc  I c1     Vcc
                                                         I
                       VT         ln I R  ln I c1   RE c1
                            Vcc                          Vcc
                           1 I R    1  I c1       I c1
                       VT                      RE
                           I R Vcc I c1 Vcc       Vcc
                        I R I R I c1 I R RE I c1
                                      
                       Vcc I c1 Vcc      VT Vcc
                       I R  I  I R   I     1 I R   I  R     1 
                             c1  R E  R            c1  E  
                       Vcc Vcc  VT   I c1  I R Vcc Vcc  VT I c1 
                       1 I R    1 I c1  I c1RE     V I       V I  I R     
                                                 1  cc R  cc c1  c1 E  1 
                       I R Vcc I c1 Vcc  VT          I R Vcc I c1 Vcc  VT 
                                            I R                           1
                       SVIccR  SVIccc1  1  c1 E   SVIccc1  SVIccR
                                             VT                          I  R
                                                                        1  c1 E
                                                                             VT
               I c1
Como gm            tenemos finalmente:
               VT
                                                                           1
                                                   SVIccc 1  SVIccR
                                                                       1  g m RE

Ejemplo:
      Si tenemos como valores de la fuente de corriente WIDLAR:

RE  11.9 K 
                                                                                                1
I R  1mA                          gm RE  4.76                        SVIccc1  SVIccR             0.17 SVIccR
                                                                                            1  4.76
I C1  10 A

Si tenemos una variación de;

                                            Vcc                         I R
                                                  10%                        10%           
                                            Vcc                           IR

                                            I C 1
                                                    1.7%
                                             I C1



Ing. Edgardo Comas                                                                                                   Pág. 5
Análisis dinámico




Reemplazando los transistores por su modelo equivalente nos queda:




                                                        1               1
                                          ro 2 / /         / / rb e 2 
                                                        gm              gm




                                                                    1
             V  V RE  V 1  I ( R E //( r be 1                      // R ))  ( I  h fe I b 1 ) r o 1
                                                                    gm
                                          1                                                   R E
    V      I .( R E //( r be 1             // R ))  ( I  h fe . I .                                          )
                                         g m                                                1
                                                                        r        be 1           // R  R E
                                                                                         g m
                     V                                      RE                                       1
        R o1            r o 1 .( 1  h fe .                                )  R E //( r be 1        // R )
                      I                                            1                                g
                                              R   E    r be 1         // R                          m
                                                                   gm

        Despreciando el 2º término por ser despreciable frente al primero podemos aproximar la expresión
de la resistencia de salida a:



Ing. Edgardo Comas                                                                                               Pág. 6
                                                                            RE
                                   R o 1  ro 1 . (1  h f e .                                )
                                                                                  1
                                                                 R E  rb e 1       / /R
                                                                                  gm
                                                                             RE
                                   R o 1  r o 1 .( 1  h fe .                                )
                                                                                   1
                                                                    R E  r be 1 
                                                                                   gm
                            1
        Despreciando           frente a RE  rbe1 y reemplazando                  rbe1 por h      fe
                                                                                                       nos queda:
                            gm                                                                gm

                                                     RE                                         gmRE
                     R o 1  r o 1 .( 1  h fe                   )  r o 1 .( 1  h fe .                  )
                                                          h fe                             h fe  g m R E
                                                 RE 
                                                          gm

FUENTE DE CORRIENTE WILSON




Análisis de Continua
                                                      V  V BE 1  V BE 2
                                             IR 
                                                              R
                                                 I R  I C 3  I B 1 (1)
                                               I E 1  I C 1  I B 1 (2)
                                         I E 1  I C 2  I B 2  I B 3 (3)
                                                    I C 2  I C 3 (4)
                                           de (2) I C 1  I E 1  I B 1 (5)
                                                      IC 2   I                  2
                          de(3) I E 1  I C 2              C 3  I C 2 (1       ) (6)
                                                      h FE  h FE              h FE



Ing. Edgardo Comas                                                                                                  Pág. 7
                                                                                            2
                                     (6)→(5) I C 1  I C 2 ( 1                                     )  I B1
                                                                                        h FE
                                                          1                                                  2
                                      I C 1 .( 1               )  I C 2 .( 1                                  )
                                                         h FE                                         h FE
                                                                                                    1 2
                                                                                                                     h FE
                           Como I C 2  I C 3  I C 1  I C 3 .                                                                (7)
                                                                                                    1 1
                                                                                                                     h FE
                                            De (1) I C 3  I R  I B 1 (8)
                                                                                            1 2
                                        (8)→(7) I C 1  ( I R  I B 1 ).                                 h FE
                                                                                            1 1
                                                                                                         h FE


                                                        1 2                          1 2
                                                                 h FE            IC1        h FE
                                      IC1  IR.                                
                                                        1 1                     h FE 1  1
                                                                 h FE                       h FE
                                                         1 2                                                1 2
                                            1                          h FE                                                  h FE
                           I C 1 .{ 1              .                                 }  IR.
                                           h FE         1 1                                                 1 1
                                                                  hFE                                                        h FE
                     IC1                1              2                    2
                          { h FE ( 1       )  (1       )}  I R .( 1       )
                     h FE              h FE          h FE                 h FE
                                          h FE ( 1  2                     )                                      1 2
                                                                h FE                                                            h FE
                     IC1  I R .                                                              IR.
                                                   1                             2                                       2               2
                                   h FE .( 1             )  (1                       )                    1                         2
                                                  h FE                          h FE                                 h FE            h       FE

                                                                                  1 2
                                                                                                    h FE
                                     I c 1  I R .{ 1  1                                                           }
                                                                                        2                    2
                                                                       1                       
                                                                                    h FE             h 2 FE

                                                                       1 2
                                                                                            h FE
                                   I c 1  I R .{ 1  [                                                           1}
                                                                                2                    2
                                                                1                      
                                                                               h FE             h 2 FE

                                                                                                 2
                                                    1 2                        1                           2
                                                                 h FE                        h FE                    h 2 FE
                          I C 1  I R .{ 1  (                                                                                     )}
                                                                                    2                    2
                                                                  1                        
                                                                                h FE                h 2 FE

                                                                                        2
                                    I C 1  I R .( 1                  2
                                                                                                   )
                                                                 h         FE          2 h FE  2



Ing. Edgardo Comas                                                                                                                                Pág. 8
La diferencia entre IC1 e IR debida al hFE es:
                                                     IC1
                 Para un    h FE 100                     0 , 9998039
                                                     IR

ANALISIS DE SEÑAL

El circuito equivalente de señal es:




Reemplazando al transistor por su modelo equivalente tenemos




Considerando que r O 3      R y re dibujando el circuito nos queda:




                                          V  V1  V 2
                                       I  I b1  I b 3  I c 2
                                             V2                    V2
                                   Ib3                    Ic2 
                                             rbe 3                 h ib 2




Ing. Edgardo Comas                                                          Pág. 9
                                                                                               h fe . R .V 2
    V R  I R . R  ( I b 1  h fe . I b 3 ). R  I b 1 . R  h fe . I b 3 . R  I b 1 R 
                                                                                                     r be
                                                    h fe . R .V 2
                      V R  I b1.R                                I b 1 . R  g m . R .V 2
                                                         h fe
                                                         gm
               V2  VR  V  I b 1 . R  g m . R .V 2  V            R            V
     I b1              2                            2  I b1 .      g m .R . 2
                  r be               r be             rbe         rbe           rbe
                                                   R               1         R
                                   I b 1 .( 1         )  V 2 .(      gm.     ) 
                                                  r be            rbe       rbe
                                                 1 gmR
                                                  I b1     .V 2
                                                   R  rbe
                                    V2      V2        1  g m .R
                                I                             .V 2 
                                    rbe 3   h ib 2      R  rbe
                                                                  I
                                            V2 
                                                      1             1  g m .R
                                                           h ib 
                                                     r be             R  r be
                                           V 1  ( I  h fe . I b 1 ) ro 1
                         V  V I  V 2  I . ro 1  h fe . r o 1 . I b 1  V 2
                                                       (1  g m R )
                             V  I . r o 1  h fe . r o 1                .V 2  V 2
                                                           R  r be
                                                                   1  g m .R
                              V  I . r o 1  ( 1  h fe . r o 1 .            ). V 2
                                                                     R  r be
                                              (1  g m . R )                         I
                V  I . r o 1  (1  h f e . r o 1 .            ).
                                                   R  rb e          1        1        1  g m .R
                                                                                   
                                                                    rb e     h ib        R  rb e
                      V                                 1 gmR                         1
               R o1      r o 1  (1  h f e . r o 1 .            )
                       I                                 R  rb e       1         1      1 gmR
                                                                                      
                                                                      rb e      h ib      R  rb e
Ejemplo:
              V CC  10 V                                     I co  84 , 5  A 
                2 , 5 . 10  4
CA3086
                               10 V  2 . 0 , 65 V
                       R                           103 k   R  100 k 
                                   84 , 46  A
El hfe obtenido de manual y corregido es de                h fe  110 . 0 , 6  66
                                            40          40
                                   gm         . I CQ     . 86  A  3 , 4 mS
                                            V           V

Ing. Edgardo Comas                                                                                          Pág. 10
                                                1              1
                                     h ib                          290 
                                                gm        3 , 4 mS
                                   1                         1
                         ro                               4
                                                                        1 ,176 M 
                                 .g m           2 , 5 . 10 . 3 , 4 ms
                                              h fe            66
                                     r be                           19 , 2 k 
                                               gm        3 , 64 mS
                                                                         1  3 , 4 mS 3100 k 
           R O 1  1 ,176 M   (1  66 . 1 ,176 . M  .                                       ).
                                                                          100 k   19 , 2 k 
                                                             1
                                 .
                                          1          1    1  3 , 4 mS . 100 k 
                                                       
                                     19 , 2 k    290    100 k   29 , 2 k 

                                                     R o 1  36 M 
       Analizando y desarrollando la expresión de RO1 de salida de la fuente WILSON podemos arribar a la
siguiente expresión reducida.
                      1                      1     1  g m .R                  1
           R o1            ( 1  h fe .        .            ).
                    .g m                  .g m         h fe      1         1    1  g m .R
                                                    R                         
                                                         gm       h fe       1          h fe
                                                                                   R 
                                                                  gm        gm          gm

                    1           h fe    1  g m .R                          1
       R o1             (1        .                ).
                  .g m        . gm   g m . R  h fe       1                  1  g m .R
                                                         (       1) .g m                   .g m
                                             gm            h fe               g m . R  h fe


                     1       . ( g m . R  h f e )  h f e . (1  g m . R )                   1
        R o1                                                               .
                   .g m                 . ( g m . R  h fe )               g            1  g m .R
                                                                                     m                     .g m
                                                                                             g m . R  h fe

                 1       .h f e   . g m . R  h fe  h f e . g m . R )                  1
     R o1                                                               .
               .g m                . ( g m . R  h fe )                        h
                                                                            g . ( f e   g m .R  g m .R
                                                                               m                           )
                                                                                         g m . R  h fe

                            1      h . (1   )  g . R . ( h   )   g m . R  h f e 
                                     fe                   m        fe
                R o1                                                .
                          .g m         g m . . ( g m . R  h f e )  ( h f e  2 . g m . R )


                                                 1          h .( 1  g m .R ) 
                                     R o1            .  1  fe                   
                                               . g m       h f e  2 . g m . R 


                                                 1              h fe . g m . R   
                                     R o1            . 1                       
                                               . g m      h f e  2 . g m . R 


Ing. Edgardo Comas                                                                                                 Pág. 11
                                                       h fe  2 . g m . R  h fe . g m . R
                                    R o 1  rO 1 . (                                           )
                                                               h fe  2 . g m . R

                                                       h fe . ( 1  g m . R )  2 . g m . R
                                    R o 1  rO 1 . (                                           )
                                                                h fe  2 . g m . R



                R o 1  rO 1 . (
                                   h fe . g m . R  2 . g m . R
                                                                     )  rO 1 . (
                                                                                     h   fe    2   . g . R )
                                                                                                         m

                                        h fe  2 . g m . R                             h fe  2 . g m . R
                                                                   h fe . g m . R
                                         R o 1  rO 1 . (                                 )
                                                               h fe  2 . g m . R
        Expresión aproximada de la resistencia de salida de la fuente WILSON, si además se cumple que
 2.g m .R   h fe tenemos
                                                        h fe . g m . R               h f e . rO 1
                                   R o 1  rO 1 . (                         ) 
                                                          2. gm . R                       2
Que en el caso del ejemplo anterior nos da:
                                                66 . 1 ,176 M 
                                     R o1                       38 , 8 M 
                                                         2

FUENTE DE CORRIENTE CASCODE




Análisis de continua
                                                        V  V BE 4  V BE 3
                                            IR 
                                                                R

Ing. Edgardo Comas                                                                                                Pág. 12
                                         I E 1  I C 1  I B 1 (1)
                          I R  I C 4  I B 4  I B 1  I C 4  2 I B 4 (2)
                                                                 2 
          I E 4  IC 3  I B2  I B3  IC 3  2 I B3  IC 3 1        (3)
                                                                h
                                                                  fe 
De (1)
                                                      1 
                                       IE1  IC1 1         (4)
                                                     h
                                                       f e  
Como I C 3       IC 2  I E1          de (4)
                                               1 
               I E1  IC 3  IC1 1                   (5) y reemplazando (5) en (3)
                                              h
                                                f e   
                                                1               2 
                        IE 4  IC1 1                    1          (6)
                                              h                h
                                                  fe             fe 

De (2) I R  I E 4  I B 1 y reemplazando (6) en (2)
tenemos
               1            2                          1           2           1 
I R  IC1 1         1           I B1  I C1  1           1                   
              h            h                          h           h          h
                fe           fe                         fe          fe          fe 
                                                                                            
                         1        2       2      1                   4        2 
       IR  IC1 1                    2               IC1 1           2 
                        h fe     h fe    h fe   h f e             h fe      h f e 
                                                               

Esta ecuación puede expresarse de las siguientes formas:
                                         IR                                h 2f e
                      IC1                               IR
                               
                                1 
                                       4       2 
                                            2 
                                                                   2  4 h f e  h 2f e 
                                     h fe    h f e 
                                                           4 h fe  2       
                                  IC1  IR 1  2                            
                                                     h        4 h       2
                                                       f e          f e      



ANALISIS DE SEÑAL

El circuito equivalente de señal es:




Ing. Edgardo Comas                                                                           Pág. 13
Analizando la siguiente parte del circuito obtenemos las siguientes relaciones:




                           V R  I b 1  R / /  h i b 4  h i b 3 / / rb e 2   y como
                                                      hib 3h fehib 2
                                hib 3 / / rbe 2                          hib 3  hib 2 
                                                    hib 3  h fe hib 2
                                                            h fe
                                hib 3 / / rbe 2  hib 3                 hib 3
                                                          1  h fe
         V R  I b 1  R / /  h ib 4  h ib 3   I b 1  R / /  2 h ib 3   R  2 h ib 3
         V R  2 h ib I b 1 
                          V2
          I b1 
                     rb e  2 h i b

Por otro lado tenemos que:
Ing. Edgardo Comas                                                                               Pág. 14
                                                VR                    VR
                            IX                                             
                                     h i b 4  h i b 3 / / rb e 2  2 h i b
                                                  h ib 3      VR             h ib 3
                            Ib2  I X                       
                                           h i b 3  rb e 2   2 h i b h i b 3  rb e 2
                                     2 h ib I b 1   h ib
                            Ib2 
                                       2 h ib h ib  h ib h fe
                                               1
                            I b 2  I b1
                                           1  h fe
Y las expresiones de las tensiones V1 y V2 son:
                                        V 1  ro 1  I  I b 1 h f e 
                                    V 2  ro 2  I  I b 1  h f e I b 2 
Reemplazando en ellas las expresiones de I b1 e I b 2 en V 2 tenemos:
                                                                                       1       
             V 2  ro 2  I  I b 1  h f e I b 2   ro 2  I  I b 1  h f e I b 1            
                                                                                    1  h f e 
                                                           
                                             h fe 
             V 2  ro 2  I  I b 1  I b 1
                                                      ro 2  I  2 I b 1 
                                           1  h fe 

                                         V2                               V2
             V 2  ro 2  I  2                      ro 2 I  ro 2 2
                                  rb e  2 h i b                     rb e  2 h i b
                                V2
             V 2  ro 2 2                   ro 2 I
                           rb e  2 h i b
                           2 ro 2                            ro 2  rb e  2 h i b 
             V2 1                     ro 2 I  V 2  I
                      rb e  2 h i b                       rb e  2 h i b  2 ro 2 
                             1  h fe           1 
                                        2
                          gm  gm            g m          1          h fe  2 
             V2  I                                     I
                      h fe           1          1         gm                     2 
                               2        2                       h fe  2   
                      gm            gm         gm                                  
                         1        h fe          1                   h fe
             V2  I                          I
                        gm 
                              h     
                                       2       gm            2   h    fe
                               f e
                                        
                            

Por otro lado tenemos al reemplazar I b1 en la expresión de V 1 :




Ing. Edgardo Comas                                                                                  Pág. 15
                                      V2                                           h fe
               V 1  ro 1  I                    h f e   ro 1 I  ro 1V 2
                                 rb e  2 h i b                            h fe h ib  2 h ib
                                              h fe                      r
               V 1  ro 1 I  ro 1V 2                       ro 1 I  o 1 V 2
                                       h ib  h fe  2                 h ib

Y reemplazando ahora en la expresión anterior V 2 :

                                    r    1      h fe                     1          h fe      
                       V1  ro1 I  o1 I                   ro1 I  1                         
                                   hib g m  2   h fe               g m hib  2   h fe  
                                                                                              
                                        h fe              2  h fe  h fe 
                       V1  ro1 I  1              ro1I                   
                                    2  h fe           2  h
                                                                     fe     
                                1  2  h fe   1    1  2  h fe 
                       V1         I                    I             
                               g m  2   h fe   g m  2   h fe 


Finalmente obtenemos la expresión de la tensión V como:

                                            1  2  h fe          1       h fe
                          V  V1  V2        I               I
                                           gm  2   h fe     gm  2   h fe 
                               1  2  h fe  1              h fe       
                          V I                                       
                                gm 2   h fe
                                                  g m  2    h fe   
                                                                           
                                   1  2  h fe        h fe           1  2  h fe   h fe 
                          VI                                 I                        
                                  g m  2   h fe 2   h fe        gm  2   h fe 
                                   1  2  h fe 1            1  2  h fe 
                          VI                            I                     
                                  g m  2   h fe             g m  2   h fe 
                                 V   1  2  h fe 
                          Ro                        
                                 I  gm  2   h fe 
Pudiéndose aproximar a:

                                                          1 h fe     h
                                                 Ro              ro fe
                                                         gm 2        2




Ing. Edgardo Comas                                                                                 Pág. 16
