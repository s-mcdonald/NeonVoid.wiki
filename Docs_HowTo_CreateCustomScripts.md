# Custom Scripts

## Step 1: Create a `hpp` file for your intended use-cases, available methods are;

Note: you can name your functions anything you like, but you must have the same return type.
```cpp
   std::function<void(Scene* scene)> SceneInitializationScript();
   std::function<void(Scene* scene)> SceneUpdateScriptr();
   std::function<void(Entity* e, Scene* scene)> EntityUpdateScript();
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
            FunctionRegistry::Get().RegisterSceneInitScript("Scene::OnInit", SceneScript::GetLevelOneInitScript());
            FunctionRegistry::Get().RegisterSceneUpdateScript("Scene::OnUpdate", SceneScript::GetLevelOneUpdateScript());
            FunctionRegistry::Get().RegisterEntityUpdateScript("Entity::Cherry::OnUpdate", EntityScript::GetCherryUpdateScript());
```