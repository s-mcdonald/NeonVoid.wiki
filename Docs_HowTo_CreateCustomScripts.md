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