## Measure

* Buscar todas as medidas de uma reação:

**GET** ```http://localhost:3000/api/reaction/:reaction/measures``` 

**Parâmetros:** :reaction = Id de uma reação 

* Adicionar uma nova medida a uma reação:

**POST** ```http://localhost:3000/api/reaction/:reaction/```

**Parâmetros:** :reaction = Id de uma reação  

**Body**: 
``` 
measure: {
   temperature: Number,
   pressure: Number,
   density: Number,
   brix: Number,
   alcoholicContents: Number
} 
```

* Deletar uma medida de uma reação:

**DELETE** ```http://localhost:3000/api/reaction/:reaction/measures/:measure```

**Parâmetros:** :reaction = Id de uma reação e :measure = Id de uma medida 