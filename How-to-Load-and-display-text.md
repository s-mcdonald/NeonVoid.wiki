### Define the fonts to load in the Yaml file

```yaml
scene:
  type: Gameplay

  fonts:
    -
      name: 28_days_later
      size: 40.0
      path: "./assets/fonts/28DaysLater.ttf"
    -
      name: default
      size: 20.0
      path: "./assets/fonts/default.ttf"

  components:
    -
      name: sceneCompText
      type: text
      data:
        text: "This is the text to display"
        font: 28_days_later
```