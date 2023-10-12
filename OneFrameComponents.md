# Общий принцип

Модуль представляет собой готовые шаблоны систем, очищающих все однокадровые компоненты. Под однокадровой компонентой подразумеваются компоненты, которые должны быть очищены перед следующим вызовом `world.Run()`.

# Пример

Допустим, есть некоторая структура, которая отвечает за клавиши пользовательского ввода:

```csharp
private struct OneFrameComponent : IOneFrameComponent
{
    public bool LeftMouseClick;
    public bool RightMouseClick;
    public bool SpaceClick;
}
```

Для объявления системы, автоматически очищающей все компоненты, нужен следующий код:
```csharp
var world = new EcsWorld();
world
    .AddSystem(new OneFrameComponentSystem<OneFrameComponent>())
    .Init();
```

Системы очистки лучше добавлять либо перед всеми остальными системами, либо после них.