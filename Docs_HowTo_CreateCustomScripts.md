# Custom Scripts

## Step 1: Create a `hpp` file for your intended use-cases, available methods are;

Note: you can name your functions anything you like, but you must have the same return type.
```cpp
   std::function<void(Scene* scene)> SceneInitializationScript();
   std::function<void(Scene* scene)> SceneUpdateScript();
   std::function<void(Entity* e, Scene* scene)> EntityUpdateScript();
   std::function<void(Entity* e, Scene* scene)> TimerCallbackScript();
```

Example Implementation
```cpp
    std::function<void(Scene* scene)> SceneInitializationScript()
    {
        return[](Scene* scene)
        {
            if (scene->MakeEntity("mainPlayer"))
            {
                // ..
            }
        }
     }
```

Yaml configuration

```yaml

scene:

  ...

  scripts:
    -
      name: sceneOnInit
      type: script
      data:
        bind: "Scene::OnInit"

    -
      name: sceneOnUpdate
      type: script
      data:
        bind: "Scene::OnUpdate"

```

And in your Game code register the functions

```cpp

GetScriptRegistry().RegisterScript("Scene::OnInit", ScriptType::SceneInit, GetLevelOneInitScript());
GetScriptRegistry().RegisterScript("Scene::OnUpdate", ScriptType::SceneUpdate, GetLevelOneUpdateScript());
GetScriptRegistry().RegisterScript("Scene::Timer", ScriptType::SceneUpdate,  GetSceneTimerScript());
GetScriptRegistry().RegisterScript("Entity::OnUpdate", ScriptType::EntityUpdate, GetCherryUpdateScript());

```