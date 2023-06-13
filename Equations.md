**2. Equations**
**Transformation Factor:**

G = (Tu - (1 + 2.σ).TL))/2.ω

This analytical equation is used to generate G, the transformation factor, for each iteration.

The upper temperature Tu and lower temperature Tl are implemented.

The symbol "ω" is the relative thermal diffusivity which is defined as ω = 1.22E-3/α. The main node and neighboring nodes are plugged into this equation.

The dial factor "σ" is found using the following equation:

σ = (1 - 2.ω.Gmin)/(2.(Tu - 1))

In this simulation Gmin = 10E-5℃ Boundary conditions:

* Tu > TL
* σi > 0 for all ωi
* ωi > 1
* Gi > 0 for all temperatures TL --> Tu at an average σ
* The dial factor decides how fast the temperatures varies.

Derived Equation using transformation factor and dial factor:

TL(m,n) = Tu(m,n) - G

Adds or subtracts the transformation factor depending on how the heat moves based on the previous equations.