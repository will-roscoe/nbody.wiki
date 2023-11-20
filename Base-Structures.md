The 4 base classes within the this project are the `Variable`, `HistoricVariable`, `Vector`and `HistoricVector`.
```mermaid

classDiagram
direction RL
   
     class Variable{
         <<VarType>>
         +str identity
         +NumType record
         +str units
     }
     class HistoricVariable{
         <<VarType>>
         +String identity
         +Iterable record
         +str units 
     }
 


    class Vector {
        <<VectorType>>
        +str identity
        +NumType X
        +NumType Y
        +NumType Z
        +str units 
    }
    class HistoricVector {
        <<VectorType>>
        +str identity
        +HistoricVariable X
        +HistoricVariable Y
        +HistoricVariable Z
        +str units 
    } 

class Body{
<<CORE>>
}

HistoricVector <|-- Vector: subclass of Vector
HistoricVector <.. HistoricVariable: instances @ X, Y, Z
HistoricVariable <|-- Variable: subclass of Variable
Body <.. HistoricVector: instances @ pos, vel, acc
Body <.. Variable: instances @ mass, radius 
```



