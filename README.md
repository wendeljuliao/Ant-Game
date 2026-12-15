# Ant-Game

Browser maze game made for a Graph Theory course at UNIFOR. You guide an ant to its cave with the arrow keys while two locusts chase it. Each locust uses Dijkstra's algorithm to find the cheapest path to the ant.

Team: Eduardo Cavalcanti, Pedro Leonardo Torquato and Wendel Julião.

![Game paused, showing each locust's path to the ant](docs/preview.png)

## How it works

- The 16x28 maze becomes a weighted graph. Open floor costs 1, sand costs 2 and walls cost 999, so paths go around them.
- On every frame, each locust runs Dijkstra from its tile to the ant's tile and takes the first step of that path.
- Sand also slows the ant and the locusts to half speed.
- Pausing draws each locust's planned path and shows its total cost.
- You win when the ant reaches the cave and lose if a locust catches it.

## Running

The game uses ES modules, so it needs to be served over HTTP instead of opened as a file:

```bash
npm install
npm start
```

Then open http://localhost:3000.
