Welcome to the AO.GenericRepository.Core wiki!

# I- Usage Guidelines: Queries Get

## 1. Pour obtenir toutes les données :

```
var DataList =  await _repository.GetAllAsync();
```

## 2. Pour obtenir une liste filtrée de données :

```
var DataList =  await _repository.FindAllAsync(e => e.Name.Contains("Ahmed"));
```

## 3. Pour obtenir une liste de données par spécification :

le premier a choisi vous devez déclarer votre spécification avec votre exigence
```
 public class myCustomSpecification: BaseSpecifcation<YourClass>
    {
        public myCustomSpecification(int Id) : base(x => x.Id == Id)
        {
            // si tu aime include des modeles
            // AddInclude(x => x.Obj1);
        }
    }
```

pour obtenier votre resultat il faut utiliser ca syntaxe : 
```
 var result = _repository.FindWithSpecificationPattern(new myCustomSpecification(id)).FirstOrDefault();
```

## 4. Pour obtenir une entité par Id (clé primaire) :
```
var result = await _repository.GetByIdAsync(1);

```

## 5. Pour obtenir une seule entité par n'importe quelle condition/filtre :

```
var result = await _repository.FindAsync(e => e.Name == "Ahmed");

```

## 6. Pour obtenir le nombre d'entités avec ou sans condition :

```
int count =   await _repository.GetCountAsync(); // Count of all
int count =   await _repository.GetCountAsync(e => e.Name= "Ahmed"); // Count with specified condtion

```

# Consignes d'utilisation : ajouter, mettre à jour et supprimer

## 1. Pour créer ou insérer une nouvelle entité :

```


```

## 2. Pour créer ou insérer une collection de nouvelles entités :

```


```

## 3. Pour mettre à jour ou modifier une entité :

```


```


## 4. Pour mettre à jour ou modifier la collection d'entités :

```


```

## 5. Pour supprimer une entité :

```


```
## 6. Pour supprimer une collection d'entités :

```


```


