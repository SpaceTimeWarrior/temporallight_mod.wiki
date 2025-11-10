Block Type: Tile Entity-crafter

unpowered texture: ![unpowered texture](https://github.com/SpaceTimeWarrior/temporallight_mod/blob/e83332dfc8f87d309f720d13a94c431cbc3a6ce5/resources/assets/tmpl_lgt/textures/blocks/hypersteelassembler_unpowered.png)  powered texture: ![powered texture](https://github.com/SpaceTimeWarrior/temporallight_mod/blob/e83332dfc8f87d309f720d13a94c431cbc3a6ce5/resources/assets/tmpl_lgt/textures/blocks/hypersteelassembler.png)

Input/output: Redstone signal input,1 fuel slot, 9 input slots, 1 output slot

Additional Hazard: Lightning on craft

Obtaining Crafting Recipe:

Crafting table

> XXX
> 
> X#X -> H
> 
> XRX

X = [[Hypersteel Ingot]] ,  # = [[Magiwood Plank]] R= Redstone comparator ([[Redstone Hypercoil]] 1.7.10 post recipe fix)

H = [[Hypersteel Assembler]] x1

controls:

right click - open GUI

crouch + right click -craft

Recipe Format
> CCC<-F<-min signal, max signal
> 
> CCC->O
> 
> CCC

C = 3x3 crafting grid, F = input Fuel slot, O = the output symbol
min signal/max signal = optional values that determine what signal is required. if blank for min means signal of 1 to max and if blank for max is that there is no upper bound for vanilla(internally it is bounded to 20). if "" are used in recipes with open slots on the left side

known Recipes
Coal to diamond

> " C "<-C<-5,
> 
> "CBC"->D
> 
> " C "

C = coal, B = Coal block, D = Diamond

1.7.10 only- nether star crafting

> qgq<-R<-8,10
> 
> GEG->N
> 
> qbq

q = quartz, g = glowstone , R = Redstone dust , G = Gold ingot E = Enchanting table , b = Blaze rod, N = Nether Star x 2

1.7.10 only [[Death Metal]] crafting

> qrq<-B<-5,
> 
> geg-> D
> 
> qiq

q = quartz, r = [[Redstone Hypercoil]], g = gold ingot, e = emerald, i = Iron Ingot , D = [[Death Metal]]

[[Lightsteel Ingot]] crafting

> " H "<-N<-1,10
> 
> "HBH"->L
> 
> " H "

H = [[Hypersteel Ingot]], B = N= netherite ingot(1.16+)/[[Death Metal]](1.7.10) L= [[Lightsteel Ingot]] x1


