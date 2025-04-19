### Create a Positional component using C++

```cpp
  PositionComponent* pos = new PositionComponent(Point p);
  scene->AddComponent("playerPosition", pos);
```

### Create a Position component using Yaml

```yaml
scene:
  type: Gameplay

  entities:
    -
      name: mainPlayer
      components:
        -
          name: positionPlayer
          type: position
          data:
            initial:
              x: 123.0
              y: 123.0


```