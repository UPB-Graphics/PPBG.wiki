# Tema 1 - Depth of Field #

## Description ##

```
Implement a basic depth-of-field simulation using Framebuffers and screen space processing using the multi-pass rendering technique
```
## Resources ##
 * General information: https://en.wikipedia.org/wiki/Depth_of_field
 * [Implementing realistic depth of field in OpenGL](http://fileadmin.cs.lth.se/cs/education/edan35/lectures/12dof.pdf)
`
## Tasks

 - Create a simple scene for depth-of-field simulation **[10 pct]**
 - Render the scene in an FBO using a custom Render to Target shader **[30 pct]**
   - 1 output texture for diffuse color
   - 1 output texture for world positions
 - Render the FBO output using a full-screen quad **[10 pct]**
 - Update FBO resolution when the screen is resized **[5 pct]**
 - Implement a the variable bluring effect for depth-of-field simulation **[80 pct]**
   - compute circle of confusion (blur kernel radius)
   - generate a new blur FBO to store the first pass computation
   - compute the blur effect using a 2 steps processing model
     - first step - blur horizontally
	   * `input`: scene FBO
	   * `output`: blur FBO
	 - second step - blur vertically
	   * `input`: blur FBO
	   * `output`: default framebuffer (screen)
 - Simulate refocus-time (eye-adaptation) over a short period of time **[25 pct]**
   - Use a formula to simualte the eye adaptation time when focus distance is changed suddenly between far and near
   - Use some sort of linear interpolation between the actual `focusDistance` and the `targetFocusDistance` over a certain numer of frames / time interval
 - Allow the user to move the focus point using the mouse position **[10 pct]**
 - Show the focus point on screen by rendering a red circle with the radius of 10 pixeles in screen space around the focus point **[10 pct]**
   - use only shader code (gl_FragCoord and the mouse-position sent as uniform to shader)
 - Add a toggle-key event to enable/disable focus point movement using the mouse **[5 pct]**
 - Add a keyboard input to change increase/decrease focalLength and aperture size **[5 pct]**
 - Readme: **[10 pct]**

#### Total: 200 pct ####

### Bonuses ###
 - Add scene illumination using Phong model in Fragment shader
 - Any other effect that improves the realism of the scene
 - Better eye-adaptation technique (formula, transition animation)

