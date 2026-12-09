# Compose Service Templates

The definitions in `docker-compose.template.yml` centralize shared lifecycle, middleware, GPU, and display configuration. OpenADServices extend the template that matches their runtime requirements.

| Definition | Extends | Purpose |
| ---------- | ------- | ------- |
| `base-service` | — | Applies common lifecycle, locale, timezone, and file-limit settings. |
| `x11-service` | `base-service` | Adds X11 display and authorization mounts. |
| `gpu-service` | Selected `gpu-*-service` | Adds GPU access for rendering and selects it through `GPU`. |
| `gpu-nvidia-service` | `base-service` | Adds access to discrete NVIDIA GPUs through Compose device reservations. |
| `gpu-none-service` | `base-service` | Configures OpenGL software rendering on the CPU instead of GPU access. |
| `nvidia-soc-service` | `base-service` | Adds NVIDIA runtime access for integrated NVIDIA SoCs. |
| `gpu-x11-service` | `gpu-service` | Combines the GPU selected through `GPU` and X11 access. |
| `gpu-nvidia-x11-service` | `gpu-nvidia-service` | Combines discrete NVIDIA GPU and X11 access. |
| `nvidia-soc-x11-service` | `nvidia-soc-service` | Combines NVIDIA SoC and X11 access. |
| `ros2-service` | Selected `ros2-*-service` | Provides the standard ROS 2 Compose service template and selects the RMW implementation through `RMW`. |
| `ros2-zenoh-service` | `base-service` | Configures `rmw_zenoh_cpp` and the default Zenoh router connection. |
| `ros2-fastrtps-service` | `base-service` | Configures `rmw_fastrtps_cpp`. |
| `ros2-cyclone-service` | `base-service` | Configures `rmw_cyclone_cpp`. |
| `ros2-x11-service` | `ros2-service` | Adds X11 access to the `ros2-service` template. |
| `ros2-gpu-service` | Selected `ros2-gpu-*-service` | Adds the GPU access selected through `GPU` to the `ros2-service` template. |
| `ros2-gpu-nvidia-service` | `ros2-service` | Adds discrete NVIDIA GPU access to the `ros2-service` template. |
| `ros2-gpu-none-service` | `ros2-service` | Configures OpenGL software rendering on the CPU for the `ros2-service` template. |
| `ros2-nvidia-soc-service` | `ros2-service` | Adds NVIDIA SoC runtime access to the `ros2-service` template. |
| `ros2-gpu-x11-service` | `ros2-gpu-service` | Combines ROS 2, the GPU selected through `GPU`, and X11 access. |
| `ros2-gpu-nvidia-x11-service` | `ros2-gpu-nvidia-service` | Combines ROS 2, discrete NVIDIA GPU, and X11 access. |
| `ros2-nvidia-soc-x11-service` | `ros2-nvidia-soc-service` | Combines ROS 2, NVIDIA SoC, and X11 access. |
| `triton-server` | `gpu-nvidia-service` | Defines a Triton Inference Server shared by Compose services that require GPU inference. |
| `zenoh-router` | `-` | Defines the shared Zenoh router used by Compose services running with the Zenoh RMW. |

`ros2-service` selects `zenoh`, `fastrtps`, or `cyclone` through `RMW`. The selected implementation must already be installed in the OpenADService container image. `triton-server` and `zenoh-router` are concrete infrastructure Compose services rather than base templates.

`gpu-service` and `ros2-gpu-service` select GPU access through `GPU`, the same way `ros2-service` selects the RMW:

