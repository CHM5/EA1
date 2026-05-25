        ECE 3050 Analog Electronics —MOSFET and JFET Formula Summary

Equations are for the n-channel MOSFET. For the p-channel device, reverse the directions of all
current labels and reverse the order of subscripts involving node labels, i.e. VDS becomes VSD . If
the body is connected to the source, set vT H = VT O and χ = 0. For the JFET equations, omit the
body lead, set χ = 0, vT H = VT O , and replace K with β, where β = β 0 (1 + λvDS ).




                                   µ         ¶                                ³p
                              2         vGS 2                                            p ´
        iD = K (vGS − vT H ) = IDSS 1 −                     vT H = VT O + γ     φ − vBS − φ
                                        vT H
                                                                                  k0 W
  IDSS = KVT2O         iS = iD      iG = 0      K = K0 (1 + λvDS )         K0 =                 k0 = µCox
                                                                                   2 L
                                                                        p            −2 p
        vDS ≥ vGS − vT H        i0d = i0s = gm vgs + gmb vbs     gm = 2 KID =                ID IDSS
                                                                                     VT O
                                     γ                  λ−1 + VDS              1                rs
         gmb = χgm       χ= √                     r0 =                  rs =            rs0 =
                              2 φ − VBS                     ID                gm              1+χ
                                                 1          1         r0                         1
     id(sc) = Gmg vtg − Gms vts       Gmg =                                      Gms =
                                              1 + χ rs0 + Rts kr0 r0 + Rts                  Rts + rs0 kr0
                      µ         ¶
                          Rts                             vtg     r0                  r0 + Rtd
             rid = r0 1 + 0         + Rts      vs(oc) =         0
                                                                            ris = rs0 0
                            rs                           1 + χ rs + r0                 rs + r0
r0 Approximations — Assume r0 = ∞ except when calculating rid
                                                                  1        1                   1
  is = i0s    id(sc) = i0d = i0s = Gmg vtg − Gms vts     Gmg =          0
                                                                                   Gms = 0
                                                                1 + χ rs + Rts            rs + Rts
                                              µ          ¶
             1                rs                     Rts                       vtg
       rs =          rs0 =            rid = r0 1 + 0       + Rts     vs(oc) =         ris = rs0
            gm              1+χ                      rs                       1+χ


                                                     1
