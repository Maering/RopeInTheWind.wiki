### Welcome to the RopeInTheWind wiki!


#### What is A Rope In The Wind ?
>**A Rope In The Wind** was created as part of the @HE-Arc 's numerical algorithms course as individual work. It simply started since I was asking myself "How to simulate a coherent movement between various connected particles?"

#### What does it do ?
It aims to reproduce the interactions between several nodes connected to each other by variable resistance springs evolving in an environment where several forces act on all the nodes such as the wind for example.

#### How does it work ?

##### The nodes
Each of the nodes has a position, an acceleration and a mass as well as a circumference according to their mass.
Two nodes can be connected by a link with some elasticity and initial length, it is in some ways a spring.
The friction forces, attractions and stresses are then calculated if several nodes are connected.

##### The wind

The wind is represented by a set of vectors generated through the perlin noise algorithm and arranged in the grid per cell.

Each of the vectors can exert a force on a node. The wind force vector will be directed at the opposite of the orientation of the object and will affect it more or less greatly according to the wind speed for the cell where the object is located, and the velocity of that object.

It is updated at every physic engine tick in order to simulate a real air flow.

##### Numerical algorithms

###### Verlet integration
  >![](https://wikimedia.org/api/rest_v1/media/math/render/svg/dba52e53901d675d124e625e863968e5e8a8f3da)

###### Explanations

Drag depends on the properties of the fluid and on the size, shape, and speed of the object. One way to express this is by means of the drag equation where :

    FD is the drag force,
    ρ is the density of the fluid,
    v is the speed of the object relative to the fluid,
    A is the cross sectional area, and
    CD is the drag coefficient – a dimensionless number. 0.42 for a half sphere

>![](https://wikimedia.org/api/rest_v1/media/math/render/svg/5b3bf12f95f6d0174755a9248ba34e638cf90310)

###### Constants
  * Air density = 1.29
  * 4 pi = 12.566370614

half spherical object area = 4 * pi * radius * radius

    FORMULA => F = 0.5 * 1.29 * (vObject - vWind)^2 * 0.42 * 4pi*radius^2
    FORMULA => F = 0.2709 * 12.5663 * (vObject - vWind)^2 * radius^2
    FORMULA => F = 3.40421067 * (vObject - vWind)^2 * radius^2

Finally multiply the squared speed by FORMULA to obtain the vector of FD
Please remember that the force MUST be opposed to the direction the object is facing

### Links

Original documentation _(in french)_ : [Report](https://github.com/Maering/RopeInTheWind/wiki/Rapport_miniprojet_algonum.docx)

##### References and sources

* [Verlet](http://lonesock.net/article/verlet.html)
* [Verlet integration](https://en.wikipedia.org/wiki/Verlet_integration)
* [More Verlet](https://www.gamedev.net/articles/programming/math-and-physics/a-verlet-based-approach-for-2d-game-physics-r2714/)
* [MOAR Verlet](https://gamedevelopment.tutsplus.com/tutorials/simulate-tearable-cloth-and-ragdolls-with-simple-verlet-integration--gamedev-519)
* [Air friction](https://en.wikipedia.org/wiki/Drag_equation)
* [Wind calculus](http://hyperphysics.phy-astr.gsu.edu/hbase/airfri2.html#c2)
* [Wind with Perlin noise](https://codepen.io/DonKarlssonSan/post/particles-in-simplex-noise-flow-field)
* [Coding math](https://www.youtube.com/watch?v=3HjO_RGIjCU)
* [Rope properties](http://www.southernropes.co.za/catalogue/physical-rope-properties.html)
* [Canvas optimisations](https://jsperf.com/test-Math.floor-and-math-floor)