- `nvidia` (default) reserves all NVIDIA GPUs and requires the [NVIDIA Container Toolkit](https://github.com/NVIDIA/nvidia-container-toolkit).
- `none` reserves no GPU. Graphical applications such as RViz render with Mesa on the CPU (`LIBGL_ALWAYS_SOFTWARE=1`), so the services also run on machines without a GPU. `NVIDIA_VISIBLE_DEVICES=void` also overrides images that request all GPUs themselves (e.g., CUDA base images).

Extend these templates for services that only use the GPU for rendering. Services that cannot run without an NVIDIA GPU, for example because they use CUDA, extend the `*-gpu-nvidia-*` templates instead; these always reserve an NVIDIA GPU, regardless of `GPU`.

NVIDIA GPU services take `__GLX_VENDOR_LIBRARY_NAME` from the host. If it is unset, graphical applications such as RViz use the OpenGL vendor reported by the X server, which also works in remote setups such as VNC. On machines with multiple GPUs where the display is not driven by the NVIDIA GPU (e.g., laptops with hybrid graphics), run `export __GLX_VENDOR_LIBRARY_NAME=nvidia` before starting the services.

```mermaid
flowchart BT

    %% === LEGEND ===

    subgraph legend["Legend"]
        key4["ROS 2"]
        key2["GPU"]
        key3["NVIDIA SoC"]
        key1["X11"]
    end

    %% === NODES & EDGES ===

    x11-service --> base-service
    gpu-service --> gpu-nvidia-service
    gpu-service -.-> gpu-none-service
    gpu-nvidia-service --> base-service
    gpu-none-service --> base-service
    nvidia-soc-service --> base-service
    gpu-x11-service --> gpu-service
    gpu-nvidia-x11-service --> gpu-nvidia-service
    nvidia-soc-x11-service --> nvidia-soc-service

    ros2-zenoh-service --> base-service
    ros2-fastrtps-service --> base-service
    ros2-cyclone-service --> base-service

    ros2-service --> ros2-zenoh-service
    ros2-service -.-> ros2-fastrtps-service
    ros2-service -.-> ros2-cyclone-service

    ros2-x11-service --> ros2-service
    ros2-gpu-service --> ros2-gpu-nvidia-service
    ros2-gpu-service -.-> ros2-gpu-none-service
    ros2-gpu-nvidia-service --> ros2-service
    ros2-gpu-none-service --> ros2-service
    ros2-nvidia-soc-service --> ros2-service
    ros2-gpu-x11-service --> ros2-gpu-service
    ros2-gpu-nvidia-x11-service --> ros2-gpu-nvidia-service
    ros2-nvidia-soc-x11-service --> ros2-nvidia-soc-service

    zenoh-router

    %% === STYLE ===

    classDef ros fill:#22314E,color:#ffffff,stroke:#22314E
    classDef gpu stroke:#1f77b4,stroke-width:3px
    classDef soc stroke:#76B900,stroke-width:3px
    classDef x11 stroke-dasharray:5 5

    class ros2-service,ros2-zenoh-service,ros2-fastrtps-service,ros2-cyclone-service,ros2-x11-service,ros2-gpu-service,ros2-gpu-nvidia-service,ros2-gpu-none-service,ros2-nvidia-soc-service,ros2-gpu-x11-service,ros2-gpu-nvidia-x11-service,ros2-nvidia-soc-x11-service,key4 ros
    class gpu-service,gpu-nvidia-service,gpu-x11-service,gpu-nvidia-x11-service,ros2-gpu-service,ros2-gpu-nvidia-service,ros2-gpu-x11-service,ros2-gpu-nvidia-x11-service,key2 gpu
    class nvidia-soc-service,nvidia-soc-x11-service,ros2-nvidia-soc-service,ros2-nvidia-soc-x11-service,key3 soc
    class gpu-x11-service,gpu-nvidia-x11-service,ros2-gpu-x11-service,ros2-gpu-nvidia-x11-service x11
    class nvidia-soc-x11-service,ros2-nvidia-soc-x11-service x11

    style key1 stroke:#ffffff,stroke-width:3px,stroke-dasharray:5 5
    style x11-service stroke:#ffffff,stroke-width:3px,stroke-dasharray:5 5
```
