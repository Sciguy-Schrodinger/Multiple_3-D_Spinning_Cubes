# 🧊 3D Cubes

An interactive 3D visualization built with **OpenGL**, **GLFW**, **GLEW**, and **GLM**.  
Press **Space** to spawn colorful cubes that move, rotate, and scale according to random mathematical functions.

---

## 🎮 Features

- **Real-time 3D rendering** with OpenGL
- **Dynamic cube generation** — press Space to add cubes
- **Random motion** — each cube follows a unique mathematical function (sine, cosine, tangent, exponential, quadratic)
- **Colorful** — each cube has a distinct random color
- **FPS counter** — displayed in the window title
- **Smooth rotation** — cubes spin over time

---

## 🛠️ Technologies Used

- **C++** — core logic
- **OpenGL** — graphics rendering
- **GLFW** — window and input handling
- **GLEW** — OpenGL extension loading
- **GLM** — mathematics for transformations

---

## 🚀 How to Build

### Requirements

Install the dependencies (Ubuntu/Debian):

bash
sudo apt update
sudo apt install libglfw3-dev libglew-dev libglm-dev

## Compile

g++ -o cubes cubes.cpp \
    -lGL -lGLEW -lglfw \
    -lstdc++ -lm -lX11 -lXrandr -lXi

## Run

./cubes

🎮 Controls
Key	Action
Space	Spawn a new cube
Enter	Exit the program

🧠 How It Works

  1.  Cube mesh — a single cube is defined with vertex and color data

  2.  Shader program — vertex and fragment shaders handle rendering

  3.  Projection & View — perspective camera setup

  4.  Cube generation — pressing Space creates a new cube with random movement and scale functions

  5.  Animation — each cube moves according to its assigned function

  6.  Rotation & Scale — cubes rotate and scale over time
