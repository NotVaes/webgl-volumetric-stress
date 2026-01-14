VANTAGE_OS (WebGL Raymarching Demo)
VANTAGE is a futuristic, single-file landing page concept featuring a real-time, procedurally generated 3D fractal background. It utilizes raw WebGL and GLSL shaders to render a Power-8 Mandelbulb fractal using raymarching techniques, entirely within a single HTML file.

⚡ Features
Single File Architecture: No build steps, no node_modules, no external assets. The entire 3D engine, UI, and styling are contained in index.html.

Procedural WebGL Core:

Uses a raw GLSL fragment shader to raymarch a distance field.

Implements a custom fractal kernel (Mandelbulb variation).

Real-time lighting calculations (normals derived via gradient sampling).

Performance:

GPU-accelerated rendering.

Includes supersampling logic for sharp edges on high-DPI displays.

Optimized alpha: false WebGL context.

Responsive UI: A "Glassmorphism" interface overlaying the 3D scene.

🚀 Usage
Since this is a standalone file, there is no installation required.

Download the index.html file.

Open it in any modern web browser (Chrome, Firefox, Safari, Edge).

Enjoy the animation.

🧠 How It Works
The Javascript (<script>)
The JavaScript acts as the bridge between the browser and the GPU. It:

Creates a full-screen WebGL canvas.

Compiles the vertex and fragment shaders.

Calculates the Camera Matrix (Position, LookAt, Up vectors).

Passes uniforms (Time, Resolution, Camera Angle) to the shader every frame via requestAnimationFrame.

The Shader (GLSL)
The visual magic happens in the FSHADER_SOURCE variable.

Raymarching: The shader casts a ray for every pixel on your screen. It marches forward until it hits a mathematical surface defined by the kernel function.

The Fractal Kernel:

OpenGL Shading Language

// Simplified logic from the code
b = pow(b, 8.0); // Power 8 iteration (Mandelbulb characteristic)
a = vec3(b*sin(d)*cos(c), b*sin(d)*sin(c), b*cos(d)) + ver;
This math iterates points in 3D space to determine if they belong to the fractal set, creating the complex "alien organic" geometry.

🎨 Customization
You can tweak the visuals by editing the variables inside the <script> tag:

Change Color: In the FSHADER_SOURCE, look for the line: n.x = sin(r1*10.0)*0.5+0.5; (and n.y, n.z). Changing the multipliers here affects the RGB channels based on the fractal's surface depth.

Change Rotation Speed: Modify the ontimer() function:

JavaScript

function ontimer() {
    ang1 += 0.01; // Increase this for faster rotation
    draw();
    // ...
}
Change Zoom/Shape: Modify the len variable (set to 1.6 by default) in the JavaScript variables section.

📄 License
This project is provided as-is. Feel free to use it for educational purposes or as a base for your own creative coding projects.
