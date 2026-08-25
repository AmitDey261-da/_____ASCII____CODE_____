# Rotating 3D ASCII Donut in Python

This project renders a continuously rotating **3D donut, also called a torus**, directly inside a terminal using Python and ASCII characters.

The program does not use an image, video, graphics engine, or external library. Instead, it calculates thousands of points on the surface of a torus, projects those 3D points onto a 2D terminal screen, calculates the brightness of each visible point, and prints a suitable ASCII character.

---

## Preview of the concept

The program follows this process:

```text
Create points on a 3D torus
            ↓
Rotate the points using angles A and B
            ↓
Project the 3D points onto a 2D screen
            ↓
Keep only the nearest visible points
            ↓
Convert brightness into ASCII characters
            ↓
Print the frame and repeat
```

A brighter part of the donut uses a character such as `#`, `$`, or `@`. A darker part uses a character such as `.`, `,`, or `-`.

---

## Features

- Renders a torus inside the terminal
- Creates a 3D appearance using perspective projection
- Rotates the donut horizontally and vertically
- Uses a depth buffer to hide points behind the visible surface
- Simulates lighting with different ASCII characters
- Works on Windows, Linux, and macOS terminals
- Uses only Python's standard library

---

## Requirements

- Python 3.8 or later
- A terminal that supports ANSI cursor positioning

No third-party Python package is required.

The program imports only these built-in modules:

```python
import math
import os
import time
```

| Module | Purpose |
|---|---|
| `math` | Provides sine and cosine functions for the 3D calculations |
| `os` | Clears the terminal on Windows, Linux, and macOS |
| `time` | Adds a short delay between animation frames |

---

## Project structure

```text
ascii-donut/
├── donut.py
└── README.md
```

Save the Python program as `donut.py` and place this README in the same folder.

---

## How to run the project

### 1. Check that Python is installed

Open Command Prompt, PowerShell, Windows Terminal, or a terminal and run:

```bash
python --version
```

If `python` is not recognized, try:

```bash
python3 --version
```

### 2. Open the project folder

Example on Windows:

```bash
cd C:\path\to\ascii-donut
```

Example on Linux or macOS:

```bash
cd /path/to/ascii-donut
```

### 3. Run the program

On Windows:

```bash
python donut.py
```

On Linux or macOS:

```bash
python3 donut.py
```

### 4. Stop the animation

Press:

```text
Ctrl + C
```

---

# Complete Python code

```python
import math
import os
import time

A = 0
B = 0

while True:
    z = [0] * 1760
    b = [" "] * 1760

    for j in range(0, 628, 7):
        for i in range(0, 628, 2):
            c = math.sin(i)
            d = math.cos(j)
            e = math.sin(A)
            f = math.sin(j)
            g = math.cos(A)
            h = d + 2
            D = 1 / (c * h * e + f * g + 5)
            l = math.cos(i)
            m = math.cos(B)
            n = math.sin(B)

            t = c * h * g - f * e

            x = int(40 + 30 * D * (l * h * m - t * n))
            y = int(12 + 15 * D * (l * h * n + t * m))

            o = x + 80 * y

            N = int(
                8
                * (
                    (f * e - c * d * g) * m
                    - c * d * e
                    - f * g
                    - l * d * n
                )
            )

            if (
                22 > y
                and y > 0
                and x > 0
                and 80 > x
                and D > z[o]
            ):
                z[o] = D
                b[o] = ".,-~:;=!*#$@"[max(N, 0)]

    os.system("cls" if os.name == "nt" else "clear")

    print("\x1b[H")

    for k in range(1760):
        end = "\n" if k % 80 == 79 else ""
        print(b[k], end=end)

    A += 0.04
    B += 0.02

    time.sleep(0.03)
```

---

# Step-by-step explanation

## Step 1: Import the required modules

```python
import math
import os
import time
```

- `math.sin()` and `math.cos()` calculate the circular and rotational positions.
- `os.system()` clears the previous terminal frame.
- `time.sleep()` controls the animation speed.

---

## Step 2: Create the rotation angles

```python
A = 0
B = 0
```

`A` and `B` control the orientation of the donut.

