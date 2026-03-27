# Post Processing

Per camera GPU shader effects applied on the GeometryShot output. Everything runs on the GPU so there's zero CPU overhead. All controls are in the Tools tab.

## Available Effects

### Depth of Field (DOF)
Blurs the background based on distance from the focus point. Adjustable focus distance and blur radius. Useful for isolating the car from the background in replay shots.

### Vignette
Darkens the edges of the frame. Adjustable intensity and radius. Gives that classic cinematic look where the center of the frame is brighter.

### Chromatic Aberration
Simulates lens color fringing by offsetting the RGB channels slightly. Low values add subtle realism. High values give a stylized distorted look.

### Film Grain
Adds noise to the image. Adjustable intensity. Simulates the grain you'd see on real film stock. Good for vintage or gritty looks.

### Color Grading

Full color control per camera:

* **Contrast**: Push or flatten the difference between darks and lights
* **Saturation**: Color intensity from desaturated to vivid
* **Brightness**: Overall exposure shift
* **Temperature**: Warm (orange) to cool (blue) shift

## Usage

Open the **Tools** tab in OBS Chase Cam. Each effect has its own section with sliders. Changes apply in real time to the selected camera only. Other cameras keep their own independent settings.

Since these are GPU shaders applied to the GeometryShot, they don't touch the CPU at all. The rendering pipeline handles them as post process passes after the main scene is drawn.

## Per Camera Independence

Every camera has its own post processing stack. You can have one camera with heavy DOF and desaturated colors for a cinematic look, while another camera runs clean with no effects. Settings save with the camera preset.
