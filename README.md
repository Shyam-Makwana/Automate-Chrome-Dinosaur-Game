# Automate the Chrome Dinosaur Game

A Python bot that plays the Chrome dinosaur game for you. It watches the screen and jumps over cacti and ducks under birds.

![The bot playing the dinosaur game](https://cdn-images-1.medium.com/max/800/1*kUaj2XZF0R75duI7Lskt2w.gif)

## How it works

1. Takes a screenshot of the screen many times a second with Pillow and turns it to grayscale.
2. Checks two small areas just in front of the dinosaur for dark pixels.
3. If something is in the upper area (a bird), it presses the down arrow. If something is in the lower area (a cactus), it presses the up arrow to jump. The key presses are sent with PyAutoGUI.

The areas it checks are pixel positions set for my screen in `Collision.py`. On your screen you will likely need to change them. `ShowShape.py` draws those areas on a screenshot so you can line them up with the game; turn it on by uncommenting the `draw_shape` lines in `Main.py`.

## How to run it

```bash
pip3 install pyautogui pillow
python3 Main.py
```

You have 3 seconds after starting it to switch to the game (open `chrome://dino` in Chrome). The bot then starts the game and keeps playing. Stop it with Ctrl+C.

## Tech used

Python, PyAutoGUI, Pillow