- `A` rotates the donut around one axis.
- `B` rotates the donut around another axis.

Both start at zero. Their values increase after every rendered frame, which makes the donut appear to rotate.

---

## Step 3: Start the animation loop

```python
while True:
```

The `while True` loop creates an endless animation.

For every loop iteration, the program:

1. Creates a new blank frame.
2. Calculates the torus points.
3. Projects the points onto the terminal.
4. Prints the completed frame.
5. Changes the rotation angles.
6. Waits briefly before drawing the next frame.

Use `Ctrl + C` to stop the loop.

---

## Step 4: Create the depth buffer and screen buffer

```python
z = [0] * 1760
b = [" "] * 1760
```

The terminal frame is treated as a grid containing:

```text
80 columns × 22 rows = 1760 positions
```

### Screen buffer: `b`

The `b` list stores the character shown at each screen position.

Initially, every position contains a space:

```python
b = [" "] * 1760
```

After the calculations, some spaces are replaced by visible ASCII characters.

### Depth buffer: `z`

The `z` list stores the depth of the nearest calculated point at each screen position.

```python
z = [0] * 1760
```

This prevents a point on the back of the donut from overwriting a closer point on the front.

This technique is commonly called a **Z-buffer** or **depth buffer**.

---

## Step 5: Generate points around the torus

```python
for j in range(0, 628, 7):
    for i in range(0, 628, 2):
```

A torus contains two circular directions:

- `i` moves around the circular tube of the donut.
- `j` moves around the large central ring.

The approximate value `628` represents a full circle when interpreted as hundredths of radians because:

```text
2π ≈ 6.28 radians
```

### Important angle note

Your supplied code passes `i` and `j` directly into `sin()` and `cos()`. Python's trigonometric functions expect radians. A more conventional version converts the integer loop values into radians:

```python
theta = i / 100
phi = j / 100

c = math.sin(theta)
d = math.cos(phi)
f = math.sin(phi)
l = math.cos(theta)
```

That version samples approximately `0` to `6.28` radians and normally produces a smoother, more predictable donut.

---

## Step 6: Calculate reusable trigonometric values

```python
c = math.sin(i)
d = math.cos(j)
e = math.sin(A)
f = math.sin(j)
g = math.cos(A)
l = math.cos(i)
m = math.cos(B)
n = math.sin(B)
```

The program stores repeated sine and cosine calculations in short variables so the formulas remain compact.

| Variable | Calculation | Meaning |
|---|---|---|
| `c` | `sin(i)` | Position around the donut tube |
| `d` | `cos(j)` | Position around the central ring |
| `e` | `sin(A)` | Rotation component for angle A |
| `f` | `sin(j)` | Position around the central ring |
| `g` | `cos(A)` | Rotation component for angle A |
| `l` | `cos(i)` | Position around the donut tube |
| `m` | `cos(B)` | Rotation component for angle B |
| `n` | `sin(B)` | Rotation component for angle B |

The short variable names come from compact versions of the famous ASCII donut algorithm. Longer names can make the code easier to learn and maintain.

---

## Step 7: Define the torus radius

```python
h = d + 2
```

The value `2` controls the distance between the center of the torus and the center of its tube.

Conceptually:

```text
h = major radius + circular offset
```

Changing this value changes the size of the hole:

```python
h = d + 1.5  # Smaller central radius
h = d + 2.5  # Larger central radius
```

---

## Step 8: Calculate inverse depth

```python
D = 1 / (c * h * e + f * g + 5)
```

`D` represents inverse distance from the viewer.

- A larger `D` means the point is closer.
- A smaller `D` means the point is farther away.

The `+ 5` moves the donut away from the virtual camera. Without a suitable distance, the projection could become extremely large or involve division by a value close to zero.

---

## Step 9: Apply 3D rotation

```python
t = c * h * g - f * e
```

`t` is an intermediate rotated coordinate. It combines the torus position with rotation angle `A` and is reused during the screen projection.

The program is effectively applying rotation transformations to every calculated 3D point before displaying the point.

---

## Step 10: Project the 3D point onto the 2D terminal

