<div align="center">

# Convoy

Conway's Game of Life and seven related rule sets, running fullscreen in Python. Cells change colour as they age, so you can see which parts of a pattern are stable and which have just been born.

[![Play the browser version](https://img.shields.io/badge/Play%20the%20browser%20version-a84b00?style=for-the-badge)](https://anasarfeen123.github.io/arcade/)

<img src="rec1.gif" width="720" alt="The Game of Life running, with cells changing colour as they age">

</div>

## Run it

You need Python 3.8 or newer.

```bash
git clone https://github.com/Anasarfeen123/convoy_gol.git
cd convoy_gol
pip install -r requirements.txt
python main.py
```

## Controls

| Input | Action |
|---|---|
| <kbd>Space</kbd> | Pause or resume |
| <kbd>1</kbd> to <kbd>8</kbd> | Switch rules |
| Click, while paused | Turn a cell on or off |
| <kbd>R</kbd>, while paused | Fill the board with 100 random cells |
| <kbd>C</kbd>, while paused | Clear the board |
| <kbd>Esc</kbd> | Quit |

## The rules

**B** is how many living neighbours bring a dead cell to life. **S** is how many keep a living cell alive.

| Key | Rule | B/S | What it does |
|---|---|---|---|
| <kbd>1</kbd> | Game of Life | B3/S23 | The original |
| <kbd>2</kbd> | HighLife | B36/S23 | Like Life, with a small pattern that copies itself |
| <kbd>3</kbd> | Day & Night | B3678/S34678 | Living and dead cells behave the same way |
| <kbd>4</kbd> | Seeds | B2/S | Every cell dies at once, yet patterns explode outwards |
| <kbd>5</kbd> | Life Without Death | B3/S012345678 | Cells never die |
| <kbd>6</kbd> | Maze | B3/S12345 | Grows winding corridors |
| <kbd>7</kbd> | Replicator | B1357/S1357 | Every pattern copies itself |
| <kbd>8</kbd> | 34 Life | B34/S34 | Cells are born and survive with 3 or 4 neighbours |

## See each one

| | |
|---|---|
| **HighLife**<br><img src="rec2.gif" alt="HighLife"> | **Day & Night**<br><img src="rec3.gif" alt="Day and Night"> |
| **Seeds**<br><img src="rec4.gif" alt="Seeds"> | **Life Without Death**<br><img src="rec5.gif" alt="Life Without Death"> |
| **Maze**<br><img src="rec6.gif" alt="Maze"> | **Replicator**<br><img src="rec7.gif" alt="Replicator"> |
| **34 Life**<br><img src="rec8.gif" alt="34 Life"> | |

## How it's organised

| File | What it does |
|---|---|
| `main.py` | The window, controls and cell ageing |
| `rules.py` | The eight rule sets |
| `board.py` | Builds the board and counts neighbours |
| `gui.py` | An earlier, simpler version of the window |
