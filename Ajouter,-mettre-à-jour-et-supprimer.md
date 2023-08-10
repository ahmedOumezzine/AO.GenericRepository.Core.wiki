
# Consignes d'utilisation : ajouter, mettre à jour et supprimer

## 1. Pour créer ou insérer une nouvelle entité :

```
var itemToBeCreated = new MyCLass()
{
   Name = "Ahmed",
   ..........
}

_repository.AddAndSave(itemToBeCreated);

```

## 2. Pour créer ou insérer une collection de nouvelles entités :

```
List<MyCLass> listToBeCreated = new List<MyCLass>()
{
   new MyCLass(){},
   new MyCLass(){},
}

_repositorySkill.AddRangeAndSave(listToBeCreated);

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



## 4. Pour supprimer une entité :

```
   var itemToBeDeleted = await _repository.GetByIdAsync(id);
   _repository.DeleteAndSave(itemToBeDeleted);

```
## 5. Pour supprimer une collection d'entités :

```
  var listToBeDeleted  = await _repositorySkill.GetAllAsync();
  _repositorySkill.DeleteRangeAndSave(listToBeDeleted);

```