```python
x = int(40 + 30 * D * (l * h * m - t * n))
y = int(12 + 15 * D * (l * h * n + t * m))
```

The formulas convert a rotated 3D point into 2D terminal coordinates.

### Horizontal coordinate

```python
x = int(40 + ...)
```

- `40` places the center halfway across an 80-column terminal.
- `30` controls the horizontal scale.

### Vertical coordinate

```python
y = int(12 + ...)
```

- `12` places the donut near the vertical center.
- `15` controls the vertical scale.

The horizontal and vertical scales differ because terminal characters are usually taller than they are wide. Using separate scale values helps the donut look round rather than stretched.

---

## Step 11: Convert 2D coordinates into a list index

```python
o = x + 80 * y
```

The screen is conceptually two-dimensional, but `b` and `z` are one-dimensional lists.

The index formula is:

```text
index = x + screen_width × y
```

For example, if:

```text
x = 10
y = 5
screen width = 80
```

then:

```text
o = 10 + (80 × 5)
o = 410
```

Therefore, the screen position `(10, 5)` is stored at index `410`.

---

## Step 12: Calculate surface brightness

```python
N = int(
    8
    * (
        (f * e - c * d * g) * m
        - c * d * e
        - f * g
        - l * d * n
    )
)
```

`N` represents the brightness of the torus surface at the current point.

The equation considers:

- The direction in which the surface is facing
- The current rotation
- The direction of the simulated light

A surface facing the light receives a larger brightness value. A surface facing away receives a smaller or negative value.

---

## Step 13: Check visibility and depth

```python
if (
    22 > y
    and y > 0
    and x > 0
    and 80 > x
    and D > z[o]
):
```

The condition performs two jobs.

### Screen-boundary check

```python
22 > y
y > 0
x > 0
80 > x
```

These checks make sure the point is inside the 80 × 22 drawing area.

### Depth check

```python
D > z[o]
```

This checks whether the new point is closer to the viewer than the point currently stored at that position.

If the new point is closer, the program replaces the older point.

---

## Step 14: Save the point and select an ASCII character

```python
z[o] = D
b[o] = ".,-~:;=!*#$@"[max(N, 0)]
```

First, the depth buffer is updated:

```python
z[o] = D
```

Then the brightness value selects a character from:

```text
.,-~:;=!*#$@
```

The characters move approximately from darker to brighter:

```text
Dark                                 Bright
. , - ~ : ; = ! * # $ @
```

`max(N, 0)` prevents a negative brightness value from being used as a negative string index.

### Safer character indexing

If a modified lighting formula produces an index larger than the character string, use:

```python
shades = ".,-~:;=!*#$@"
brightness_index = min(max(N, 0), len(shades) - 1)
b[o] = shades[brightness_index]
```

This protects against both negative and excessively large indexes.

---

## Step 15: Clear the previous frame

```python
os.system("cls" if os.name == "nt" else "clear")
```

The command depends on the operating system:

- Windows uses `cls`.
- Linux and macOS use `clear`.

This removes the previous frame before the next one is shown.

---

## Step 16: Move the terminal cursor to the top

```python
print("\x1b[H")
```

`\x1b[H` is an ANSI escape sequence that moves the cursor to the home position, normally the top-left corner of the terminal.

A cleaner version avoids adding an extra newline:

```python
print("\x1b[H", end="")
```

---

## Step 17: Print the screen buffer

```python
for k in range(1760):
    end = "\n" if k % 80 == 79 else ""
    print(b[k], end=end)
```

The program prints every character stored in `b`.

A new line is printed after every 80 characters:

```python
k % 80 == 79
```

This converts the one-dimensional list back into an 80-column display.

### Simpler printing alternative

The whole frame can also be assembled and printed at once:

```python
frame = "\n".join(
    "".join(b[row : row + 80])
    for row in range(0, 1760, 80)
)
print(frame)
```

Printing a complete frame at once can reduce terminal flickering.

---

## Step 18: Change the rotation angles

```python
A += 0.04
B += 0.02
```

These changes rotate the donut for the next frame.

Because `A` changes faster than `B`, the torus rotates at different speeds around the two axes.

Examples:

```python
A += 0.02
B += 0.01
```

