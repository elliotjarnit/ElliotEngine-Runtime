# ElliotEngine

A 3D game engine I wrote from scratch in Java. It doesn't use OpenGL or any graphics library. The engine projects and rasterizes every triangle on the CPU, one pixel at a time, then paints the finished frame into a Swing window. The runtime code imports nothing outside the Java standard library.

[Elliot Chess](https://github.com/elliotjarnit/Elliot-Chess) is a complete game built on it.

![The Elliot Chess scene rendered by ElliotEngine, solid on the left and wireframe on the right](docs/solid-vs-wireframe.png)

<sub>Elliot Chess in the engine's solid and wireframe render modes.</sub>

## How a frame is drawn

For every triangle in the scene, the renderer:

1. Transforms the three vertices from object space to world space to camera space using 4×4 matrices. The matrix and vector classes in `Utils/` are hand-written.
2. Projects them onto the screen with a perspective or orthographic projection matrix.
3. Walks the pixels in the triangle's bounding box, tests whether each one is inside the triangle, and interpolates its depth.
4. Writes the pixel into a `BufferedImage` if it is closer than what the z-buffer already holds.

The 2D overlay (text, images, buttons) is drawn on top, and the frame goes to the window.

While rasterizing, the renderer also records which object drew each pixel. `renderer.getObjectAtPoint(x, y)` reads that map, so mouse picking works without casting rays. Elliot Chess uses it to tell which piece or square you clicked.

## Features

- Scenes, cameras, objects and entities you extend with your own classes (`EScene`, `ECamera`, `EObject`, `EEntity`)
- `.obj` model loading for triangulated meshes
- Perspective and orthographic projection, with solid, wireframe or combined render modes
- Mouse picking from the per-pixel object map
- 2D overlay UI with text, images and clickable buttons
- Keyboard and mouse input, including mouse capture for first-person cameras
- A fixed 24-tick-per-second update loop that runs separately from rendering, plus an optional FPS cap
- A startup loading screen and per-platform window setup

## Using it

A game extends `ElliotEngine` and fills in three methods:

```java
public class MyGame extends ElliotEngine {
    private ECamera camera;

    public static void main(String[] args) {
        new MyGame().run();
    }

    @Override
    public void optionSetup() {
        setOption(Options.NAME, "My Game");
        setOption(Options.WINDOW_WIDTH, "800");
        setOption(Options.WINDOW_HEIGHT, "600");
    }

    @Override
    public void setup() {
        camera = new ECamera(new Vector3(0, 2, -10));
        EScene scene = new EScene(); // starts with a ground plane
        scene.addObject(new ECube(new Vector3(0, 5, 10), 5, 5, 5, EColor.CYAN));
        scene.setCamera(camera);
        setScene(scene);
    }

    @Override
    public void loop() { // called 24 times per second
        if (inputManager.isKeyPressed(InputManager.Key.W)) {
            camera.moveForward(0.5);
        }
    }
}
```

`src/test/java/BasicCubeDraw` has a longer demo with fly-around controls, a spinning pyramid and a loaded model. Press `T` there to switch to wireframe and `R` to switch to orthographic projection.

## Building

You need JDK 11 or newer. The Gradle 8.4 wrapper itself runs on JDK 21 or older.

```bash
./gradlew build
```

## Limitations and next steps

Rendering happens on a single CPU thread, so large scenes are slow. The chess scene has over 10,000 triangles and runs at about 5 FPS in an 800×800 window. Triangles with a vertex behind the camera are skipped instead of clipped.

Next on the list are GPU rendering (an OpenCL backend is stubbed out in `Bindings/`), texture mapping, collisions and physics, and sound. The full list is in [`TODO`](TODO).

## License

[GPL-2.0](LICENSE)
