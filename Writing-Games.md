It is highly recommended that you host your game on GitHub.

Your Git repo can contain anything you want it to, but it requires:

* `manifest.json` file
* `index.py` or `index.html` file

The `manifest.json` file gives simple information about the project. Right now, it's just the title. Here is an example:  

```
{
    "title":"Tetronimo"
}
```

Your index.py or index.html file is the file that will be run when the user decides to play a game. You can have other, supporting files if you want (sounds, other Python modules, images, separate JavaScript files, etc.)  

See [`wesleycha/mg-test-py`](https://github.com/wesleycha/mg-test-py) or [`wesleycha/mg-test-js`](https://github.com/wesleycha/mg-test-js) for examples.