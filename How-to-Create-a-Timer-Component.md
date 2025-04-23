### Create a Timer component using Yaml

```yaml
scene:
  type: Gameplay

  components:
    -
      name: sceneCompTimer
      type: timer
      data:
        delay: 0.0
        repeat: false
        script: "Script::SceneTimer"


```