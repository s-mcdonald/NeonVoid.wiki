
```cpp
  Scene* scene = new Scene(gameEngine.GetPlatform());
  game->AddScene(scene);

  AudioComponent* audio = new AudioComponent("./soundtrack.mp3");
  scene->AddComponent("rainy-day", audio);
```