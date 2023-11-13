<h1 style="text-align: center;"><code>nBody</code> Macroscopic Physics Simulation</h1>

The goal of this project is to efficiently simulate the gravitational and kinetic interactions between physical objects and display them in a user friendly interface. The usage of this project is Object Oriented and mean't to be flexible and easy to use.

----
### Required Packages:

`math`, `re`, `datetime`, `decimal`, `multiprocessing` (Built in)

`tqdm`, `numpy`, `matplotlib`, `cycler`, `astroquery`, `astropy`
 
`scipy` is recommended but optional.

----
## Overview
There are 3 main objects which a user would interact with while creating a simulation, these are:
*  ### [**`Body`**]() : Representation of a physical object
*  ### [**`PhysEngine`**]() : Representation of a system of `Body` objects and comuputes the physics.
*  ### [**`Simulation`**]() : Controls the output and the runtime of a `PhysEngine` object.

<h2> A typical script to simulate a box with 4 balls:</h2>

>```python
>balls = (Body(3,(0,-1,1),(0,0.6,-0.01), 0.1, identity='ball1', color='yellow'),
>         Body(3,(0,1,0),(0.2,-0.5,-0.5), 0.1, identity='ball2', color='magenta'),
>         Body(3,(1,0,0),(-0.2,0.1,0.1), 0.1, identity='ball3', color = 'orange'),
>         Body(3,(0,-1,0),(-0.6,0.05,1), 0.1, identity='ball4', color='gold')
>)
>```
>* Here we create an array of our objects as Body instances, containing their unique position and velocity at the start of the simulation, and each has a radius of 0.1 and is assigned a name and color.

>```python
>engine = PhysEngine(dt=0.01)
>engine.attach_bodies(balls)
>```
>* We then initialise a Physics Engine instance with a time interval of 0.01 seconds and put the `bodies` array into the engine.

>```python
>((engine.create_plane(ax, num) for num in (-1.2, 1.2)) for ax in ('x', 'y', 'z'))
>```
>* After that we have generate 6 planes using `PhysEngine().create_plane()` to act as the sides to our box. each side is 1.2 (metres) from the origin.

>```python
>sim = Simulation(name='Balls in a Box', autoscale=False, focus_body=None, focus_range=1.2, body_model='surface')
>```
>* Next we initialise a Simulation instance, which holds the name of the simulation and several parameters pertaining to the style and type of output you will get:
>    * `focus_range=2.2` sets the axes to 1.2, meaning that the axes will only extend to the box.
>    * `body_model='surface'` makes the simulation render a spherical surface with the body radius.

>```python
>sim.start(eval_length=10000, fps=30, frameskip=10, plotskip=10)
>```
>* Lastly we start the simulation by `Simulation().start()`. the arguments of this function define the amount of intervals to evaluate, the speed of the animation and the intervals controlling which frames and points to drop, i.e, `frameskip=2` would drop every second frame so the outputted animation would be 2 times faster.

<details>
<summary><strong>Screenshot of Output:</strong></summary>

<img src="https://github.com/will-roscoe/phys-ug/assets/146133682/bfa62e39-b848-42cf-ac7d-8267162de8c0" width="50%" padding="25%">
</details>
<details>
<summary><strong>Full Code:</strong></summary>


```python
balls = (Body(3,(0,-1,1),(0,0.6,-0.01), 0.1, identity='ball1', color='yellow'),
         Body(3,(0,1,0),(0.2,-0.5,-0.5), 0.1, identity='ball2', color='magenta'),
         Body(3,(1,0,0),(-0.2,0.1,0.1), 0.1, identity='ball3', color = 'orange'),
         Body(3,(0,-1,0),(-0.6,0.05,1), 0.1, identity='ball4', color='gold')
engine = PhysEngine(dt=0.01)
engine.attach_bodies(balls)
((engine.create_plane(ax, num) for num in (-1.2, 1.2)) for ax in ('x', 'y', 'z'))
sim = Simulation(name='Balls in a Box', autoscale=False, focus_body=None, focus_range=1.2, body_model='surface')
sim.start(eval_length=10000, fps=30, frameskip=10, plotskip=10)
```

</details>


----

### About Objects and Types
* There are also several other classes, `Variable`, `HistoricVariable`, `Vector` and `Hisoric Vector` which are classed as having types `VarType` and `VectorType` respectively.

* `NoneType` is defined as the type of `None`

<h2 style="text-align: left;", custom-id='body'>Creating <code>Body</code> Instances</h2>

