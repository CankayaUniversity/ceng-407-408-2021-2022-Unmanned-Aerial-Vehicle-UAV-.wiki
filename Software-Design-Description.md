# MECHANICAL DESIGN
## 1)Conceptual Design 
> ### Reference Design
> There are many types of drone frames. According to competition requirements, a quadcopter having less then 4kg mass will be designed. Based on this requirement as a reference design S-500 frame is selected. Its size is 50cm which means that distance from the edge of one arm to the edge of across arm is 50cm. 
> ![Reference Design](https://u.cubeupload.com/canates13/ilk1.png)
>    
> In this frame generally carbon fiber chassis, arms and legs are used. So, the stress level can be relatively higher than a plastic frame. Cross sectional area of arms should be increased if we want to design a plastic frame. Moreover, legs have a concave structure, but a convex structure will be safer for landing. The chassis have mass reduction spaces, different fastening holes or rails, etc. This type of properties should be specific to the design according to its electronical layout.
> ### New Design
> ![New Design](https://u.cubeupload.com/canates13/ilk2.png)
> ### Exploded New Design
> ![Exploded New Design](https://u.cubeupload.com/canates13/ilk3.png)
> ### Overwiew
> Many changes are done on reference design and at the end a distinctive design is appeared. In this design, arms are improved until stress level decrease to a certain level. Convex legs are designed from beginning. Chassis and the protective parts of the electronics are created according to the electronics which are chosen. Electronics mounting methods are considered.
> ### Arm Design
> ![new Arm design](https://u.cubeupload.com/canates13/4.png)
> 
> The cross-sectional area of the arm is increased to increase second moment of area. While doing this, to avoid highly increase in mass red areas in the figure are evacuated. As a result, in certain conditions, mass didn’t increase as much as stress level is decreased.
>  
> ![refence arm](https://u.cubeupload.com/canates13/son23.png)
> ![new arm](https://u.cubeupload.com/canates13/son22.png)
>   
> In S500 Arm the holes that are used for connection to chassis by using screws were not thru holes and it is a condition that weaken the integrity of the frame. Hence, these holes are designed again as thru holes. 
Inside cavities has fillets on their edges. In S500 fillet radiuses were not enough to dissipate the stress concentration at those points. Thus, fillet radiuses are increased in new design.
S500 design have Leg connections right under the chassis. To get more wide distances between connection points where the legs touch to the ground, leg connections are carried to the arms, and we get advantage of arms improved strength on this situation.
At the motor base of arm where the motor is fastened, inside hole’s wall thickness is increased because while printing the arms, printing done on space, so it couldn’t be completed. However, new design could deal with this problem. Also, strength is increased at that section.
>  
> ![blind hole](https://u.cubeupload.com/canates13/son21.png)
>  
> ### Leg Design
> 
>![leg1](https://u.cubeupload.com/canates13/son20.png)
>
>Mass of the reference leg is nearly equal to the new leg. However, the size and orientation of the leg has been changed. Small size provided more strong structure and convex structure instead of concave structure provided more stable landing capability because of the distance between one leg to the other.
> 
>### Design Stages
> 
>![stage](https://u.cubeupload.com/canates13/son19.png)
> 
> According to FEA results and topology optimization leg is designed stage by stage as shown
## 2) Strength Calculations
> ### Arm 
> 
>![arm](https://u.cubeupload.com/canates13/son18.png)
> 
>Under the certain boundary conditions the maximum equivalent von mises stress of reference arm is equal to 25.7MPa. The yield strength of the PLA filament around 50MPa in the market. According to these data factor of safety F.S.= 1.9.
> 
>![massreference](https://u.cubeupload.com/canates13/son17.png)
> 
> Mass of reference arm under certain printing conditions without supports is 33g
> 
>![arms](https://u.cubeupload.com/canates13/son16.png)
> 
>Under the certain boundary conditions the maximum equivalent von mises stress of new arm is equal to 7.1MPa. The yield strength of the PLA filament around 50MPa in the market. According to these data factor of safety F.S.= 7.
> 
>![masOfArm](https://u.cubeupload.com/canates13/son15.png)
> 
>Mass of reference arm under certain printing conditions without supports is 46g.
>As a result, we can see that F.S. of the arm is increase from 1.9 to 7 which means 268% improvement. At this time the mass is increased from 33g to just 46g which means an only 39% increase.
>### Leg
> 
>![leg](https://u.cubeupload.com/canates13/son14.png)
> 
>While designing a leg, first a coarse design is created. Under certain boundary conditions this designs’ equivalent stress level is 29MPa. Thus, the factor of safety F.S. = 1.7.



