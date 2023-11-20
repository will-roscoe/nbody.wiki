<!-- add description-->
```mermaid

classDiagram
direction RL
   
     class Variable{
         <<base.VarType>>
         +str identity
         +base.NumType record
         +str units
     }
     class HistoricVariable{
         <<base.VarType>>
         +str identity
         +base.Iterable record
         +str units 
     }
 


    class Vector {
        <<base.VectorType>>
        +str identity
        +base.NumType X
        +base.NumType Y
        +base.NumType Z
        +str units 
    }
    class HistoricVector {
        <<base.VectorType>>
        +str identity
        +base.HistoricVariable X
        +base.HistoricVariable Y
        +base.HistoricVariable Z
        +str units 
    } 

    class Body {
        <<core>>
    }


HistoricVector <|-- Vector: subclass of Vector
HistoricVector <.. HistoricVariable: instances @ X, Y, Z
HistoricVariable <|-- Variable: subclass of Variable
Body <.. HistoricVector: instances @ pos, vel, acc
Body <.. Variable: instances @ mass, radius 
```
<!-- add description-->
----


##  `base.Variable(init_var, identity='Variable', units=None)` 
<!-- add description-->
### Attributes:
|Attribute| Type| Description|
|---|---|---|
| `self.record` | `base.NumType` | stores the x-component of the vector. |
| `self.identity` | `str` | identifier |
| `self.units` | `str` |units of the variable |
### Usage
#### `c()`
   - Returns value of `Variable`. 
     - equivalent to `self.record`.


----


## `base.HistoricVariable(init_var,identity='HistoricVariable',units=None)`
<!-- add description-->
### Attributes:
|Attribute| Type| Description|
|---|---|---|
| `self.record` | `list` | stores the current and past values of the variable. |
| `self.identity` | `str` | identifier |
| `self.units` | `str` |units of the variable|
### Usage
#### `c()`
   - Returns latest value of `HistoricVariable`. 
      - equivalent to `self.record[-1]`.
#### `next(next_val)`
   - Stores new current variable value by appending.
      - eqivalent to `self.record.append(next_val)`.
### Indexing
 - Supports numerical indexing but not slicing.

| Index | Returns|
|---|---|
|`'first'`, `'initial'`| initial value of variable|
|`'last'`, `'current'`| last value of variable|
|`'full'`, `'hist'`,`'all'`| all values of variable|
|`'past'`, `'old'`| all values excluding current value of variable|

----




## `base.Vector(li=None,x=None,y=None,z=None)`
<!-- add description-->
### Attributes:
|Attribute| Type| Description|
|---|---|---|
| `self.X` | `base.NumType` | stores the x-component of the vector. |
| `self.Y` | `base.NumType` | stores the y-component of the vector. |
| `self.Z` | `base.NumType` | stores the z-component of the vector. |
| `self.identity` | `str` | identifier |
| `self.units` | `str` |units of the vector components (homogenous across all components) |
### Usage
#### `c(ind=None)`
   - Returns full tuple value of `Variable`. Alternative options for `ind` are:
       * `0` --> x component,
       * `1` --> y component,
       * `2` --> z component.
#### `magnitude()`
<!-- add description-->
#### `unit()`
<!-- add description-->

#### `cross(other)`
<!-- add description-->
### Indexing
<!-- add description-->
----



## `base.HistoricVector(x=None,y=None,z=None,li=None,identity=None,units_v=None)`
<!-- add description-->
### Attributes:
|Attribute| Type| Description|
|---|---|---|
| `self.X` | `base.HistoricVariable` | stores the x-component of the vector. |
| `self.Y` | `base.HistoricVariable` | stores the y-component of the vector. |
| `self.Z` | `base.HistoricVariable` | stores the z-component of the vector. |
| `self.identity` | `str` | identifier |
| `self.units` | `str` |units of the vector components (homogenous across all components) |

### Usage
#### `x()`
<!-- add description-->
#### `y()`
<!-- add description-->
#### `z()`
<!-- add description-->
#### `c(ind=None)`
   - Returns latest value of `HistoricVariable`. 
      - equivalent to `(self.x(), self.y(), self.z())`. Alternative options for `ind` are:
       * `0` --> x component,
       * `1` --> y component,
       * `2` --> z component.
 
#### `next(next_vals)`
<!-- add description-->
> [!NOTE]
> Inherits `magnitude()`, `unit()` and `cross()` from `Vector`, where current value is passed.


### Indexing
<!-- add description-->
## `base.NullVector()`
- returns a `Vector`-similar instance with value `(0,0,0)`.

## Custom Type Definitions
|Type| Included| Description|
|---|---|---|
|`base.NoneType`|`type(None)`| type casted by a `None` object|
|`base.VarType`|`base.Variable`,`base.HistoricVariable`|0/1-Dimensional Scalar-Like Objects|
|`base.VectorType`|`base.Vector`,`base.HistoricVector`|3-Dimensional Array-Like Objects|
|`base.Iterable`|`list`,`tuple`,`numpy.ndarray`| common objects with iterable operations|
|`base.NumType`|`int`,`float`,`numpy.float32`, `numpy.float64`, `Decimal`| common numeric types|