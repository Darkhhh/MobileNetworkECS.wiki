# Общий принцип

Представляет собой обертку для классов, которая позволяет работать с ними как с обычными сущностями.

# Пример

Допустим есть некоторый комплексный класс, который нужно обернуть в сущность:

```csharp
public class Dummy
{
    public int Health { get; set; }
    public int Damage { get; set; }
        
    public void MoveToAnotherPosition(){ }
}
```

Для того, чтобы это сделать нужно создать новый объект обертки:

```csharp
_ = new EntityWrap<Dummy>(new Dummy(), world);
```

Это создаст новую сущность с компонентом `EntityWrapComponent`, на основе которого, конечно, можно создать фильтр:
```csharp
var filter = new EcsFilter(world).Inc<EntityWrapComponent>().Register();
```

Теперь, при проходе по фильтру, можно получить все сущности-обертки и взаимодействовать с экземплярами классов внутри них:

```csharp
foreach (int entity in filter)
{
    ref var wrap = ref pool.Get(entity);
    if (!wrap.Reference.TryGetAs<Dummy>(out var dummy)) continue;
    dummy.MoveToAnotherPosition();
    dummy.Health = 100;
    dummy.Damage = 12;
}
```