# QuineMaker

Upload an image and get a Quine — a program that, when run, prints its own source — shaped like the image.

Upload a video and get a cyclic Quine: a chain of shaped programs, one per frame. Running a program prints a program shaped like the next frame, and the one after the last frame loops back to the original (a Quine of period N that returns to itself after N runs).

Each program is a rectangle of "header line + data rows (the deflate-compressed layout of all frames) + picture + bootstrap line". Since **the picture comes at the end of the output**, simply streaming the programs leaves the picture on your terminal. There is no limit on the number of frames (videos several minutes long play in full).

```sh
# Example: play a generated s.py
while :; do python s.py > n.py && mv n.py s.py; clear; cat s.py; sleep 0.2; done
```

## Development

```sh
npm test            # unit tests for the generators (requires python3)
npm run serve       # local preview at http://localhost:8000
```
