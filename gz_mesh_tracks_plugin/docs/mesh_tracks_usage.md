# Mesh Tracks Plugin Usage Guide

This document explains how to use the mesh tracks visualization plugins for Gazebo Sim Harmonic (gz-sim8) to render persistent wheel tracks on mesh terrain.

## Table of Contents

1. [Plugin Overview](#plugin-overview)
2. [Plugin Configuration](#plugin-configuration)
3. [SDF Examples](#sdf-examples)
4. [GUI Configuration](#gui-configuration)
5. [Build and Run Instructions](#build-and-run-instructions)
6. [Expected Terminal Output](#expected-terminal-output)
7. [Debug Image Interpretation](#debug-image-interpretation)
8. [Code Flow Explanation](#code-flow-explanation)
9. [Troubleshooting](#troubleshooting)

---

## Plugin Overview

The mesh tracks system consists of three plugins that work together:

### 1. MeshTracksSystem (Server Plugin) - REQUIRED

**File:** `libMeshTracksSystem.so`

**Purpose:** Runs on the Gazebo server side. Tracks wheel link positions during simulation and publishes UV coordinates to a gz-transport topic.

**Where to attach:** Inside the terrain `<model>` element in your SDF file.

**What it does:**
- Finds wheel links by name in the simulation
- Monitors wheel positions each simulation step
- Converts world positions to UV coordinates based on mesh bounds
- Publishes UV coordinates to `/gz/mesh_tracks/track_point` topic

### 2. MeshTracksVisual (System Plugin) - RECOMMENDED

**File:** `libMeshTracksVisual.so`

**Purpose:** Runs in the rendering thread. Receives UV coordinates, draws tracks to a texture, and binds the texture to the terrain material.

**Where to attach:** As a world-level system plugin in your world SDF file.

**What it does:**
- Subscribes to `/gz/mesh_tracks/track_point` topic
- Draws track marks into a CPU-side pixel buffer
- Uploads the texture to GPU using OGRE 2 APIs
- Binds the texture to the terrain's PBS material as a detail map

### 3. MeshTracksGui (GUI Plugin) - OPTIONAL (Legacy)

**File:** `libMeshTracksGui.so`

**Purpose:** Alternative GUI-based rendering. Can be used instead of MeshTracksVisual if you prefer GUI-based rendering.

**Status:** The MeshTracksVisual plugin is now the recommended approach. Use MeshTracksGui only if MeshTracksVisual doesn't work for your setup.

### Plugin Relationship Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                        GAZEBO SERVER                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  MeshTracksSystem (attached to terrain model)           │   │
│  │  - Tracks wheel positions                               │   │
│  │  - Converts world pos -> UV coordinates                 │   │
│  │  - Publishes to /gz/mesh_tracks/track_point             │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ gz-transport (UV coordinates)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      RENDERING THREAD                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  MeshTracksVisual (world-level system plugin)           │   │
│  │  - Receives UV coordinates                              │   │
│  │  - Draws tracks to texture                              │   │
│  │  - Binds texture to terrain PBS material                │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Plugin Configuration

### MeshTracksSystem Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `link_name_0` | string | (required) | Name of first wheel link |
| `link_name_1` | string | (optional) | Name of second wheel link |
| `link_name_2` | string | (optional) | Name of third wheel link |
| `link_name_3` | string | (optional) | Name of fourth wheel link |
| `min_dist_thresh` | double | 0.05 | Minimum distance (meters) wheel must move before adding new track point |
| `draw_enabled` | bool | true | Enable/disable track drawing |
| `mesh_bounds_min` | Vector3d | "-25 -25 0" | Minimum corner of terrain bounding box in world coordinates |
| `mesh_bounds_max` | Vector3d | "25 25 10" | Maximum corner of terrain bounding box in world coordinates |
| `mesh_position` | Vector3d | "0 0 0" | Position offset of terrain mesh center |

### MeshTracksVisual Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `texture_size` | unsigned int | 1024 | Size of track texture in pixels (64-4096) |
| `track_width` | double | 4.5 | Width of track marks in texture pixels |
| `track_depth` | double | 1.0 | Intensity of track marks (0.0-1.0) |
| `track_exponent` | double | 2.0 | Exponent for track falloff curve |
| `terrain_visual_name` | string | "terrain" | Name pattern to match terrain visual |
| `update_rate_hz` | double | 30.0 | Rate of GPU texture uploads (1-120 Hz) |
| `detail_map_weight` | double | 1.0 | Weight of detail map blend (0.1-1.0) |
| `debug_mode` | bool | false | Enable extensive logging |
| `save_debug_images` | bool | false | Save debug images to disk |
| `debug_image_path` | string | "/tmp" | Directory for debug images |
| `debug_image_interval` | unsigned int | 100 | Frames between debug image saves |
| `draw_test_pattern` | bool | false | Draw test pattern to verify texture binding |

---

## SDF Examples

### Complete Example for leo_sand_gazebo Terrain

Your terrain model (`leo_sand_gazebo/models/sand_terrain/model.sdf`) should look like this:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <model name="sand_terrain">
    <static>true</static>
    <link name="terrain_link">
      
      <!-- Visual with PBS material for wheel tracks -->
      <visual name="terrain_visual">
        <pose>0 0 0 0 0 0</pose>
        <cast_shadows>0</cast_shadows>
        <geometry>
          <mesh>
            <uri>meshes/Untitled.dae</uri>
          </mesh>
        </geometry>
        <material>
          <ambient>0.76 0.70 0.50 1</ambient>
          <diffuse>0.76 0.70 0.50 1</diffuse>
          <specular>0.05 0.05 0.05 1</specular>
          <pbr>
            <metal>
              <albedo_map>model://sand_terrain/materials/textures/sand_albedo.png</albedo_map>
              <normal_map>model://sand_terrain/materials/textures/sand_normal.png</normal_map>
              <roughness_map>model://sand_terrain/materials/textures/sand_roughness.png</roughness_map>
              <roughness>0.95</roughness>
              <metalness>0.0</metalness>
            </metal>
          </pbr>
        </material>
      </visual>

      <collision name='terrain_collision'>
        <pose>0 0 0 0 0 0</pose>
        <geometry>
          <mesh>
            <uri>meshes/Untitled.dae</uri>
          </mesh>
        </geometry>
      </collision>

    </link>

    <!-- MeshTracksSystem Plugin - Tracks wheel positions -->
    <plugin filename="libMeshTracksSystem.so"
            name="gz::sim::systems::MeshTracksSystem">
      <!-- Wheel link names - MUST match your robot's actual link names -->
      <link_name_0>wheel_FL_link</link_name_0>
      <link_name_1>wheel_FR_link</link_name_1>
      <link_name_2>wheel_RL_link</link_name_2>
      <link_name_3>wheel_RR_link</link_name_3>

      <!-- Minimum distance threshold before adding new track point -->
      <min_dist_thresh>0.03</min_dist_thresh>
      
      <!-- Mesh bounds - MUST match your terrain's actual world-space extents -->
      <!-- These values should cover the area where your robot will drive -->
      <mesh_bounds_min>-285.8185 -211.268 -46.4326</mesh_bounds_min>
      <mesh_bounds_max> 285.8185  211.268  46.4326</mesh_bounds_max>
      <mesh_position>0 0 0</mesh_position>
    </plugin>
  </model>
</sdf>
```

### World SDF with MeshTracksVisual Plugin

Your world file should include the MeshTracksVisual plugin at the world level:

```xml
<?xml version="1.0" ?>
<sdf version="1.9">
  <world name="wheel_tracks_world">
    
    <!-- Physics settings -->
    <physics name="1ms" type="ignored">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
    </physics>
    
    <!-- Scene settings -->
    <scene>
      <ambient>0.4 0.4 0.4</ambient>
      <background>0.7 0.7 0.7</background>
    </scene>
    
    <!-- Sun light -->
    <light type="directional" name="sun">
      <cast_shadows>true</cast_shadows>
      <pose>0 0 10 0 0 0</pose>
      <diffuse>0.8 0.8 0.8 1</diffuse>
      <specular>0.2 0.2 0.2 1</specular>
      <direction>-0.5 0.1 -0.9</direction>
    </light>

    <!-- Include your terrain model -->
    <include>
      <uri>model://sand_terrain</uri>
      <pose>0 0 0 0 0 0</pose>
    </include>

    <!-- Include your robot model -->
    <include>
      <uri>model://your_robot</uri>
      <pose>0 0 1 0 0 0</pose>
    </include>

    <!-- MeshTracksVisual Plugin - Renders tracks on terrain -->
    <!-- This is a WORLD-LEVEL plugin, not attached to a model -->
    <plugin filename="libMeshTracksVisual.so"
            name="gz::sim::systems::MeshTracksVisual">
      
      <!-- Texture settings -->
      <texture_size>1024</texture_size>
      <track_width>8.0</track_width>
      <track_depth>1.0</track_depth>
      <track_exponent>2.0</track_exponent>
      
      <!-- Terrain visual name - this MUST match your terrain's visual -->
      <!-- The plugin searches for visuals containing this string -->
      <!-- For sand_terrain model, use "terrain_visual" -->
      <terrain_visual_name>terrain_visual</terrain_visual_name>
      
      <!-- Update rate for GPU texture uploads -->
      <update_rate_hz>30.0</update_rate_hz>
      
      <!-- Detail map weight (how visible the tracks are) -->
      <detail_map_weight>1.0</detail_map_weight>
      
      <!-- Debug options - enable these for troubleshooting -->
      <debug_mode>true</debug_mode>
      <save_debug_images>true</save_debug_images>
      <debug_image_path>/tmp</debug_image_path>
      <debug_image_interval>100</debug_image_interval>
      
      <!-- Test pattern - enable to verify texture binding works -->
      <!-- Set to true initially, then false once you confirm it works -->
      <draw_test_pattern>false</draw_test_pattern>
    </plugin>

  </world>
</sdf>
```

### How to Determine terrain_visual_name

The `terrain_visual_name` parameter should match the name of your terrain's visual element. The plugin searches for visuals whose name contains this string.

For the `sand_terrain` model with `<visual name="terrain_visual">`, the full visual name in the scene graph will be something like:
- `sand_terrain::terrain_link::terrain_visual`

The plugin will find it if you use any of these values:
- `terrain_visual` (recommended - matches the visual name)
- `sand_terrain` (matches the model name)
- `terrain_link` (matches the link name)

**To find the exact visual name:** Enable `<debug_mode>true</debug_mode>` and look at the console output. The plugin will list all visuals in the scene when it starts.

---

## GUI Configuration

### Do I Need the GUI Plugin?

**No, you do NOT need the GUI plugin (MeshTracksGui) if you are using MeshTracksVisual.**

The MeshTracksVisual system plugin handles all rendering. The GUI plugin is an older alternative approach that you can ignore.

### If You Want to Use MeshTracksGui Instead

If for some reason MeshTracksVisual doesn't work and you want to try the GUI plugin, add this to your `~/.gz/sim/8/gui.config`:

```xml
<?xml version="1.0"?>
<gui>
  <!-- Other GUI plugins... -->
  
  <plugin filename="libMeshTracksGui.so" name="MeshTracksGui">
    <texture_size>1024</texture_size>
    <track_width>8.0</track_width>
    <track_depth>1.0</track_depth>
    <track_exponent>2.0</track_exponent>
    <mesh_visual_name>terrain_visual</mesh_visual_name>
    <save_debug_images>true</save_debug_images>
    <debug_image_path>/tmp</debug_image_path>
    <debug_image_interval>100</debug_image_interval>
  </plugin>
</gui>
```

---

## Build and Run Instructions

### 1. Build the Plugin Package

```bash
cd ~/your_workspace
colcon build --packages-select gz_mesh_tracks_plugin
source install/setup.bash
```

### 2. Set Environment Variables

```bash
# Add plugin library path
export GZ_SIM_SYSTEM_PLUGIN_PATH=$GZ_SIM_SYSTEM_PLUGIN_PATH:~/your_workspace/install/lib

# Add model/resource paths
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:~/your_workspace/install/share

# If using GUI plugin (optional)
export GZ_GUI_PLUGIN_PATH=$GZ_GUI_PLUGIN_PATH:~/your_workspace/install/lib
```

### 3. Launch Gazebo

```bash
gz sim your_world.sdf
```

Or with verbose logging:

```bash
gz sim -v 4 your_world.sdf
```

---

## Expected Terminal Output

### When Everything is Working Correctly

You should see these messages in order:

**1. MeshTracksSystem loading:**
```
[Msg] MeshTracksSystem: Configuring for model [sand_terrain]
[Msg] MeshTracksSystem: Added link [wheel_FL_link]
[Msg] MeshTracksSystem: Added link [wheel_FR_link]
[Msg] MeshTracksSystem: Added link [wheel_RL_link]
[Msg] MeshTracksSystem: Added link [wheel_RR_link]
[Msg] MeshTracksSystem: ========================================
[Msg] MeshTracksSystem: Configuration complete
[Msg] MeshTracksSystem: Tracking 4 wheels:
[Msg] MeshTracksSystem:   Wheel 0: [wheel_FL_link]
[Msg] MeshTracksSystem:   Wheel 1: [wheel_FR_link]
[Msg] MeshTracksSystem:   Wheel 2: [wheel_RL_link]
[Msg] MeshTracksSystem:   Wheel 3: [wheel_RR_link]
[Msg] MeshTracksSystem: Mesh bounds: min=-285.8185 -211.268 -46.4326, max=285.8185 211.268 46.4326
```

**2. MeshTracksVisual loading:**
```
[Msg] MeshTracksVisual: ========================================
[Msg] MeshTracksVisual: CONFIGURING PLUGIN
[Msg] MeshTracksVisual: ========================================
[Msg] MeshTracksVisual: Configuration parameters:
[Msg] MeshTracksVisual:   texture_size = 1024
[Msg] MeshTracksVisual:   track_width = 8
[Msg] MeshTracksVisual:   terrain_visual_name = [terrain_visual]
[Msg] MeshTracksVisual:   debug_mode = true
```

**3. Scene and terrain found:**
```
[Msg] MeshTracksVisual: ========================================
[Msg] MeshTracksVisual: SCENE RETRIEVED FROM RENDER ENGINE
[Msg] MeshTracksVisual: Scene name: scene
[Msg] MeshTracksVisual: Visual count: 15
[Msg] MeshTracksVisual: ========================================
[Msg] MeshTracksVisual: ========================================
[Msg] MeshTracksVisual: FOUND TERRAIN VISUAL (partial match)
[Msg] MeshTracksVisual: Name: [sand_terrain::terrain_link::terrain_visual]
[Msg] MeshTracksVisual: Pattern: [terrain_visual]
[Msg] MeshTracksVisual: Geometry count: 1
[Msg] MeshTracksVisual: ========================================
```

**4. Texture bound successfully:**
```
[Msg] MeshTracksVisual: Attempting to bind texture to terrain [sand_terrain::terrain_link::terrain_visual] with 1 geometries
[Msg] MeshTracksVisual:   Geometry 0: Ogre::Item with 1 sub-items
[Msg] MeshTracksVisual:     Sub-item 0: datablock type = 1 (PBS = 1)
[Msg] MeshTracksVisual: Configured PBS datablock for sand_terrain::terrain_link::terrain_visual::geom[0]::submesh[0]
[Msg] MeshTracksVisual: ========================================
[Msg] MeshTracksVisual: TEXTURE SUCCESSFULLY BOUND!
[Msg] MeshTracksVisual: Target: sand_terrain::terrain_link::terrain_visual::geom[0]::submesh[0]
[Msg] MeshTracksVisual: Detail map weight: 1
[Msg] MeshTracksVisual: ========================================
```

**5. Wheel links found (when simulation starts):**
```
[Msg] MeshTracksSystem: Found link [wheel_FL_link] with entity ID 42
[Msg] MeshTracksSystem: Found link [wheel_FR_link] with entity ID 43
[Msg] MeshTracksSystem: Found link [wheel_RL_link] with entity ID 44
[Msg] MeshTracksSystem: Found link [wheel_RR_link] with entity ID 45
```

**6. Track points being published (when robot moves):**
```
[Msg] MeshTracksSystem: [Wheel 0: wheel_FL_link] WorldPos(5.234, 3.456) -> UV(0.5091, 0.5082) [count: 1]
[Msg] MeshTracksSystem: [Wheel 1: wheel_FR_link] WorldPos(5.234, 2.956) -> UV(0.5091, 0.5070) [count: 1]
[Msg] MeshTracksSystem: [Wheel 2: wheel_RL_link] WorldPos(4.734, 3.456) -> UV(0.5083, 0.5082) [count: 1]
[Msg] MeshTracksSystem: [Wheel 3: wheel_RR_link] WorldPos(4.734, 2.956) -> UV(0.5083, 0.5070) [count: 1]
```

### Messages That Indicate Problems

**Problem: Terrain visual not found**
```
[Wrn] MeshTracksVisual: ========================================
[Wrn] MeshTracksVisual: TERRAIN VISUAL NOT FOUND!
[Wrn] MeshTracksVisual: Looking for: [terrain_visual]
[Wrn] MeshTracksVisual: Total visuals in scene: 15
[Wrn] MeshTracksVisual: ========================================
```
**Fix:** Enable `<debug_mode>true</debug_mode>` to see all visual names, then update `terrain_visual_name` to match.

**Problem: No PBS datablock found**
```
[Wrn] MeshTracksVisual: ========================================
[Wrn] MeshTracksVisual: NO PBS DATABLOCK FOUND ON TERRAIN!
[Wrn] MeshTracksVisual: The terrain material may be using a different HLMS type
[Wrn] MeshTracksVisual: (e.g., Terra, Unlit, or custom). Track texture binding
[Wrn] MeshTracksVisual: requires a PBS (Physically Based Shading) material.
[Wrn] MeshTracksVisual: ========================================
```
**Fix:** Your terrain must use a `<pbr><metal>` material in the SDF. Check that your terrain visual has a proper PBS material defined.

**Problem: Wheel link not found**
```
[Wrn] MeshTracksSystem: Could not find link [wheel_FL_link]
```
**Fix:** Check that the link name in your SDF exactly matches the actual link name in your robot model. Names are case-sensitive.

**Problem: WorldToUV failing (position outside bounds)**
```
[Wrn] MeshTracksSystem: [Wheel 0: wheel_FL_link] WorldToUV FAILED - position outside mesh bounds! WorldPos(500.0, 300.0) [fail count: 1]
```
**Fix:** Your robot is outside the configured `mesh_bounds_min`/`mesh_bounds_max`. Either move the robot inside the bounds or expand the bounds to cover a larger area.

---

## Debug Image Interpretation

### What a Correct Debug Image Should Look Like

The debug image (`/tmp/mesh_tracks_debug.png`) shows the track texture that gets applied to the terrain.

**For a 4-wheeled robot driving forward:**
- You should see **4 parallel track lines** (or 2 pairs of parallel lines)
- Tracks should be **continuous lines** (not scattered dots) if the robot is moving smoothly
- The image is oriented with:
  - **Left edge = minimum X in world space**
  - **Right edge = maximum X in world space**
  - **Top edge = minimum Y in world space**
  - **Bottom edge = maximum Y in world space**

**Before robot moves:** The image should be completely white (value 255 = no tracks).

**After robot drives around:** You should see dark lines/marks where the wheels have traveled.

### Test Pattern Image

If you enable `<draw_test_pattern>true</draw_test_pattern>`, you'll see:
- Black border around the edges
- Diagonal lines from corners to center
- Center cross (horizontal and vertical lines)
- Four black circles at UV positions (0.25, 0.25), (0.75, 0.25), (0.25, 0.75), (0.75, 0.75)

**This test pattern verifies:**
1. The texture is being generated correctly
2. If you see this pattern on the terrain in Gazebo, the texture binding is working
3. If you DON'T see this pattern on the terrain, the PBS detail map binding is failing

### What Incorrect Images Look Like

**Only one track visible (even with 4 wheels):**
- **Cause:** Only one wheel is producing valid UV coordinates
- **Check:** Look at console logs - are all 4 wheels logging track points?
- **Fix:** Verify all wheel link names are correct and all wheels are inside mesh bounds

**Tracks clustered in one corner:**
- **Cause:** UV mapping is incorrect - mesh_bounds don't match actual terrain
- **Fix:** Adjust `mesh_bounds_min` and `mesh_bounds_max` to match your terrain's actual world-space extents

**Tracks appear mirrored or rotated:**
- **Cause:** Coordinate system mismatch between world space and UV space
- **Fix:** The UV mapping assumes X maps to U and Y maps to V. If your terrain's UVs are different, you may need to adjust the mapping in the code.

**Tracks are tiny dots instead of lines:**
- **Cause:** `track_width` is too small relative to texture size
- **Fix:** Increase `track_width` parameter (try 8.0 or higher)

**Image is completely white (no tracks):**
- **Cause:** No track points are being received
- **Check:** Are MeshTracksSystem logs showing track point publications?
- **Fix:** Verify the robot is moving and wheels are inside mesh bounds

---

## Code Flow Explanation

### Startup Sequence

1. **Gazebo loads the world SDF**
   - Parses all models, links, visuals, and plugins

2. **MeshTracksSystem::Configure() is called**
   - Reads wheel link names from SDF parameters
   - Reads mesh bounds configuration
   - Creates gz-transport publisher for `/gz/mesh_tracks/track_point`
   - Initializes per-wheel tracking arrays

3. **MeshTracksVisual::Configure() is called**
   - Reads texture and track parameters from SDF
   - Connects to `SceneUpdate` event (runs in render thread)
   - Creates gz-transport subscriber for `/gz/mesh_tracks/track_point`

4. **Rendering thread starts**
   - MeshTracksVisual::OnUpdate() is called each render frame
   - First call: Gets scene from render engine
   - Initializes CPU pixel buffer (white = no tracks)
   - Creates OGRE 2 GPU texture and staging texture
   - Searches for terrain visual by name pattern
   - Binds texture to terrain's PBS material as detail map

### Per-Frame Update Sequence

```
┌─────────────────────────────────────────────────────────────────┐
│ SIMULATION STEP (Server Thread)                                 │
│                                                                 │
│ 1. MeshTracksSystem::PreUpdate() is called                     │
│    │                                                            │
│    ├─► For each wheel link (0, 1, 2, 3):                       │
│    │   │                                                        │
│    │   ├─► Get world pose of wheel link                        │
│    │   │                                                        │
│    │   ├─► Check if wheel moved > min_dist_thresh              │
│    │   │                                                        │
│    │   ├─► If moved: Convert world position to UV coordinates  │
│    │   │   │                                                    │
│    │   │   │  u = (worldX - boundsMinX) / boundsWidth          │
│    │   │   │  v = (worldY - boundsMinY) / boundsHeight         │
│    │   │   │                                                    │
│    │   │   └─► Publish UV to /gz/mesh_tracks/track_point       │
│    │   │                                                        │
│    │   └─► Update last known position for this wheel           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ gz-transport message
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ RENDER FRAME (Render Thread)                                    │
│                                                                 │
│ 2. MeshTracksVisual::OnTrackPoint() callback                   │
│    │                                                            │
│    └─► Add UV to pendingTrackPoints queue (thread-safe)        │
│                                                                 │
│ 3. MeshTracksVisual::OnUpdate() is called                      │
│    │                                                            │
│    ├─► Process all pending track points:                       │
│    │   │                                                        │
│    │   └─► For each UV in queue:                               │
│    │       │                                                    │
│    │       └─► Draw() - paint track mark into CPU pixel buffer │
│    │           │                                                │
│    │           │  Convert UV to texture pixel coordinates      │
│    │           │  Paint spherical indentation pattern          │
│    │           │  Blend with existing pixels (min = darker)    │
│    │                                                            │
│    ├─► If texture changed and update rate allows:              │
│    │   │                                                        │
│    │   └─► UploadTextureToGpu()                                │
│    │       │                                                    │
│    │       │  Map staging texture                              │
│    │       │  Copy CPU buffer to staging texture               │
│    │       │  Upload staging texture to GPU texture            │
│    │                                                            │
│    └─► If save_debug_images enabled:                           │
│        │                                                        │
│        └─► SaveDebugImage() - write PNG to disk                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ GPU texture is already bound to
                              │ terrain material (done once at startup)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ RENDERING                                                       │
│                                                                 │
│ 4. OGRE 2 renders the scene                                    │
│    │                                                            │
│    └─► Terrain visual uses PBS material with detail map        │
│        │                                                        │
│        └─► Detail map (track texture) is multiplied with       │
│            base albedo, creating darker areas where tracks are │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Key Functions

| Function | Purpose |
|----------|---------|
| `MeshTracksSystem::Configure()` | Parse SDF, setup publishers, initialize wheel tracking |
| `MeshTracksSystem::PreUpdate()` | Called each sim step, process wheel positions |
| `MeshTracksSystem::ProcessLink()` | Check if wheel moved, convert to UV, publish |
| `MeshTracksSystem::WorldToUV()` | Convert world X,Y to UV coordinates using mesh bounds |
| `MeshTracksVisual::Configure()` | Parse SDF, connect to SceneUpdate event, setup subscriber |
| `MeshTracksVisual::OnUpdate()` | Called each render frame, process track points, upload texture |
| `MeshTracksVisual::Draw()` | Paint track mark into CPU pixel buffer |
| `MeshTracksVisual::UploadTextureToGpu()` | Copy CPU buffer to GPU via staging texture |
| `MeshTracksVisual::BindTextureToTerrainMaterial()` | Find terrain, bind texture as PBS detail map |

---

## Troubleshooting

### Tracks Not Visible on Terrain

1. **Enable test pattern:** Set `<draw_test_pattern>true</draw_test_pattern>` and restart
2. **Check if test pattern appears on terrain:**
   - **Yes:** Texture binding works, issue is with track generation
   - **No:** Texture binding is failing, check PBS material setup

3. **Check console logs for:**
   - "TEXTURE SUCCESSFULLY BOUND!" message
   - "NO PBS DATABLOCK FOUND" warning
   - "TERRAIN VISUAL NOT FOUND" warning

### Only One Track Visible

1. **Check console logs for per-wheel messages:**
   - Look for `[Wheel 0: ...]`, `[Wheel 1: ...]`, etc.
   - If only one wheel appears, check link names

2. **Check if UV coordinates are different for each wheel:**
   - If all wheels have nearly identical UVs, the mesh_bounds are too large
   - Reduce mesh_bounds to match actual driving area

### Debug Image Shows Tracks But Terrain Doesn't

1. **Verify PBS material:** Your terrain must use `<pbr><metal>` material
2. **Check detail_map_weight:** Try increasing to 1.0
3. **Check terrain visual name:** Enable debug_mode to see all visuals

### Robot Outside Mesh Bounds

1. **Check for "WorldToUV FAILED" warnings in console**
2. **Expand mesh_bounds to cover larger area**
3. **Or move robot to be within current bounds**

---

## Summary

**Minimum required setup:**

1. Add `MeshTracksSystem` plugin to your terrain model SDF with wheel link names and mesh bounds
2. Add `MeshTracksVisual` plugin to your world SDF with terrain_visual_name
3. Ensure terrain uses PBS material (`<pbr><metal>`)
4. Build, source, and run

**For debugging:**
- Enable `debug_mode`, `save_debug_images`, and `draw_test_pattern`
- Check console logs for success/failure messages
- Examine `/tmp/mesh_tracks_debug.png` to see what's being drawn



