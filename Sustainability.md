# Torque Calculation

# Motor-1

# Knowns 
* Weight= Mass(Gravity is Neglected),
* Denisty of Steel=7.85g/cm^3,
* Denisty of Alluminium=2.7g/cm^3,
* Denisty of Plastic=0.9g/cm^3,

### [1]Length of the base plate(l)=200mm
* ### Breadth of the base plate(b)=300mm
* ### Height of the base plate(h)=5mm
* ### Weight of the base plate
* ### Volume=l×b×h
* ### =0.0003m^3
* ### Weight=Volume*Density of acrylic sheet
* ### =0.0003*1.18
* ### =0.000354 kg

### [2]Length of the bottom leg (l)=10mm
* ### Breadth of the bottom leg(h)=10mm
* ### Height of the bottom leg(h)=20mm
* ### Weight of bottom leg
* ### volume=l×b×h
* ### =0.000002m^3
* ### Weight=Volume*density of acrylic sheet
* ### =0.000002*1.18
* ### =0.00000236 kg

### [3]Length of the middle plate(l)=10mm
* ### Breadth of the upper plate(b)=10mm
* ### Height of the upper leg(h)=20mm
* ### Weight of the upper leg
* ### Volume=0.00008
* ### Weight=Volumexdensity of steel
* ### =0.00008x8.05
* ### =0.00644 kg 
### [4]Length of the middle plate(l)=200mm
* ### Breadth of the middle plate(b)=200mm
* ### Height of the middle plate(h)=5mm
* ### Weight of middle plate
* ### Volume=l×b×h
* ### =0.0002m^3
* ### Weight=Volume×density of acrylic sheet
* ### =0.0002×1.18
* ### =0.000236 kg

### [5]Length of the upper side plate(l)=200mm
* ### Breadth of the upper side plate(b)=200mm
* ### Height of the upper side plate(h)=5mm
* ### Volume=lxbxh=0.0002m^3
* ### Weight=Volumexdensity of acrylic sheet
* ### = 0.0002x1.18
* ### =0.000236 kg

 

### [6]Radius of the barrel=100mm
* ### Height of the barrel=160mm
* ### Weight of the barrel
* ### π×r^2×h=3.14×100×100×160
* ### = 0.005024
* ### Weight=Volume×density of alluminium
* ### =0.005024×2.2 gm\cm^3
* ### =0.0110528

### [7]Length of motor plate=200mm
* ### Breadth of motor plate=200mm
* ### height of motor plate=5mm
* ### V=lbxh=0.0002 m^3
* ### Weight=Volumexdensity of acrylic sheet
* ### =0.0002x1.18
* ### =0.000236 kg
* ### 

### [8]Length of the middle bar=11mm
* ### Breadth of the middle bar=11mm
* ### Height of the middle bar=240mm
* ### Weigth of the middle bar
* ### =l×b×h
* ### =0.00002904×2.7
* ### 0.000078408 kg 

### [9]Length of the outer plate(L)=160mm
* ### Breadth of the outer plate(B)=157mm
* ### Height of the outer plate(H)=5mm
* ### Weight of outer plate
* ### Volume=l×b×h
* ### =0.0001256m^3
* ### Weight=VolumexDensity of acrylic sheet
* ### 0.0001256x1.18
* ###  0.00014256x1.18
* ### 0.000148208 kg

### [10]Radius of wheel inner=140m
* ### Weight of inner wheel
* ### Volume=π×r^2
* ### =3.14×140×140
* ### =0.061544m^3
* ### Weight=Volume×Density of durable plastic
* ### =0.061544×0.9
* ### =0.05538 kg

### [11]Rdaius of the outer wheel=150mm
* ### Weight of the outer wheel
* ### Volume=πr^2
* ###  =3.14×150×150
* ### =0.061544m^3
* ### Weight =Volume×Density of steel
* ### =0.061544×0.9
* ### =0.07065 kg
* ### Weight = volumexdensity of steel
* ### 0.07065x7.85
* ### 0.553896 kg
## Assume the scrap weight is =50g.

# Total Weight
* Weight of base palte + Weight of bottom leg + Weight of upper leg + Weight of middle plate + Weight of upper side plate + Weight of barrel + Weight of motor plate + Weight of middle bar + Weight of outlet plate + Weight of wheel inner + Weight of wheel inner + Weight of wheel outer+weight of rubber plate
=0.000354+0.00000236+0.00644+0.000236+0.0110528+0.000236+0.000078408+0.000148208+0.49542+0.56287+0.6008
=1.69 kg

# Total force on the machine
* Force=Coeffcient of friction × mass × gravity
*  0.2×0.1.69×9.8
=0.3163 kg
=0.3163×9.8
* Force=3.3124 N

* Torque on the motor is
*  Torque=Force × Displacement ×Factor of safety
*  =3.00×0.015×1.5
=00.074529 kg/cm

*  Therefore the torque of the machine is
=0.074529 kg/cm

### Power Calculations
|Component|Quantity|Current|Total Current|
|----|----|----|----|
|Arudino Mega 2560|1|400ma|400×1.2=0.4A|
|300Rpm DC motor|1|300ma|300×1.2=0.36A |
|Ir sensor|2|40ma|40x2=0.080A|


* POWER=9.12 W