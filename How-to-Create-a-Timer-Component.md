### Create a Shader component using C++

```cpp
  // Setup vertices
  auto vertices = { 
             0.0,    0.125,   1.0,  0.0,  0.0 
             0.125, -0.125,   1.0,  1.0,  0.0 
             0.125, -0.125,   0.0,  0.0,  1.0 
  };

  // Load the vertex and fragment shaders
  auto vertexPath = "/path/to/vertex-shader.gsl";
  auto fragPath = "/path/to/fragment-shader.gsl";

  auto shaderPgm = RuntimeApi::GetInstance().CreateShader(vertexPath,fragPath);

  auto* shaderComponent = new ShaderComponent(vertices, shaderPgm);
  scene->AddComponent("shaderComp", shaderComponent);
```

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