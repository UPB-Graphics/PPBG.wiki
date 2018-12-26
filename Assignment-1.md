# Tema 1 - Depth of Field #

## Description ##

Implement a basic depth-of-field simulation using Framebuffers and screen space processing using the multi-pass rendering technique

## Resources ##
 * General information: https://en.wikipedia.org/wiki/Depth_of_field
 * [Implementing realistic depth of field in OpenGL](http://fileadmin.cs.lth.se/cs/education/edan35/lectures/12dof.pdf)
 * [Depth of Field **DEMO**](https://www.dropbox.com/s/t4e62cry0myyzv4/Depth%20of%20Field%20demo.zip?dl=1)

## Deadline ##

* 22 November 2018 23:59 *(soft deadline)*
* After the soft deadline, penalty is **10 pct/per day** up to a maximum of **50% (100 pct)**

## Tasks ##

 - Create a simple scene for depth-of-field simulation **[10 pct]**
 - Render the scene in an FBO using a custom Render to Target shader **[25 pct]**
   - 1 output texture for diffuse color
   - 1 output texture for world positions
 - Render the FBO output using a full-screen quad **[10 pct]**
 - Update FBO resolution when the screen is resized **[5 pct]**
 - Implement a variable bluring effect for depth-of-field simulation **[80 pct]**
   - compute circle of confusion (blur kernel radius)
   - generate a new blur FBO to store the first pass computation
   - compute the depth-of-field effect using a 2 pass processing model
     - first pass - blur horizontally
	   * `input`: scene FBO
	   * `output`: blur FBO
	 - second pass - blur vertically
	   * `input`: blur FBO
	   * `output`: default framebuffer (screen)
 - Circle of confusion can be computed using the following formula (please see the provided referenced paper)
```cpp
int blurKernelRadius = int(((A * F) / D) * abs((P - D) / (P - F)));
// A - aperture (default value of 20 in provided demo)
// F - focal length (default value of 0.5 in provided demo)
// D - distance to object (in this case each fragment position from a FragmentShader)
// P - distance to focal point (fragment under the mouse position)
```
 - Simulate refocus-time (eye-adaptation) over a short period of time **[30 pct]**
   - Use a formula to simualte the eye adaptation time when focus distance is changed suddenly between far and near focus distances
   - Use some sort of interpolation between the actual `focusDistance` and the `targetFocusDistance` over a certain numer of frames / time interval
   - Target focus distance can be extracted by using a simple `SSBO<float>` and save the focusDistance from the fragment shader
```cpp
ssbo->ReadBuffer(); // required to bring data from GPU to CPU
ssbo->GetBuffer(); // access buffer data
```
 - Allow the user to move the focus point using the mouse position **[10 pct]**
 - Show the focus point on screen by rendering a red circle with the radius of 10 pixeles in screen space around the focus point **[10 pct]**
   - use only shader code (gl_FragCoord and the mouse-position sent as uniform to shader)
 - Add a toggle-key event to enable/disable focus point movement using the mouse **[5 pct]**
 - Add a keyboard input to change increase/decrease `focalLength` and `aperture size` **[5 pct]**
 - Readme + code: **[10 pct]**

#### Total: 200 pct ####

## Bonuses ##
 - Add scene illumination using Phong model in Fragment shader
 - Any other effect that improves the realism of the scene (related to the simulation)
 - Improved eye-adaptation technique (formula, transition animation)

## Project Archive ##

 * make sure you don't include temporary compiled files in the archive
   * right of Solution Explorer → Clean Solution
   * delete `/Visual Studio/obj` and `/Visual Studio/.vs` folder
 * the archive should only contain
   * `/Visual Studio`
   * `/Source`
   * `/Resources`
   * `/libs`
   * `README.txt` - readme for the assignment