The `Body` class is the representation of a physical body, like a planet or star or particle. To create a `Body`, you must pass it some parameters:
```python
new_body = Body(mass: Numeric,
                init_pos: list | tuple,
                init_vel: list | tuple=(0,0,0),
                radius: Numeric = 0,
                bounce: Numeric = 0.999,
                color: str= None,
                identity:str = None):
```

 - `init_pos` and `init_vel` must be passed a **list or tuple or Vector Object** with 3 values representing the cartesian components x,y,z in **m** and **ms^-1**.

 - `mass` is required and should be passed as a **numeric**, representing the total mass of the body in **kg**.

> - `radius` is an optional parameter, and if left as `None`, the object will not have collision dectection with other bodies or physical bounds. The units for `radius` is **m**.
> - `identity` is also optional, and defines what the label is for the body in the output. It must be passed a **string**. If left as `None`, a placeholder name will be created.
>


<h2 style="text-align: left;",custom-id='physeng'>The <code>PhysEngine</code> Instance</h2>

A `PhysEngine` instance computes and evaluates the attibutes of a set of bodies, and computes the next attributes taking into account the rest of the bodies in the instance.

To create a `PhysEngine` you can pass it a time interval, `dt`, or leave it as default.
```python
phys = PhysEngine(dt: int | float = 1, 
                  checking_range = int = 3):
```
You must then load the bodies using the function: 
```python
phys.attach_bodies(new_bodies:list | tuple) 
    #you must pass the bodies in a list or tuple.
```
>Optionally, you can create some infinite planes parallel to a plane by passing:
>```python
>phys.create_plane(self, const_axis='z', const_val = 0)
>```
>or induce a global accelerations by passing:
>```python
>phys.create_acceleration(accel_vector: tuple | list | VectorType)
>```
>or make bodies relative to a body by passing:
>```python
>phys.make_relative_to(target_body: Body)
>```
At this point, the `PhysEngine` instance is fully prepared to compute the trajectories of the bodies it was passed, which can be done using `phys.evaluate()` for as many steps as neccesary, however it works best to use the `Simulation` class to output the product to a graphical interface.

<h2 style="text-align: left;", custom-id='simul'>Creating and Using a <code>Simulation</code> Instance</h2>

A `Simulation` instance enables a user to run a `PhysEngine` easier and output an interactive GUI of the bodies' trajectories through `matplotlib`. There is only one required argument to pass to a `Simulation` instance, which is the `PhysEngine` containing the `Body` instances.
```python
sim = Simulation(name: str = 'Nbody Simulation',
                engine: PhysEngine|NoneType = None,#REQUIRED
                focus_body: Body|NoneType = None,
                focus_range: int|float = 0.5,
                autoscale: bool = True,
                show_grid: bool = True, 
                show_shadows: bool = False,
                show_acceleration: bool = False,
                show_velocity: bool = False,
                vector_size: int|float = 1,
                labelling_type: str = 'legend',
                body_model: str = 'dots',
                guistyle: str = 'default',
                ) -> None:
```
> The optional arguments are as follows:
>   | Argument    | Type  | Default        | Description |
>   | ----------- | ---- |----------- | ----------- |
>   | `name`| `str` | `'Nbody Simulation'`|Name of the Simulation or set of Bodies.|
>   | `focus_body`| `Body` or `NoneType` | `None`|Body to keep in centre of view.|
>   | `focus_range`| `int` or `float` | `0.5`| Distance to render to from location of `focus_body`.|
>   | `autoscale`| `bool` |`True`|whether or not to just autoscale axes, overrides most view options.|
>   | `show_grid`| `bool` |` True`|toggles grid visibility.|
>   | `show_shadows`|`bool` | `False`|toggles whether to plot a 2d projection on the xy plane.|
>   | `show_acceleration`| `bool` | `False`|toggles whether to draw acceleration vectors.|
>   | `show_velocity`| `bool` | `False`|toggles whether to draw velocity vectors.|
>   | `vector_size`| `int` or `float` | `1`|scalar multiplier of above vectors.|
>   | `labelling_type`| `str` | `'legend'`|either `'legend'` or `'label'`or `None`, defines whether to label the points, create a legend, or none.|
>   | `body_model`| `str` | `'dots'`|either `'dots'`, `'wireframe'` or `'surface'`, defines how to draw bodies with nonzero radii as a dot, or spherical surface.|
>   | `guistyle`| `str` | `'default'`|either `'default'` or `'dark'`, controls gui theming.|

After creating an instance, we can run the simulation and output the result using:
```python
sim.start(self,
            frames: int = None,
            interval: int|float = None,
            duration: int|float =None,
            fps: int|float=None):
```
you must pass two or more of the functions arguments, where `interval` is in seconds.