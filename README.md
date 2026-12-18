# Over the Horizon Shader

A live, fully procedural scene of twin rows of radar receiver poles running to the horizon. It shifts from a red-earth outback sunset to a snowy arctic night with aurora and moon. There are no images, textures or 3D models. Every pixel is worked out from formulas, every frame, in one WebGL fragment shader in [index.html](index.html).

Open `index.html` in any browser with WebGL. Press **Build it** to watch the scene put together one formula at a time.

[Live Demo](https://sam-omalley.github.io/OTH-Shader/)

## How it's built

### Raymarching signed distance fields
Each pixel fires a ray from the camera. The scene is a single function, `scene(p)`, that returns the distance from point `p` to the nearest surface. The ray steps forward by that distance (it can't overshoot) until the distance is close to zero. That point is a hit (`march`).

### Shapes from primitives
- **Ground:** height is `p.y` plus two octaves of value noise and a small mound at each pole base (`groundY`). It is found by iterating a ray–heightfield intersection, not by marching (`groundT`).
- **Pole:** a cylinder is `length(p.xz) − r`, capped top and bottom. The rod, insulator, flanges, base and junction box are cylinders and a box. The cable is two capsules. `min()` joins them, and each part has a material ID (`poleLocal`).
- **Snow caps:** in the arctic, extra rounded cylinders grow on every ledge, with a `sin(angle)` ripple to make them lumpy.
- **Walker:** a figure made of capsules and a sphere (`walker`). It walks out toward the poles, stops and raises a hand to shade its eyes, turns, and walks back. Each foot swings on `sin(φ)`, half a cycle apart from the other, and lifts on `max(0, cos φ)` while it swings forward. The arms swing against the legs, and the body bobs on `cos 2φ`. The phase φ advances with the distance walked, so the feet don't slide. The script runs the walk / stop / turn timeline and passes position, heading and phase to the shader.
- **Footprints:** in the snow, the walker's trail is a row of oval dents, one every stride on each side, half a stride out of step (`footprints`). Each dent darkens the snow toward blue shadow. Far away, where prints would shimmer, they blur into the trail's average shade.

### One pole, repeated
The maths only holds one pole. Space is folded before it is measured (`cellQ`, `poles`):

```
p.x = |p.x| − a                      // mirror: two rows
p.z −= s · clamp(round(p.z/s), 0, n−1)   // wrap: n poles per row
```

### Light
- Diffuse is `max(0, N·L)`. The normal `N` is the gradient of the distance field, taken from four samples using the tetrahedron trick (`nrm`).
- Soft shadows march a second ray toward the light. The shadow is darker the closer that ray passes to a surface: `min(10·h/t)` (`shadow`).
- Specular highlights come from Blinn–Phong. Metal and grazing angles reflect the sky through a Fresnel term `(1 − N·V)⁴`.
- The sun sets as the moon rises on the same bearing, and the light colour blends between them.

### Sky
All of it is built from the ray direction alone (`sky`):
- **Gradient:** colour ramps in elevation, plus `pow(cos θ, k)` glows around the sun and moon.
- **Clouds:** fractal Brownian motion (5 octaves of rotated value noise) projected onto a plane. They are lit by sampling a second time, offset toward the sun.
- **Stars:** a hash in each cell of a grid over angle and height, twinkling with `sin(t)`.
- **Aurora:** three curtains whose lower edge is a sum of sines and noise. Each fades upward exponentially, with noise streaks as rays.
- **Distant hills:** a noise profile against the horizon angle.

### Materials and atmosphere
- Noise mixes red dirt, spinifex tufts and snow. A threshold on noise that rises with the season control `M` decides where snow lies. A finite-difference fbm bumps the surface normal.
- Fog is `1 − e^(−0.0035·t)` toward the horizon sky colour.
- **Heat shimmer:** noise offsets the ray direction just above the horizon. A sky reflected far away acts as a mirage.
- **Snowfall:** three layers of screen-space particles at different scales and speeds. A hash places one flake in some grid cells.
- **The fly:** one bush fly buzzes in front of the lens in the outback (`flies`). Its path is a sum of sines at unrelated frequencies, so the loop never quite repeats. Fast noise jitter makes it dart. Its body is a slightly squashed dark dot, and its wings are a faint wider blur.
- **Thin poles:** poles narrower than a pixel get a soft edge from the ray's nearest miss (cone-ratio antialiasing).
- **Finishing:** exponential tone mapping `1 − e^(−1.4c)`, gamma 2.2, a vignette and dither.

### Extras (off by default)
Four toggles in the Controls panel, each switched on and off through one channel of the uniform `EX`:
- **Radar signal:** five rays fan up from the array, bounce off an ionosphere 150 units up, and come down beyond the horizon, which is how over-the-horizon radar works. Each ray is two 3D line segments. A pixel glows when its view ray passes close to a segment. That distance comes from the closest points between two lines, divided by depth to give an angle (`segGlow`). A pulse travels along each path, and a ring spreads across the ionosphere where it bounces (`signal`).
- **Wildlife:** a red kangaroo hops across the outback and an arctic fox trots across the snow, one fading into the other with the season. Both are capsules and spheres (`roo`, `fox`). The kangaroo's height is `|sin x|`, and it tips forward in the air. The fox's diagonal legs move together.
- **Dust devil:** a funnel of dust, raymarched as a volume inside a bounding cylinder (`dustDevil`). Noise is sampled in coordinates that spin faster near the ground, so the column twists. The column snakes with height and has a dusty skirt at its base. It builds up colour and opacity front to back.
- **Milky Way:** a band around a great circle of the sky. It brightens toward a central bulge, is clumped by fbm, and is split by a dust lane that weaves on a sine (`milkyWay`).

### Build mode and X-ray views
A build value `B` from 0 to 8 drives the stages. Each stage fades in through its own 0–1 factor: ground, one pole, repetition, details, lighting, sky, materials, life. The Controls panel offers:
- **Ray effort:** steps per pixel as a heat map.
- **Surface directions:** normals shown as RGB.
- **Distance slice:** a horizontal cut through the distance field drawn as contour rings.

Sliders change pole height, row gap, spacing and count, the sun bearing and height, and the camera, all live.
