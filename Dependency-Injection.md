# Общий принцип

Внедрение зависимостей позволяет упростить код. Обозначение внедряемых полей производится с помощью специальных атрибутов.
Чтобы внедрить поля, нужно вызывать метод `Inject()`.
```csharp
world.Inject().Init();
```
Вызов `Inject()` должен быть до `Init()`.

# EcsPool

Для объявления внедряемого поля используется атрибут `EcsPoolInject`.

```csharp
[EcsPoolInject<HealthComponent>] 
private readonly EcsPool<HealthComponent> _pool = null!;
```

> Важно, чтобы тип в атрибуте и тип внедряемого пула совпадали.

Если пул не был добавлен в мир, то при внедрении, он будет создан.

# EcsFilter

Для объявления внедряемого поля используется атрибут `EcsFilterInject`.

```csharp
[EcsFilterInject] [FilterInc<HealthComponent>] [FilterExc<PositionComponent>]
private readonly EcsFilter _filter = null!;
```

Чтобы DI-контейнер обнаружил фильтр, атрибут `EcsFilterInject` должен быть обязательно. Атрибуты `FilterInc` и `FilterExc` равнозначны следующему коду:
```csharp
_filter.Inc<HealthComponent>().Exc<PositionComponent>();
```

При создании фильтр уже будет зарегистрирован в мире.

По умолчанию `FilterInc` и `FilterExc` поддерживают до 4 типов компонент. Это можно обойти, если реализовать классы по следующему шаблону, в котором уже определить необходимое количество компонент:
```csharp
public class FilterExc<T1,T2,T3,T4> : EcsFilterExcInjectBaseAttribute 
    where T1 : struct 
    where T2 : struct
    where T3 : struct
    where T4 : struct
{
    public override void Bind(IEcsWorld world)
    {
        world.BindPool<T1>().BindPool<T2>().BindPool<T3>().BindPool<T4>();
    }
    public override Type[] GetPoolTypes()
    {
        return new[] {typeof(T1), typeof(T2), typeof(T3), typeof(T4)};
    }
}
```
> Для `FilterInc` обязательно наследование именно `EcsFilterIncInjectBaseAttribute`, а для `FilterExc` – `EcsFilterExcInjectBaseAttribute`.

# Custom

Для объявления кастомного поля:
```csharp
[InjectCustom] 
private UserInterfaceHandler _handler = null!;
```

Также в методе `Inject()` нужно прописать:
```csharp
world.Inject(new UserInterfaceHandler(), ...);
```

> Если во внедряемое поле по типу будет подходить несколько внедряемых объектов, то использован будет последний добавленный в метод `Inject()`.