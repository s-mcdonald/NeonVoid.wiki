### Create a Scene using C++

```cpp
  Scene* scene = new Scene(gameEngine.GetPlatform());
  game->AddScene(scene);

  AudioComponent* audio = new AudioComponent("./assets/audio/background.mp3");
  scene->AddComponent("backgroundSound", audio);
```

### Create a Scene using Yaml

```yaml
scene:
  type: Gameplay

  components:
    -
      name: backgroundSound
      type: audio
      data:
        path: "./assets/audio/background.mp3"
        loop: true


```