## Reaction

* Buscar todas as reações:

**GET** ```http://localhost:3000/api/reaction/``` 

* Adicionar uma nova reação:

**POST** ```http://localhost:3000/api/reaction/``` 

**Body**: 
``` 
reaction: {
   title: String,
   volume: Number
} 
```
* Atualizar uma reação:

**PUT** ```http://localhost:3000/api/reaction/:reaction```

**Parâmetros:** :reaction = Id de uma reação 

**Body:** 
``` 
reaction: {
   title: String,
   volume: Number
} 
```

* Deletar uma reação:

**DELETE** ```http://localhost:3000/api/reaction/:reaction```

**Parâmetros:** :reaction = Id de uma reação 

**Body:** 
``` 
reaction: {
   title: String,
   volume: Number
} 
```