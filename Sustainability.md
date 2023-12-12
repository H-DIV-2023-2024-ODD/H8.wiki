# Torque Calculation

# Motor-1

# Knowns 
* Weight= Mass(Gravity is Neglected),
* Denisty of Foam sheet=1g/cm^3,
* Denisty of Acrylic sheet=1.185 g/cm^3,
* Denisty of Alluminium=2.70 g/cm^3,

### [1]Length of the base plate(l)=25cm
* ### Breadth of the base plate(b)=25cm
* ### Height of the base plate(h)=0.4cm
* ### Weight of the base plate
* ### Volume=l×b×h=25x25x0.4=250
* ### Weight=Volume*Density of foam sheet
* ### =250x1=250g


### [2] Length of Under plate[l]=15cm
* ### Breadth of the under plate=15cm
* ### Height of the under plate=0.5cm 
* ### Weight of the under plate
* ### Volume=lxbxh=15x15x0.5=112.5
* ### Weight=Volume*Density of foam sheet
* ### 11.25x1=11.25g

### [3]Length 0f the upper lid=15cm
* ### Breadth of the upper lid=5cm
* ### Height of the upper lid=0.5cm
* ### Weight of the upper lid
* ### Volume=lxbxh=15x5x0.5=37.5
* ### Weight=Volume*Density of foam sheet
* ### 37.5x1=37.5g

### [4]Length of the side plate=15cm
* ### Breadth of the side plate=15cm
* ### Height of the side plate=0.5cm
* ### Volume=lxbxh=15x15x0.5=(112.5)x2=225
* ### Weight= Volume*Density of acrylic sheet
* ### 225*1.118=265.5g

### [5]Length of the motor plate=15cm
* ### Breadth of the motor plate=15cm
* ### Height of the motor plate=0.5cm
* ### Volume=lxbxh=15x15x0.5=(112.5)x2=225
* ### Weight=Volume*density of acrylic sheet
* ### 225*1.18=265.5g

### [6]Radius of barrel=5cm
* ### Height of barrel=10cm
* ### Volume=πr^2h
* ### 3.14x(5)^2x10=785g
* ### Weight=Volume*Density of acrylic sheet
* ### 785*1.18=926.3g

### [7]Length of the upper legs=15.2cm
* ### Breadth of the upper legs=1.8cm
* ### Height of the upper legs=0.3cm
* ### Volume=lxbxh=15x1.8x0.3=(8.1)x2x4=64.8
* ### Weight =Volume*Density of alluminium
* ### 64.8*2.70=174.96g

* ### Total Weight=Weight of base plate + Weight of under plate + Weight of upper lid + Weight of side plate + Weight of motor plate + Weight of barrel + Weight of upper legs
* ### 250+112.5+37.5+265.5+265.5+926.3+174.96=2.03 kg

* ### total force on the machine=
* ### Force =coefficiecient of friction x mass x gravity
* ### =0.2 x 2.03 x 9.8=3.9788kg
* ### 3.9788 x 9.8
* ### Force=38.99N

* ### Torque of the motor is
* ### Torque=Force x Displacement x Factor of safety
* ### 38.99x0.015x1.5=0.877275 kg/cm

### Power Calculations
|Component|Quantity|Current|Total Current|
|----|----|----|----|
|Arudino Mega 2560|1|400ma|400×1.2=0.4A|
|300Rpm DC motor|1|300ma|300×1.2=0.36A |
|Ir sensor|2|40ma|40x2=0.080A|


* POWER=9.12 W