This produces slower rotation.

```python
A += 0.08
B += 0.04
```

This produces faster rotation.

```python
A += 0.00
B += 0.03
```

This stops rotation around one axis while maintaining rotation around the other.

---

## Step 19: Control the frame rate

```python
time.sleep(0.03)
```

The program waits approximately 0.03 seconds between frames.

The theoretical maximum frame rate is approximately:

```text
1 ÷ 0.03 ≈ 33 frames per second
```

Actual performance also depends on the time required for calculations and terminal output.

Examples:

```python
time.sleep(0.10)  # Slower animation
```

```python
time.sleep(0.01)  # Faster animation
```

---

# Recommended learning version

The following version uses descriptive names, converts the sampled angles to radians, clamps the brightness index, prints each frame in one operation, and handles `Ctrl + C` cleanly.

```python
import math
import os
import time

SCREEN_WIDTH = 80
SCREEN_HEIGHT = 22
SCREEN_SIZE = SCREEN_WIDTH * SCREEN_HEIGHT
SHADES = ".,-~:;=!*#$@"

rotation_a = 0.0
rotation_b = 0.0

try:
    while True:
        depth_buffer = [0.0] * SCREEN_SIZE
        screen_buffer = [" "] * SCREEN_SIZE

        for phi_value in range(0, 628, 7):
            phi = phi_value / 100

            for theta_value in range(0, 628, 2):
                theta = theta_value / 100

                sin_theta = math.sin(theta)
                cos_theta = math.cos(theta)
                sin_phi = math.sin(phi)
                cos_phi = math.cos(phi)

                sin_a = math.sin(rotation_a)
                cos_a = math.cos(rotation_a)
                sin_b = math.sin(rotation_b)
                cos_b = math.cos(rotation_b)

                circle_distance = cos_phi + 2

                inverse_depth = 1 / (
                    sin_theta * circle_distance * sin_a
                    + sin_phi * cos_a
                    + 5
                )

                rotated_value = (
                    sin_theta * circle_distance * cos_a
                    - sin_phi * sin_a
                )

                screen_x = int(
                    40
                    + 30
                    * inverse_depth
                    * (
                        cos_theta * circle_distance * cos_b
                        - rotated_value * sin_b
                    )
                )

                screen_y = int(
                    12
                    + 15
                    * inverse_depth
                    * (
                        cos_theta * circle_distance * sin_b
                        + rotated_value * cos_b
                    )
                )

                brightness = int(
                    8
                    * (
                        (sin_phi * sin_a - sin_theta * cos_phi * cos_a)
                        * cos_b
                        - sin_theta * cos_phi * sin_a
                        - sin_phi * cos_a
                        - cos_theta * cos_phi * sin_b
                    )
                )

                if (
                    0 < screen_y < SCREEN_HEIGHT
                    and 0 < screen_x < SCREEN_WIDTH
                ):
                    screen_index = screen_x + SCREEN_WIDTH * screen_y

                    if inverse_depth > depth_buffer[screen_index]:
                        depth_buffer[screen_index] = inverse_depth

                        brightness_index = min(
                            max(brightness, 0),
                            len(SHADES) - 1,
                        )

                        screen_buffer[screen_index] = SHADES[
                            brightness_index
                        ]

        os.system("cls" if os.name == "nt" else "clear")
        print("\x1b[H", end="")

        frame = "\n".join(
            "".join(
                screen_buffer[row : row + SCREEN_WIDTH]
            )
            for row in range(0, SCREEN_SIZE, SCREEN_WIDTH)
        )

        print(frame)

        rotation_a += 0.04
        rotation_b += 0.02

        time.sleep(0.03)

except KeyboardInterrupt:
    print("\nAnimation stopped.")
```

---

# Customization examples

## Change the ASCII shading characters

The current shading string is:

```python
SHADES = ".,-~:;=!*#$@"
```

### Cleaner gradient

```python
SHADES = " .:-=+*#%@"
```

### Dense gradient

