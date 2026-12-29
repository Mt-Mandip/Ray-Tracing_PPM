# RayTracer
<p align = "left">
  A RayTracer is a 3D rendering program or algorithm that builds images by simulating how light rays travel, bounce, bend, and get blocked in a virtual scene. Instead of tracing billions of      rays from every light source in a scene it usually works backward. Firing virtual rays from the camera through each pixel on our screen to see what they hit.<br><br>
  This Raytracer creates a .PPM, Portable Pixmap Image after shooting bouncing and calculating RGB colors for each pixel in the image using C++. It Writes the pixel data row by row as uncompressed raw binary bytes. As it writes raw bytes, reading it is very fast. Its Specially helpful because I'm using python to view the image in Google Colab.<br><br>
  For more info on PPM image format.
  <a href="https://stackoverflow.com/questions/42290419/reading-ppm-format-images" target="_blank" rel="noopener noreferrer">Click Here.</a>
  <br><br>
  Usually Raytracing is done on the GPU with a graphics API such as OpenGL and Vulkan, but my version Runs on the CPU and using for loop it Iterates over all the pixels to calculate its respective RGB values. We shoot rays through each pixel check for intersection, calculate various lighting and shading due to light sources, reflect or refract light as needed and continue the same process until we have our image. My guide and motivation for this project.
  <a href="https://raytracing.github.io/books/RayTracingInOneWeekend.html" target="_blank" rel="noopener noreferrer">eBook: Raytracing in one weekend</a>
  <br><br>
  A Very FUN & Enlightening project. Seeing Formulas and Concepts, learned Years Ago, create beautiful and realistic Images Further increased my appreciation for Past & Current Physician, Mathematicians, Developers and innovators.
</p>

# Output Images
![image alt](https://github.com/Mt-Mandip/Ray-Tracing_PPM/blob/44b05e93b0a5cff330abc470fa427716f13a63b0/Test%20Images/final%20image.png)<br>
<h3 align="center">Scene with multiple point light source rendered via Raytracing</h3>

![image alt](https://github.com/Mt-Mandip/Ray-Tracing_PPM/blob/44b05e93b0a5cff330abc470fa427716f13a63b0/Test%20Images/final%20final%20with%20glass.png)<br>
<h3 align="center">Realistic Reflections & Refractions rendered via Raytracing</h3><br>

Note: My simple explanation is not very effective and can't cover the wonders of graphics programming and raytracing. Please CheckOut the code, links provided and image results for more concrete explanations. Thank You!
