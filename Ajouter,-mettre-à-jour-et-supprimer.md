
# Consignes d'utilisation : ajouter, mettre à jour et supprimer

## 1. Pour créer ou insérer une nouvelle entité :

```


```

## 2. Pour créer ou insérer une collection de nouvelles entités :

```


```

## 3. Pour mettre à jour ou modifier une entité :

```
var itemToBeUpdated = new MyCLass()
{
   Id = 1,
   Name = "Ahmed",
   ..........
}
 _repository.UpdateAndSave(itemToBeUpdated );
```



## 5. Pour supprimer une entité :

```
   var itemToBeDeleted = await _repository.GetByIdAsync(id);
   _repository.DeleteAndSave(itemToBeDeleted);

```
## 6. Pour supprimer une collection d'entités :

```
  var listToBeDeleted  = await _repositorySkill.GetAllAsync();
  _repositorySkill.DeleteRangeAndSave(listToBeDeleted);

```