```python
SHADES = " .'`^\",:;Il!i~+_-?][}{1)(|\\/tfjrxnuvczXYUJCLQ0OZmwqpdbkhao*#MW&8%B@$"
```

A very long gradient may require mapping the brightness to the available character range instead of directly using `N` as the index.

---

## Make the animation slower

```python
rotation_a += 0.02
rotation_b += 0.01
time.sleep(0.05)
```

---

## Make the animation faster

```python
rotation_a += 0.08
rotation_b += 0.04
time.sleep(0.01)
```

---

## Make the donut larger

Increase the projection scale values:

```python
x = int(40 + 35 * D * (...))
y = int(12 + 18 * D * (...))
```

Be careful not to make the donut larger than the terminal area.

---

## Move the donut horizontally

The value `40` is the horizontal center:

```python
x = int(40 + ...)
```

Move left:

```python
x = int(35 + ...)
```

Move right:

```python
x = int(45 + ...)
```

---

## Move the donut vertically

The value `12` is the vertical center:

```python
y = int(12 + ...)
```

Move upward:

```python
y = int(9 + ...)
```

Move downward:

```python
y = int(15 + ...)
```

---

## Change the screen size

For a 100 × 30 terminal area:

```python
SCREEN_WIDTH = 100
SCREEN_HEIGHT = 30
SCREEN_SIZE = SCREEN_WIDTH * SCREEN_HEIGHT
```

The center and scale should also be adjusted:

```python
screen_x = int(50 + 38 * inverse_depth * (...))
screen_y = int(15 + 20 * inverse_depth * (...))
```

The terminal window must be large enough to display the selected dimensions.

---

# Troubleshooting

## The donut appears distorted

Possible causes:

- The terminal window is too small.
- The terminal font is proportional rather than monospaced.
- The terminal character aspect ratio differs significantly.
- The loop values are being passed directly as radians.

Recommended actions:

1. Use a monospaced font such as Consolas, Cascadia Mono, or Courier New.
2. Increase the terminal width to at least 80 columns.
3. Use `i / 100` and `j / 100` as the trigonometric angles.
4. Adjust the horizontal and vertical scale values.

---

## The screen flickers

The original program prints one character at a time. Constructing the complete frame first can reduce flicker:

```python
frame = "\n".join(
    "".join(b[row : row + 80])
    for row in range(0, 1760, 80)
)
print(frame)
```

Another option is to avoid clearing the entire screen repeatedly and only move the cursor to the top using:

```python
print("\x1b[H", end="")
```

---

## ANSI characters appear as text

If the terminal displays something similar to `[H` instead of moving the cursor, use a modern terminal such as:

- Windows Terminal
- PowerShell in Windows Terminal
- Visual Studio Code integrated terminal
- A standard Linux or macOS terminal

---

## IndexError occurs for the shade string

Use a clamped brightness index:

```python
brightness_index = min(max(N, 0), len(SHADES) - 1)
b[o] = SHADES[brightness_index]
```

---

## The program does not stop normally

The program is intentionally infinite. Press `Ctrl + C`.

For a clean exit message, wrap the loop in:

```python
try:
    while True:
        # Animation code
        pass
except KeyboardInterrupt:
    print("Animation stopped.")
```

---

# Key concepts demonstrated

This small project demonstrates several important programming and graphics concepts:

- Nested loops
- Trigonometric functions
- 3D rotation
- Perspective projection
- Coordinate conversion
- One-dimensional and two-dimensional indexing
- Depth buffering
- Basic lighting calculations
- Terminal animation
- Cross-platform terminal commands
- Frame-rate control

---

# Summary

The rotating donut is created without drawing a normal image. For each animation frame, Python:

1. Samples points around a torus.
2. Rotates each 3D point using angles `A` and `B`.
3. Calculates the point's distance from the viewer.
4. Projects the point onto an 80 × 22 terminal screen.
5. Uses a depth buffer to keep the nearest visible surface.
6. Calculates the surface brightness.
7. Converts the brightness into an ASCII character.
8. Prints the frame.
9. Updates the angles and repeats the process.

The result is a real-time 3D animation built entirely from mathematics and terminal characters.

---

## License

This README does not assign a license to the project. If the project will be published on GitHub, consider adding a separate `LICENSE` file that matches the intended usage and distribution terms.
