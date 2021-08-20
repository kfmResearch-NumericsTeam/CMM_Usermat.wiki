## Inputparameter CMM-Usermat


|     | POSition | ABBRECIATION | MEANING  | UNITS | EINGABE  |
| :- | :-: | :-: | :-: | :-: | :-: |
| General: | 1 | Dimension  | 2D or 3D Analysis | [-]  | XX |
|          | 2 | Modell  | Mechanical model (cmm/ocf/mcft) | [-]  |  XX |
| Geometry: | 3 | nn| Numbers of layers | [-]  | XX |
|          | 4 | h  | Thickness of the shell | [mm]  | XX |
|          | 5 | co  | Concrete cover above | [mm]  | XX |
|          | 6 | cu  | Concrete cover below | [mm]  | XX |
| Reinforcement Layer 4: | 7 | Stahl4 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | []  | XX |
|          | 8 | ZM4 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | []  | XX |
|          | 9 | as4 | Amount of reinforcement | [mm/1000]  | XX |
|          | 10 | dm4 | Diameters of the bars | [mm]  | XX |
|          | 11 | psi4 | Direction of the bars in relation to the x-axis  | [Grad]  | XX |
|          | 12 | fsy4|  Yield strength | [N/mm2]  | XX |
|          | 13 | fsu4 | Ultimate strength | [N/mm2]  | XX |
|          | 14 | esu4 | Ultimate strain | [-]  | XX |
|          | 15 | esv4 | Steel strain at the beginning of hardening | [-]  | XX |
|          | 16 | Es4 | Elasticity modulus  | [N/mm2]  | XX |
|          | 17 | ka4 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 18 | kb4 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 19 | kc4| Parameter for cold-worked/hot-rolled steel | [-]  | XX |
| Reinforcement Layer 3: | 20 | Stahl3 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | []  | XX |
|          | 21 | ZM3 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | []  | XX |
|          | 22 | as3 | Amount of reinforcement | [mm/1000]  | XX |
|          | 23 | dm3 | Diameters of the bars | [mm]  | XX |
|          | 24 | psi3 | Direction of the bars in relation to the x-axis  | [Grad]  | XX |
|          | 25 | fsy3|  Yield strength | [N/mm2]  | XX |
|          | 26 | fsu3 | Ultimate strength | [N/mm2]  | XX |
|          | 27 | esu3 | Ultimate strain | [-]  | XX |
|          | 28 | esv3 | Steel strain at the beginning of hardening | [-]  | XX |
|          | 29 | Es3 | Elasticity modulus  | [N/mm2]  | XX |
|          | 30 | ka3 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 31 | kb3 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 32 | kc3| Parameter for cold-worked/hot-rolled steel | [-]  | XX |
| Reinforcement Layer 2: | 33 | Stahl2 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | []  | XX |
|          | 34 | ZM2 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | []  | XX |
|          | 35 | as2 | Amount of reinforcement | [mm/1000]  | XX |
|          | 36 | dm2 | Diameters of the bars | [mm]  | XX |
|          | 37 | psi2 | Direction of the bars in relation to the x-axis  | [Grad]  | XX |
|          | 38 | fsy2|  Yield strength | [N/mm2]  | XX |
|          | 39 | fsu2 | Ultimate strength | [N/mm2]  | XX |
|          | 40 | esu2 | Ultimate strain | [-]  | XX |
|          | 41 | esv2 | Steel strain at the beginning of hardening | [-]  | XX |
|          | 42 | Es2 | Elasticity modulus  | [N/mm2]  | XX |
|          | 43 | ka2 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 44 | kb2 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 45| kc2| Parameter for cold-worked/hot-rolled steel | [-]  | XX |
| Reinforcement Layer 1: | 46| Stahl1 | Stress-Strain relationship (bilinear/cold-worked/hot-rolled) | []  | XX |
|          | 47 | ZM1 | Stress-Strain relationship (bilinear/bilinear_Seelhofer/...) | []  | XX |
|          | 48 | as1 | Amount of reinforcement | [mm/1000]  | XX |
|          | 49 | dm1 | Diameters of the bars | [mm]  | XX |
|          | 50 | psi1 | Direction of the bars in relation to the x-axis  | [Grad]  | XX |
|          | 51 | fsy1|  Yield strength | [N/mm2]  | XX |
|          | 52 | fsu1 | Ultimate strength | [N/mm2]  | XX |
|          | 53 | esu1 | Ultimate strain | [-]  | XX |
|          | 54 | esv1 | Steel strain at the beginning of hardening | [-]  | XX |
|          | 55 | Es1 | Elasticity modulus  | [N/mm2]  | XX |
|          | 56 | ka1 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 57 | kb1 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
|          | 58 | kc1 | Parameter for cold-worked/hot-rolled steel | [-]  | XX |
| Concrete: | 59| Beton| Stress-Strain relationship (Sargin/Kaufmann/...) | [-]  | XX |
|          | 60 | fcc| Cylinder compressive strength (positiv) | [N/mm2]  | XX |
|          | 61 | vc| Poissons ratio | [-]  | XX |
|          | 62 | ecu| Ultimate strength| [-]  | XX |
|          | 63 | k_E | Parameter for the Elasticity modulus  | [-]  | XX |
|          | 64 | Theta_b0 |  Parameter for the bond stress  | [-]  | XX |
|          | 65 | Theta_b1 | Parameter for the bond stress  | [-]  | XX |
|          | 66 | k_riss | Parameter for the tensile strength | [-]  | XX |
|          | 71 | Entfestigung | Slope of the stress-strain relationship after ecu | [-]  | XX |
| Crack spacing: | 67| lambda | Parameter for the Crack spacing | []  | XX |
|          | 68 | srmx | Crack spacing in x-direction | [mm]  | XX |
|          | 69 | srmy | Crack spacing in x-direction | [mm]  | XX |
|          | 70 | Begrenzung | Limitation of the crack spacing | [-]  | XX |
| Cracked shear core: | 72| WinkelID| Inclinatino of the compression strut in the cracked core of the shell | [Grad]  | XX |
|          | 73| KritQ| Critical shear stress in the cracked core | [-]  | XX |
|          | 74 | k_vr| Factor vr (Pos. 73) for 3D stress states | [-]  | XX |
|          | 75 | fswy| Yield strength of the transverse reinforcement | [N/mm2]  | XX |

More to come soon...

## Outputparameter CMM-Usermat
More to come soon...