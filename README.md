# Lunar Lander 1.0.0

<p align="center">
  <img src="lunarlander1969.png" alt="Lunar Lander 1969" width="750" />
</p>

A C11 lunar landing game inspired by classic vector arcade games, using Vulkan 1.4 and GPU-driven rendering. Independent implementation, not an original ROM or an exact emulator.
In 1973, DEC commissioned the creation of a real-time, graphical version of Lunar Lander, which was intended to showcase the capabilities of their new DEC GT40 graphics terminals. The game, written by Jack Burness and named Moonlander, was distributed with DEC computers and displayed at trade shows.

## Build on Fedora

```bash
sudo dnf5 install gcc cmake ninja-build vulkan-headers vulkan-loader-devel glfw-devel glslc vulkan-tools vulkan-validation-layers
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
./build/lunar_lander
```

Requires a Vulkan 1.4 physical device with a graphics/compute/present queue, dynamic rendering, synchronization2 and swapchain support. GLSL is compiled at build time. The executable uses the build directory for shaders.

## Controls

| Key | Action |
|---|---|
| Left / Right | Rotate lander |
| Up | 50% thrust |
| Space | Full thrust |
| Enter | Next level after landing, restart after crash |
| Esc | Quit |

Yellow pads from left to right award 1x, 2x and 5x points. The narrow pads require precision. Land upright (absolute angle below 0.15 rad), horizontal speed below 8 and downward speed no greater than 12 world units/s. Score is 100 times the pad multiplier plus remaining fuel. Fuel is replenished each level. Empty fuel means ballistic flight, not instant failure. The title bar reports fuel, altitude, velocities, score and status; the scene includes a fuel bar. The world uses a 1280x720 logical coordinate system, with positive Y upward. Gravity is 16.2 world units/s² (arcade-scaled, not SI); thrust acceleration is 48 units/s². Simulation uses fixed 120 Hz steps.

## Architecture

CPU: GLFW input, fixed-step simulation, procedural terrain, collision, scoring. GPU: compute shader generates line-list vertices and VkDrawIndirectCommand in device-local storage buffers. A synchronization2 barrier makes writes visible to vertex input and indirect draw; dynamic rendering draws the scene with vkCmdDrawIndirect. No CPU vertex generation or indirect command construction. One compute invocation generates the scene sequentially: this is a minimal GPU-driven implementation, not a massively parallel geometry pipeline. One frame at a time with queue idle synchronization favors simplicity over throughput. FIFO presentation, swapchain recreation, per-swapchain-image render-finished semaphores, aspect-ratio-preserving viewport. No textures or external assets.

## Files

- `src/main.c`: Vulkan and GLFW renderer / application loop.
- `src/game.c`, `src/game.h`: simulation.
- `shaders/scene.comp`: geometry and indirect draw generation.
- `shaders/scene.vert`, `shaders/scene.frag`: vector graphics.
- `tests/test.c`: physics smoke tests.

## Validation

```bash
VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation ./build/lunar_lander
```

Physics tests were compiled and executed independently with GCC in the generation environment. Vulkan/GLFW development headers and glslc were not available there, so full compilation, shader validation, visual inspection and runtime validation remain to be performed on the target system. Collision uses sampled hull points and fixed time steps rather than continuous swept geometry. HUD text is in the window title, not rendered as vector text. No sound, camera zoom, or exact Atari ROM behavior is implemented.
