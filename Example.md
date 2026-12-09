# Example

> This is a *more-or-so* complete example of all main features of PGE.

## Main class
```java
// These imports are important! Always import processing.sound.* or otherwise Processing will complain!
import processing.sound.*;
import de.enwaffel.pge.*;

void setup() {
    // Use PGE's renderer if you want to control the window's transparency
    size(1280, 720, Game.RENDERER);
    
    // ! IMPORTANT ! This sets PGE up
    Game.init(this, "");
    // This methods changes the scene
    Game.changeScene(new MainScene());
}

// Always call Game.step() in the draw function
// The try-catch is not necessary but good to have
void draw() {
    try {
        Game.step();
    } catch (Throwable e) {
        e.printStackTrace();
    }
}

// Have the Processing's input event callbacks forward to PGE

void mousePressed() {
    Game.mousePressed();
}

void mouseReleased() {
    Game.mouseReleased();
}

void keyPressed() {
    Game.keyPressed();
}

void keyReleased() {
    Game.keyReleased();
}

void mouseWheel(MouseEvent event) {
    Game.mouseWheel(event);
}
```

## MainScene class
```java
import de.enwaffel.pge.*;
import de.enwaffel.pge.particle.*;

class MainScene extends Scene {

    @Override
    public void enable() {
    }

    @Override
    public void step(float delta) {
        super.step(delta);
    }

    @Override
    public void disable() {
    
    }

}
```