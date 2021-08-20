# Inputparameter CMM-Usermat


|     | POSITION | ABBRECIATION | DESCRIPTION  | UNITS | INPUT MEANING | INPUT |
| :- | :-: | :-: | :-: | :-: | :-: | :-: |
| General: | 1 | Dimension  | 2D or 3D Analysis | [-]  | Plane 182 <br> Shell181  | 1 <br> 2 |
|          | 2 | Modell  | Mechanical model (cmm/ocf/mcft) | [-]  | cmm <br> ocf <br> mcft <br> cmm_vc <br> free| 1 <br> 2 <br> 3 <br> 4 <br> 4 |
| Geometry: | 3 | nn| Numbers of layers | [-]  | n for 2D <br> n for 3D| =1 <br> >5 |
|          | 4 | h  | Thickness of the shell | [mm]  | | | 
|          | 5 | co  | Concrete cover above | [mm]  | | |
|          | 6 | cu  | Concrete cover below | [mm]  | | |
| Rein. Layer 4: | 7 | Stahl4 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | [-]  | bilinear <br> cold-worked <br> hot-rolled | 1 <br> 2 <br> 3|
|          | 8 | ZM4 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | [-]  | bilinear <br> bilinear Seelhofer <br> cold-worked <br> hot-rolled <br> frei| 1 <br> 2 <br> 3 <br> 4 <br> 5 |
|          | 9 | as4 | Amount of reinforcement | [mm/1000]  | | |
|          | 10 | dm4 | Diameters of the bars | [mm]  | | |
|          | 11 | psi4 | Direction of the bars in relation to the x-axis  | [Grad]  | | |
|          | 12 | fsy4|  Yield strength | [N/mm2]  | | YY |
|          | 13 | fsu4 | Ultimate strength | [N/mm2]  | | |
|          | 14 | esu4 | Ultimate strain | [-]  | | |
|          | 15 | esv4 | Steel strain at the beginning of hardening | [-]  | | |
|          | 16 | Es4 | Elasticity modulus  | [N/mm2]  | | |
|          | 17 | ka4 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 18 | kb4 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 19 | kc4| Parameter for cold-worked/hot-rolled steel | [-]  | | |
| Rein. Layer 3: | 20 | Stahl3 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | []  | bilinear <br> cold-worked <br> hot-rolled | 1 <br> 2 <br> 3|
|          | 21 | ZM3 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | []  | bilinear <br> bilinear Seelhofer <br> cold-worked <br> hot-rolled <br> frei| 1 <br> 2 <br> 3 <br> 4 <br> 5 |
|          | 22 | as3 | Amount of reinforcement | [mm/1000]  | | |
|          | 23 | dm3 | Diameters of the bars | [mm]  | | |
|          | 24 | psi3 | Direction of the bars in relation to the x-axis  | [Grad]  | | |
|          | 25 | fsy3|  Yield strength | [N/mm2]  | | |
|          | 26 | fsu3 | Ultimate strength | [N/mm2]  | | |
|          | 27 | esu3 | Ultimate strain | [-]  | | |
|          | 28 | esv3 | Steel strain at the beginning of hardening | [-]  | | |
|          | 29 | Es3 | Elasticity modulus  | [N/mm2]  | | |
|          | 30 | ka3 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 31 | kb3 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 32 | kc3| Parameter for cold-worked/hot-rolled steel | [-]  | | |
| Rein. Layer 2: | 33 | Stahl2 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | []  | bilinear <br> cold-worked <br> hot-rolled | 1 <br> 2 <br> 3|
|          | 34 | ZM2 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | []  | bilinear <br> bilinear Seelhofer <br> cold-worked <br> hot-rolled <br> frei| 1 <br> 2 <br> 3 <br> 4 <br> 5 |
|          | 35 | as2 | Amount of reinforcement | [mm/1000]  | | |
|          | 36 | dm2 | Diameters of the bars | [mm]  | | |
|          | 37 | psi2 | Direction of the bars in relation to the x-axis  | [Grad]  | | |
|          | 38 | fsy2|  Yield strength | [N/mm2]  | | |
|          | 39 | fsu2 | Ultimate strength | [N/mm2]  | | |
|          | 40 | esu2 | Ultimate strain | [-]  | | |
|          | 41 | esv2 | Steel strain at the beginning of hardening | [-]  | | |
|          | 42 | Es2 | Elasticity modulus  | [N/mm2]  | | |
|          | 43 | ka2 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 44 | kb2 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 45| kc2| Parameter for cold-worked/hot-rolled steel | [-]  | | |
| Rein. Layer 1: | 46| Stahl1 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | []  | bilinear <br> cold-worked <br> hot-rolled | 1 <br> 2 <br> 3|
|          | 47 | ZM1 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | []  | bilinear <br> bilinear Seelhofer <br> cold-worked <br> hot-rolled <br> frei| 1 <br> 2 <br> 3 <br> 4 <br> 5 |
|          | 48 | as1 | Amount of reinforcement | [mm/1000]  | | |
|          | 49 | dm1 | Diameters of the bars | [mm]  | | |
|          | 50 | psi1 | Direction of the bars in relation to the x-axis  | [Grad]  | | |
|          | 51 | fsy1|  Yield strength | [N/mm2]  | | |
|          | 52 | fsu1 | Ultimate strength | [N/mm2]  | | |
|          | 53 | esu1 | Ultimate strain | [-]  | | |
|          | 54 | esv1 | Steel strain at the beginning of hardening | [-]  | | |
|          | 55 | Es1 | Elasticity modulus  | [N/mm2]  | | |
|          | 56 | ka1 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 57 | kb1 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
|          | 58 | kc1 | Parameter for cold-worked/hot-rolled steel | [-]  | | |
| Concrete: | 59| Beton| Stress-Strain relationship (Sargin/Kaufmann/...) | [-]  | Sargin <br> Kaufmann <br> Sargin_cc <br> frei <br> frei | 1 <br> 2 <br> 3 <br> 4 <br> 5 |
|          | 60 | fcc| Cylinder compressive strength (positiv) | [N/mm2]  | | |
|          | 61 | vc| Poissons ratio | [-]  | | |
|          | 62 | ecu| Ultimate strength (negativ)| [-]  | | |
|          | 63 | k_E | Parameter for the Elasticity modulus  | [-]  | | |
|          | 64 | Theta_b0 |  Parameter for the bond stress  | [-]  | | |
|          | 65 | Theta_b1 | Parameter for the bond stress  | [-]  | | |
|          | 66 | k_riss | Parameter for the tensile strength | [-]  | | |
|          | 71 | Entfestigung | Slope of the stress-strain relationship after ecu | [-]  | Hardening <br> Softening only Compr. <br> Softening only Compr. and CMM| 0 <br>1 <br> 2 |
| Crack spacing: | 67| lambda | Parameter for the Crack spacing | []  | | |
|          | 68 | srmx | Crack spacing in x-direction | [mm]  | Automatic <br> By user| 1 <br> value|
|          | 69 | srmy | Crack spacing in x-direction | [mm]  | Automatic <br> By user| 1 <br> value|
|          | 70 | Begrenzung | Limitation of the crack spacing | [-]  | Yes <br> No| 1 <br> 2 |
| Cracked shear core: | 72| WinkelID| Inclinatino of the compression strut in the cracked core of the shell | [Grad]  | | |
|          | 73| KritQ| Critical shear stress in the cracked core | [-]  | | |
|          | 74 | k_vr| Factor vr (Pos. 73) for 3D stress states | [-]  | | |
|          | 75 | fswy| Yield strength of the transverse reinforcement | [N/mm2]  | |  |

## Outputparameter CMM-Usermat
More to come soon...
