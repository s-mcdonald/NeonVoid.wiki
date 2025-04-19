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
      name: backgroundSound                   # required: Any valid label/name
      type: audio                             # required: This must be labeled "audio"
      data:
        path: "./assets/audio/background.mp3" # required: Path to audio
        loop: true                            # optional: default to `true`


```