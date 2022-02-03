First thing you gotta do is [download](https://github.com/sqlskid/SkirtFramework/releases) it.

Then you need to create a new project in your favorite Java IDE and add the .jar you downloaded as a library.

Create your package with a class and then extend that class with CoreGame just like this:

`public class Game extends CoreGame {
}`

And after that you should implement methods and create a constructor just like this:

`public Game() {
        super("omg yes my first game", 640, 480, 1, 60);
    }`

`public void update() {}`

`public void render(Graphics2D graphics) {}`

And boom! You can run it!

Basically now you can create anything: Entities, worlds, screens, states