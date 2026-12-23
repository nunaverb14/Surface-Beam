# Surface Beam
Surface Beam is an audio visualizer I built for Hack Club Advent. It took me under 8 hours to make and has some cool features. Just upload an audio file and watch it work its magic.

![Surface Beam](./images/Surface_Beam_Example.png)

## Features
- RGB Circle: The visualizer is a circle of bars that spin as the track plays.
- Fading Background: Gets the audio "volume" (average of all frequencies) and transitions the background from black to white.
- Song Name: The file name is displayed and is the color of the frequency that has changed the most (higher than its average).
- Groovy Canvas: The canvas is skewed to the beat using the audio "volume" (it stays on beat surprisingly well to hi-hats).
- Ghost Bars: These bars flash at the bottom of the canvas to the fastest changing frequencies.
- Adjustable Sliders: These allow you to control how the visualizer looks.

# Sliders
- **Radius**:
Changes the size of the visualizer circle.
  
- **Bars**:
Changes the FFT bin count and the number of bars.

- **Beams**:
Changes how many beams show up at the bottom of the canvas.
