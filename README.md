# Spline-Geometry-Studio
Interactive 3D spline geometry generator using Catmull-Rom curves, textured ribbon meshes, and extrusion with Three.js and OpenGL.
Spline Geometry Studio
Catmull-Rom Spline & Textured Extruded Ribbon Generator
Objective
Spline Geometry Studio is a graphics application that reads 2D or 3D control points from a TXT file,
generates a smooth Catmull-Rom spline, and creates a textured, extruded ribbon mesh along the
curve. The generated geometry is displayed in an interactive 3D viewport.
Technologies Used
Web Version
HTML, JavaScript, Three.js, WebGL
Native C++ Version
C++17, OpenGL 3.3 Core, GLFW, GLEW, GLM, stb_image, stb_image_write
Features----------
Reads control points from a TXT file.
Generates smooth Catmull-Rom spline curves.
Creates 3D ribbon geometry along the spline.
Supports extrusion height and ribbon width adjustment.
Supports PNG and JPG texture images.
Provides interactive 3D visualization.
Supports closed curves and open curves.
Allows camera orbit and zoom.
Displays mesh statistics.
Supports screenshot export.
Algorithm
1. Input Control Points
The application reads control points from a TXT file. Each point contains X and Y coordinates. An
optional Z coordinate can be used to specify elevation.
Spline Geometry Studio  -  Page 1
Spline Geometry Studio  -  Page 2
2. Catmull-Rom Spline Generation
A Catmull-Rom spline is used to create a smooth curve passing through the control points. The spline
is calculated using the cubic Hermite interpolation formula:
C(t) = h1Pi + h2Pi+1 + h3mi + h4mi+1
where:-P i and P i+1 are control points.-t is the interpolation parameter.-mi and mi+1 are tangent vectors.-k = 0.5 represents standard Catmull-Rom tension.
3. Ribbon Geometry Generation
At each spline sample, the tangent and side vectors are calculated. The ribbon edges are created by
offsetting the spline points using half of the specified ribbon width.
4. Extrusion
The ribbon is extruded to create a 3D mesh. The mesh contains:-Top surface-Bottom surface-Side walls-End caps for open curves
5. Texture Mapping
A texture image is applied to the generated ribbon using UV coordinates. The U coordinate is
calculated based on the normalized arc length of the spline, while the V coordinate represents the width
of the ribbon.
Input File Format
The input TXT file contains control points in the following format:
# Control points: x,y
0,0
2,1
4,0
6,2
8,1
10,0
The optional third column represents elevation:
0,0,0
2,1,0.5
4,0,1
6,2,0.5
8,1,0
At least two valid control points are required.
How to Run
Web Version
1 Open index.html in a web browser.
2 Upload the control points TXT file.
3 Upload a PNG or JPG texture image.
4 Adjust ribbon width, spline resolution, tension, and extrusion height.
5 Click Generate Geometry.
6 View the generated geometry in the 3D viewport.
7 Use the screenshot option to save the output.
The Three.js CDN requires an internet connection.
C++ Version (Linux)
Install the required dependencies:
sudo apt install build-essential cmake libglfw3-dev libglew-dev libglm-dev
Navigate to the project directory and download the stb headers:
cd spline_cpp
wget https://raw.githubusercontent.com/nothings/stb/master/stb_image.h
wget https://raw.githubusercontent.com/nothings/stb/master/stb_image_write.h
Build and run the project:
mkdir build
cd build
cmake ..
make
./spline_studio ../sample_points.txt ../texture.png
The texture argument is optional if the application supports running without a texture.
Windows
1 Install Visual Studio with the C++ development workload.
2 Install GLFW, GLEW, and GLM using vcpkg.
3 Configure the project using CMake.
4 Build and run the application.
Spline Geometry Studio  -  Page 3
Controls (C++ Version)
Control
Action
Left Mouse Button + Drag
Mouse Wheel
Orbit camera
Zoom
W / S
E / Q
Adjust ribbon width
Adjust extrusion height
Z / X
Adjust spline tension
Up / Down Arrow
Adjust spline resolution
C
T
Toggle closed curve
Toggle texture repeat/stretch
F
P
Toggle wireframe
Save screenshot as output.png
Output
The application generates a smooth, textured, extruded 3D ribbon following the Catmull-Rom spline
through the input control points. The generated mesh is displayed in an interactive 3D viewport. The
screenshots below show the web version running with the assignment control points (5 points, 97 spline
samples, 784 vertices, 772 triangles, curve length 14.96) and the procedural road texture.
Figure 1: Main interface with Assignment_Points.txt (5 points) and road.png texture loaded.
Spline Geometry Studio  -  Page 4
Figure 2: Geometry controls - ribbon width, spline resolution, tension, extrusion height, closed curve, texture wrap mode.
Figure 3: Viewport options and actions - grid, axes, spline, control points, wireframe, Generate, Reset, Clear, Screenshot.
Spline Geometry Studio  -  Page 5
Project Structure
Spline-Geometry-Studio/
|
|-- index.html
|-- README.md
|-- sample_points.txt
|-- texture.png
|-- output.png
|
`-- spline_cpp/
    |-- CMakeLists.txt
    |-- main.cpp
    |-- stb_image.h
    |-- stb_image_write.h
    `-- build/
Conclusion
Spline Geometry Studio demonstrates the generation of smooth Catmull-Rom spline curves and the
creation of textured, extruded 3D ribbon geometry using graphics programming. The application
provides interactive controls for modifying the geometry and visualizing the output in a 3D environment
