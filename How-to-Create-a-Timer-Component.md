### Create a Timer component using Yaml

Simply define a user defined script as `void TimeCallback(void)` and register the script with the application

```cpp
GetScriptRegistry().RegisterSceneInitScript("Scene::SceneTimer", SceneScript::GetSceneTimerScript());
```

```yaml
scene:
  type: Gameplay

  components:
    -
      name: sceneCompTimer
      type: timer
      data:
        bind: "Scene::SceneTimer"

```