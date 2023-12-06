This page covers the remaining miscellaneous modules in this project:
- `text` (the `Formatter` Class)


### `text.Formatter(output_raw=False, items=('identity','mass','radius','energy','period','pos','vel','acc','time'), vector_pos=True, vector_vel=False, vector_acc = False, engine=None, plotskip=0, c_mass=0)`
Class used to format information about `core.Body` instances to be human readable and in useful units. Primarily used in the info readout in the `core.mplVisual` class.

>[!NOTE]
It is possible to change the default units to convert to by changing lists that are found in the module code (`text.py`).

### Useful Parameters
|Parameter| Required |Type| Description|
|---|---|---| ---|
|`output_raw` | ✕ | `bool` | whether to convert quanities or not. Default:`False`|
|`items` | ✕ | `tuple` | quantities to output to a string Default:`('identity','mass','radius','energy','period','pos','vel','acc','time')`(contains all possible quantities) |
|`vector_pos` | ✕ | `bool` | whether to output position as a magnitude or full vector. Default:`False`|
|`vector_vel` | ✕ | `bool` | whether to output velocity as a magnitude or full vector. Default:`False`|
|`vector_acc` | ✕ | `bool` | whether to output acceleration as a magnitude or full vector. Default:`False`|
|`engine` | ◑ | `core.Engine` | **Reqiured for outputting `time`**. Engine instance the body/ies of interest belong to. Default:`None`|
|`plotskip` | ◑ | `int` | **Reqiured for outputting `period` and `energy`**. effectively the `step_skip_frame` value of a `core.mplVisual` instance. Step used when calculating estimate over the bodies' positions. Default:`1`|
|`c_mass` | ◑ | `base.NumType` | **Reqiured for outputting `period`**. effectively the `major_body` value of a core.mplVisual instance. mass of largest body used when calculating estimate over the bodies' positions and mass. Default:`1`|

### Useful Attributes
|Attribute| Type| Description|
|---|---|---|
| `self.target` |`list`  | target body and index, needs to be assigned a value for valid output. Default:`[None, 0]` |



### Usage
#### `convert(arg=None)`
   - converts either `arg`(a dictionary with keys being in `items` and values as `pint.Quantity` instances), or target body and index into the ideal units, and outputs as a list of `pint.Quantity` instances,
#### `str(Formatter())` or `f'{Formatter()}'`
   - returns a formatted string of the quantities for the target body and index.


### Example:
starting with an engine with an arbitrary number of bodies that has simulated some unknown system:
```python
phys = core.Engine(...)
phys.bodies = (core.Body(...), 
                ...)
```
create a `Formatter` instance and assign a target body and index (here we will look at the first body and the last entry and we are only interested in the position as a vector and time):
```python
>>> info = text.Formatter(items=('identity','pos','time'), vector_pos=True, engine=None)
>>> info.target = [phys.bodies[0], -1]
```
Finally, print the `Formatter` object as a string.
```python
>>> print(str(info))
BodyName
pos: (123.56 m, 789.10 m, 111.213 m)
time: 12.53 a
```
>[!NOTE]
The output units can sometimes be in non standard fractional units, for example a body with a mass equivalent to 0.0123 solar masses will output as 1.23 mM₀.

