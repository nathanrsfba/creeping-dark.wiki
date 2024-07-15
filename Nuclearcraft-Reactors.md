Nuclearcraft Reactors
=====================

This is a set of reactor designs I've created for the Minecraft
mod Nuclearcraft. These were mostly designed through a process of
trial and error, with a bit of help from the tutorial.

The stats given for these reactors assume the default Nuclearcraft
configuration. Creeping Dark, among other things, uses such a configuration.
Other modpacks, however, may differ. Also, the sizes given are those of the
*interior* of the reactor; the casing blocks are not included in the
dimensions.

All designs are represented as vertical faces, front-to-back. At least, that's
how I normally build them. I'm fairly sure you can build them front-to-back,
side-to-side, top-to-bottom, or however you like; the designs should be
entirely rotationally symmetrical. I haven't *proven* this to be the case
however.

Legend and Cooler Quick Reference
-------------------------------------------

```
Components:
# Cell
* Moderator

Coolers:

  Cooler      H/t      Must touch
--------------------------------------------------
w Water        60      Cell or Moderator
R Redstone     90      Cell
Q Quartz       90      Moderator

L Lapis       120      Cell + Casing
e Emerald     160      Cell + Moderator
m Magnesium   110      Casing + Moderator
G Glowstone   130      2 moderators
C Cryotheum   160      2 cells

E Enderium    120      3 casings at one vertex (I.E. corner)

c Copper       80      Glowstone cooler
t Tin         120      2 lapis, in a line

g Gold        120      Water + Redstone coolers
D Diamond     150      2 water + 1 quartz coolers
i Iron         80      Gold cooler
H Helium      140      Redstone cooler + casing
```

HELC1
-----
"High Efficiency, Low Cooling, design 1"

* Size: 3x3x3
* Cells: 8
* Cooling: 1500H/t
* Efficiency: 400%
* Heat multiplier: 800%
* Max Base Heat: 23H/t

```
#C#|*G*|#C#
*G*|GcG|*G*
#C#|*G*|#C#
```

This design is intended to extract more energy from very cool fuels, such as
TBU.

HEHC1 is better if you have the materials

MEMC1
-----
"Moderate Efficiency, Moderate Cooling, design 1"

* Size: 3x3x3
* Cells: 8
* Cooling: 1800H/t
* Efficiency: 233%
* Heat multiplier: 367%
* Max Base Heat: 61H/t

```
#L#|LtL|#L#
*G*|GcG|*G*
#L#|LtL|#L#
```

This was adapted from the Nuclearcraft tutorial. It's a good "starter" reactor
that can handle some of the earliest available nuclear fuels, and doesn't
require any "exotic" materials, like cryotheum or enderium.

MEMC3 is better if you have access to cryotheum.

MEMC2
-----
"Moderate Efficiency, Moderate Cooling, design 2"

* Size: 3x3x3
* Cells: 8
* Cooling: 1880H/t
* Efficiency: 233%
* Heat multiplier: 367%
* Max Base Heat: 64H/t

```
#C#|C C|#C#
*G*|GcG|*G*
#C#|C C|#C#
```

This is an obsolete design which was a minor improvement over MEMC2. It has
been superceded by MEMC3.

MEMC3
-----
"Moderate Efficiency, Moderate Cooling, design 3"

* Size: 3x3x3
* Cells: 8
* Cooling: 2250H/t
* Efficiency: 233%
* Heat multiplier: 367%
* Max Base Heat: 76H/t

```
C#C|#C#|C#C
G*G|*G*|G*G
C#C|#C#|C#C
```

This is a complete redesign of MEMC2, which it replaces. It has the same
efficiency as the previous MEMC designs, but can handle hotter fuels.

HEHC1 is superior if you also have access to enderium.

MEMC4
-----
"Moderate Efficiency, Moderate Cooling, design 4"

* Size: 3x3x3
* Cells: 8
* Cooling: 2300H/t
* Efficiency: 225%
* Heat multiplier: 350%
* Max Base Heat: 82H/t

```
C#C|#C#|C#C
m#e|*G*|G*G
ELE|#C#|C#C
```

This is a variation on MEMC3 which sacrifices some fuel efficiency in exchange
for being able to handle hotter fuels.

HEHC1 is superior in all respects, except perhaps for the build cost.

LELH1
-----
"Low Efficiency, Low Heat, design 1"

* Size: 3x3x3
* Cells: 7
* Cooling: 1910H/t
* Efficiency: 176%
* Heat multiplier: 252%
* Max Base Heat: 108H/t

```
#LE|LtL|#L#
CL#|mcm|*G*
#LE|LtL|#L#
```

This design sacrifices a significant amount of fuel efficiency, in exchange
for handling hotter fuels.

As the name implies, it achieves this not through increased cooling, but
rather by reducing the amount of heat generated, by including fewer cells and
moderators.

LELH2
-----
"Low Efficiency, Low Heat, design 2"

* Size: 3x3x3
* Cells: 8
* Cooling: 2170H/t
* Efficiency: 166%
* Heat multiplier: 233%
* Max Base Heat: 116H/t

```
C#C|#*#|C#C
 C |CQC| C 
C#C|#C#|C#C
```

This design sacrifices a little more efficiency (compared to LELH1), in
exchange for handling hotter fuels. Once again, it achieves this by generating
less heat overall.

HEHC1
-----
"High Efficiency, High Cooling, design 1"

* Size: 5x3x5
* Cells: 8
* Cooling: 6620H/t
* Efficiency: 400%
* Heat multiplier: 800%
* Max Base Heat: 103H/t

```
ELtLE|L#C#L|t*G*t|L#C#L|ELtLE
 tct |t*G*t|cGcGc|t*G*t| tct 
ELtLE|L#C#L|t*G*t|L#C#L|ELtLE
```

This reactor is a bit bigger and more expensive, but is an upgrade from almost
all the reactors in this document. It has the same efficiency as HELC1, can
handle the same fuels as any in the MEMC series, and comes close to matching
the LELH designs for fuel selection.

HEHC2 is superior if you have access to liquid helium.

HEHC2
-----
"High Efficiency, High Cooling, design 2"

* Size: 5x4x5
* Cells: 8
* Cooling: 8100H/t
* Efficiency: 400%
* Heat multiplier: 800%
* Max Base Heat: 126H/t

```
EH HE|HRHRH| H H |HRHRH|EH HE
 LtL |L#C#L|t*G*t|L#C#L| LtL 
 tct |t*G*t|cGcGc|t*G*t| tct 
ELtLE|L#C#L|t*G*t|L#C#L|ELtLE
```

This design is based on HEHC1. Basically, it takes HEHC1, extends it upwards one block, moves the enderium coolers into the new top corners, and uses the added space to add more coolers.

This reactor is strictly superior to all previous reactors in this document: It has at least as good an efficiency as any previous design, and can handle hotter fuels than any previous design. In the default NC configuration, this can handle any low-enriched, non-oxidized fuels, and most oxidized ones as well.

Theoretically, the bottom could be extended in the same way for even more cooling. This might enable the use of oxidized low-enriched fuels that HEHC2 can't handle.