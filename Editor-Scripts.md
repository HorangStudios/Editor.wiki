## Welcome to the Editor Scripts documentation
This documentation will guide you how to use the HorangHill Editor Scripts properly.

Editor script is a way to run scripts directly from the editor. Like some sort of extension/plugin.

### Writing a basic "Hello world" script
To open the editor script, click on the toolbar item with the javascript icon. and then type:

```
debug("Hello, Horanger!");
```

It will write the message in the editor log which can be opened by clicking the console symbol in the editor toolbar.

### Spawning a cube in the scene

```
spawnCube(
0, //X Position
1, //Y Position
0, //Z Position
1, //X Size
1, //Y Size
1, // Z Size
0xff0000 //Color
)
```

This script will spawn a cube with a coordinate of (0, 1, 0), a size of (1, 1, 1) and a red hex color.

### Spawning cube randomly on the scene

```
spawnCube(
Math.floor(Math.random() * 5), //X Position
Math.floor(Math.random() * 5), //Y Position
Math.floor(Math.random() * 5), //Z Position
1, //X Size
1, //Y Size
1, // Z Size
0xff0000 //Color
)
```

This will spawn a cube with a random position between 0 and 5

### Spawning a random cube (random color, size and position)

```
function getRandomColor() {
  var letters = '0123456789ABCDEF';
  var color = '#';
  for (var i = 0; i < 6; i++) {
    color += letters[Math.floor(Math.random() * 16)];
  }
  return color;
}

spawnCube(
Math.floor(Math.random() * 5), //X Position
Math.floor(Math.random() * 5), //Y Position
Math.floor(Math.random() * 5), //Z Position
Math.floor(Math.random() * 5), //X Size
Math.floor(Math.random() * 5), //Y Size
Math.floor(Math.random() * 5), // Z Size
getRandomColor(), //Color
)
```

This will spawn a cube with a completely random properties.