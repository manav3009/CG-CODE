# CG-CODE (Computer Graphics Algorithms in C++ & OpenGL)

A collection of Computer Graphics practical implementations in **C++** using **OpenGL / GLUT** (`<GL/glut.h>`).

## Programs Included
- `DDA line.txt` — Digital Differential Analyzer (DDA) line drawing algorithm
- `Breshnam line.txt` — Bresenham's line drawing algorithm
- `Breshnam circle.txt` — Bresenham's circle drawing algorithm
- `2D transformation.txt` — 2D geometric transformations (translation, scaling, rotation, etc.)
- `flood and boundary fill.txt` — Flood fill and boundary fill polygon filling algorithms
- `cohen surtherland polygon clipping method.txt` — Cohen-Sutherland clipping algorithm
- `Bezier Curve.txt` — Bezier curve generation
- `Koch Curve.txt` — Koch snowflake/fractal curve generation
- `Animation.txt` — OpenGL 2D animation example

## How to Run
Rename/save any `.txt` file with a `.cpp` extension and compile with OpenGL/GLUT libraries:
```bash
g++ program.cpp -lGL -lGLU -lglut -o program
./program
```
