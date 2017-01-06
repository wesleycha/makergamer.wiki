It is highly recommended that you host your game on GitHub.

Your Git repo can contain anything you want it to, but it requires:

* `manifest.json` file
* `index.py` or `index.html` file

The `manifest.json` file gives simple information about the project, like the title and description. Here is an example:  

```
{
    "title":"Tetronimo",
    "description":"A game like tetris. It's really cool."
}
```

Your index.py or index.html file is the file that will be run when the user decides to play a game. You can have other, supporting files if you want (sounds, other Python modules, images, separate JavaScript files, etc.)  

See [`wesleycha/squirrel`](https://github.com/wesleycha/squirrel) or [`wesleycha/gravity-flip`](https://github.com/wesleycha/gravity-flip) for examples.