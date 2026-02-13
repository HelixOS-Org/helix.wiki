# Lumina — Full Audit & API Guide

> **Path:** `graphics/` · **22 sub-crates** · **282 files** · **197,473 lines** · `no_std` compatible

Lumina is the GPU graphics API of Helix OS — a Vulkan-class, modular rendering framework designed for kernel-space graphics. It provides everything from low-level GPU abstractions to a full 3D renderer with PBR, ray tracing, and a shader compiler chain.

---

## 1. Architecture Overview

```mermaid
graph TD
  subgraph Application Layer
    APP["🖥️ Application"]
    SCENE["lumina-scene\n(Scene Graph + ECS)"]
    UI["lumina-ui\n(UI Framework)"]
  end

  subgraph Rendering Layer
    R3D["lumina-3d\n(3D Renderer)"]
    RENDER["lumina-render\n(Render Graph)"]
    PIPE["lumina-pipeline\n(Pipeline Manager)"]
    MAT["lumina-material\n(PBR Materials)"]
    MESH["lumina-mesh\n(GPU Geometry)"]
  end

  subgraph Shader Layer
    SHADER["lumina-shader\n(Shader System)"]
    DERIVE["lumina-derive\n(30 Proc Macros)"]
    IR["lumina-ir\n(Compiler IR + SSA)"]
    SPIRV["lumina-spirv\n(SPIR-V Codegen)"]
  end

  subgraph Backend Layer
    BACKEND["lumina-backend\n(GPU Backend)"]
    CORE["lumina-core\n(Core API ~67K lines)"]
    MEM["lumina-memory\n(GPU Memory)"]
    SYNC["lumina-sync\n(Synchronization)"]
    MATH["lumina-math\n(Linear Algebra)"]
  end

  subgraph Tooling Layer
    DEBUG["lumina-debug\n(Validation + Profiling)"]
    INSP["lumina-inspector\n(Frame Debugger)"]
    TOOLS["lumina-tools\n(Dev Tools)"]
    ASSET["lumina-asset\n(Asset Pipeline)"]
  end

  subgraph Hardware
    MAGMA["MAGMA\n(GPU Driver)"]
    GPU["⚙️ GPU Hardware"]
  end

  APP --> SCENE --> R3D
  APP --> UI
  R3D --> RENDER --> PIPE
  R3D --> BACKEND
  RENDER --> CORE
  PIPE --> CORE
  MAT --> CORE
  MAT --> PIPE
  MESH --> CORE
  SHADER --> CORE
  DERIVE -.->|dev| IR
  DERIVE -.->|dev| SPIRV
  IR --> CORE
  SPIRV --> IR
  BACKEND --> CORE
  MEM --> CORE
  SYNC --> CORE
  DEBUG --> CORE
  INSP --> TOOLS
  ASSET --> CORE
  BACKEND --> MAGMA --> GPU
```

---

## 2. Crate Inventory

### By Lines of Code

| Crate | Lines | Files | Description | Deps |
|:------|------:|------:|:------------|:-----|
| **lumina-core** | 67,595 | 88 | Low-level GPU API — buffers, pipelines, descriptors, commands | `bitflags` |
| **lumina-ir** | 13,627 | 16 | Shader compiler IR — SSA, CFG, dominator trees, optimization passes | `lumina-core`, `lumina-math` |
| **lumina-render** | 13,571 | 17 | Render graph engine — hybrid RT, volumetrics, neural upscaling | `lumina-core`, `lumina-math` |
| **lumina-backend** | 13,333 | 19 | GPU backend abstraction — Vulkan/Metal/DX12/WebGPU | `lumina-core`, `lumina-math` |
| **lumina-pipeline** | 10,644 | 14 | Pipeline state objects, shader reflection, descriptor management | `lumina-core`, `lumina-math` |
| **lumina-spirv** | 8,600 | 11 | SPIR-V code generation and binary manipulation | `lumina-core`, `lumina-ir` |
| **lumina-material** | 7,835 | 10 | PBR material system — shader graphs, procedural textures | `lumina-core`, `lumina-math`, `lumina-pipeline` |
| **lumina-derive** | 7,649 | 10 | 30 procedural macros for shader development | `proc-macro2`, `quote`, `syn` |
| **lumina-mesh** | 6,249 | 8 | GPU geometry — meshlets, virtual geometry (Nanite-style), LOD | `lumina-core`, `lumina-math` |
| **lumina-memory** | 6,064 | 10 | GPU memory management — TLSF, buddy, linear allocators | `lumina-core` |
| **lumina-shader** | 5,701 | 7 | Shader compilation, reflection, variant management | `lumina-core` |
| **lumina-ui** | 5,620 | 11 | GPU-accelerated UI — immediate + retained mode | *(none)* |
| **lumina-tools** | 5,280 | 9 | Dev tools — hot-reload, time-travel debug, AI-assist | *(none)* |
| **lumina-debug** | 4,770 | 8 | Validation, profiling, GPU capture | `lumina-core` |
| **lumina-asset** | 4,743 | 9 | Asset pipeline — import, compress, stream | `lumina-core` |
| **lumina-inspector** | 4,522 | 8 | GPU frame debugger and inspector | `lumina-core`, `lumina-tools` |
| **lumina-sync** | 4,415 | 9 | GPU synchronization primitives | `lumina-core` |
| **lumina-3d** | 3,185 | 8 | High-level 3D renderer — PBR, shadows, GI, post-FX | `lumina-core`, `lumina-backend` |
| **lumina-scene** | 2,574 | 8 | Scene graph with ECS, culling, instancing, LOD | `lumina-core`, `lumina-3d` |
| **lumina-math** | 1,496 | 1 | Linear algebra — vectors, matrices, quaternions, AABB | *(none)* |
| **lumina-cli** | 0 | 1 | *(Empty placeholder)* | — |

### By Category

```mermaid
pie title Lines of Code by Category
  "Core API (lumina-core)" : 67595
  "Rendering (render+pipeline+material+mesh+3d+scene)" : 44058
  "Shader Chain (shader+ir+spirv+derive)" : 35577
  "Backend + Memory + Sync" : 23812
  "Tooling (debug+inspector+tools+asset+ui)" : 24935
  "Math" : 1496
```

---

## 3. Core API — `lumina-core` (67,595 lines)

The heart of Lumina. Defines all GPU types, handles, pipelines, commands, and synchronization primitives.

### 3.1 Handle System

Lumina uses **generational type-safe handles** to prevent use-after-free on GPU resources:

```rust
pub struct Handle<T> {
    index: u32,
    generation: u32,
    _marker: PhantomData<T>,
}

// Type-safe aliases
pub type BufferHandle = Handle<BufferMarker>;
pub type TextureHandle = Handle<TextureMarker>;
pub type PipelineHandle = Handle<PipelineMarker>;
pub type ShaderHandle = Handle<ShaderMarker>;
pub type RenderPassHandle = Handle<RenderPassMarker>;
pub type FramebufferHandle = Handle<FramebufferMarker>;
pub type SamplerHandle = Handle<SamplerMarker>;
```

`HandleAllocator` manages free-list recycling with generation bumps:

```rust
let mut alloc = HandleAllocator::<BufferMarker>::new();
let handle = alloc.allocate();        // index=0, gen=0
alloc.deallocate(handle);             // returns to free list
let handle2 = alloc.allocate();       // index=0, gen=1 (different!)
assert_ne!(handle, handle2);          // old handle is now invalid
```

### 3.2 Traits

| Trait | Purpose | Methods |
|:------|:--------|:--------|
| `GpuData` | Marks types safe for GPU upload (`unsafe` trait) | `as_bytes()`, `from_bytes()`, `alignment()` |
| `GpuVertex` | Vertex format introspection | `attributes()`, `stride()` |
| `GpuUniforms` | Uniform block layout | `layout()` |

### 3.3 Buffers — Borrow-Checker GPU Safety

```rust
// Create a typed GPU buffer
let buffer = GpuBuffer::<Vertex>::new(1024);

// Staging: prepare data for deferred upload
let staging = StagingBuffer::new(&vertices);

// Borrow-checker-enforced access (like &/&mut in Rust)
let slice: BufferSlice<'_, Vertex> = buffer.slice(0..100);       // shared
let slice_mut: BufferSliceMut<'_, Vertex> = buffer.slice_mut(0..100); // exclusive
// Cannot have both at once — compile error!
```

### 3.4 Textures & Samplers

```rust
// Type-safe texture creation with format phantom type
let texture = GpuTexture::<Rgba8Unorm>::new(TextureCreateInfo {
    width: 1024,
    height: 1024,
    format: TextureFormat::Rgba8Unorm,
    usage: TextureUsage::SAMPLED | TextureUsage::TRANSFER_DST,
    ..Default::default()
});

// Pre-built sampler presets
let sampler = SamplerDesc::linear();      // bilinear + clamp
let sampler = SamplerDesc::nearest();     // point + clamp
let sampler = SamplerDesc::anisotropic(); // 16x aniso
let sampler = SamplerDesc::shadow();      // depth comparison
```

### 3.5 Pipelines — Full Builder Pattern

```rust
let pipeline = GraphicsPipelineBuilder::new()
    .vertex_shader(vs_handle)
    .fragment_shader(fs_handle)
    .vertex_input::<Vertex>()
    .topology(PrimitiveTopology::TriangleList)
    .rasterization(RasterizationState::default())
    .depth_test(DepthStencilState::depth_less())
    .color_blend(ColorBlendState::OPAQUE)
    .viewport(viewport)
    .scissor(scissor)
    .render_pass(render_pass, 0)
    .build()?;
```

**Blend presets:**

| Preset | Description |
|:-------|:------------|
| `BlendMode::OPAQUE` | No blending |
| `BlendMode::ALPHA` | Standard alpha blend |
| `BlendMode::ADDITIVE` | Additive (particles, glow) |
| `BlendMode::PREMULTIPLIED` | Pre-multiplied alpha |

### 3.6 Command Encoder

```rust
let mut encoder = CommandEncoder::new(CommandBufferLevel::Primary);

encoder
    .begin_render_pass(render_pass, framebuffer, clear_values)
    .bind_pipeline(pipeline_handle)
    .bind_vertex_buffer(0, vertex_buffer)
    .bind_index_buffer(index_buffer, IndexType::U32)
    .bind_descriptor_set(0, descriptor_set)
    .set_viewport(viewport)
    .set_scissor(scissor)
    .draw_indexed(index_count, 1, 0, 0, 0)
    .end_render_pass();

// 35 command types supported including:
// draws, compute, copies, barriers, debug labels, timestamps
```

### 3.7 Render Passes

```rust
let render_pass = RenderPassBuilder::new()
    .color_attachment(TextureFormat::Bgra8Unorm, LoadOp::Clear, StoreOp::Store)
    .depth_attachment(TextureFormat::Depth32Float, LoadOp::Clear, StoreOp::DontCare)
    .subpass(SubpassDesc {
        color_attachments: vec![AttachmentRef { index: 0, layout: ImageLayout::ColorOptimal }],
        depth_attachment: Some(AttachmentRef { index: 1, layout: ImageLayout::DepthOptimal }),
        ..Default::default()
    })
    .build()?;
```

### 3.8 Descriptors & Bindless

```rust
// Traditional descriptor sets
let layout = DescriptorSetLayoutDesc::new()
    .binding(DescriptorSetLayoutBinding::uniform_buffer(0, ShaderStageFlags::VERTEX))
    .binding(DescriptorSetLayoutBinding::sampled_image(1, ShaderStageFlags::FRAGMENT))
    .binding(DescriptorSetLayoutBinding::sampler(2, ShaderStageFlags::FRAGMENT))
    .build();

// Bindless (GPU-driven rendering) — massive descriptor arrays
let config = BindlessHeapConfig::default(); // 500K images, 100K buffers
let mut heap = BindlessHeap::new(config);
let index: BindlessIndex = heap.allocate_sampled_image(texture);
// Pass `index` to shader — shader indexes into global array
```

### 3.9 Synchronization

| Type | Purpose |
|:-----|:--------|
| `FenceHandle` | CPU↔GPU sync — wait for GPU to finish |
| `SemaphoreHandle` | GPU↔GPU sync — queue ordering |
| `EventHandle` | Fine-grained GPU sync |
| `MemoryBarrier` | Global memory ordering |
| `BufferMemoryBarrier` | Buffer-scoped barrier |
| `ImageMemoryBarrier` | Image layout transitions |

### 3.10 Advanced Features

| Feature | Module | Description |
|:--------|:-------|:------------|
| **Mesh Shaders** | `mesh_shader` | Meshlet bounds, task/mesh shader stages, Nanite-compatible |
| **Work Graphs** | `work_graph` | GPU-driven compute DAG (D3D12 Work Graphs style) |
| **Bindless** | `bindless` | 500K+ descriptors, generational handles |
| **Swapchain** | `swapchain` | VSync, present modes, surface capabilities |

---

## 4. Shader Compilation Chain

```mermaid
flowchart LR
  subgraph Source
    RUST["Rust Code\n+ #[shader] macros"]
    GLSL["GLSL-style\nSource"]
  end

  subgraph Compile
    DERIVE["lumina-derive\n30 proc macros"]
    SHADER["lumina-shader\nCompiler Frontend"]
  end

  subgraph IR
    LIR["lumina-ir\nSSA + CFG + Dom Trees\nOptimization Passes"]
  end

  subgraph Backend
    SPIRV["lumina-spirv\nSPIR-V 1.0–1.6\nCode Generation"]
  end

  subgraph Output
    BIN["SPIR-V Binary\n(for Vulkan/GPU)"]
  end

  RUST --> DERIVE --> LIR
  GLSL --> SHADER --> LIR
  LIR --> SPIRV --> BIN
```

### 4.1 Shader Macros (`lumina-derive`)

30 procedural macros for writing shaders in Rust:

```rust
use lumina_derive::*;

#[shader_module]
mod my_shader {
    #[vertex_shader]
    fn vs_main(
        #[vertex_input] position: Vec3,
        #[vertex_input] normal: Vec3,
        #[uniform_buffer(set = 0, binding = 0)] mvp: Mat4,
    ) -> #[position] Vec4 {
        mvp * Vec4::from(position, 1.0)
    }

    #[fragment_shader]
    fn fs_main(
        #[stage_input] color: Vec4,
        #[sampled_texture(set = 0, binding = 1)] albedo: Texture2D,
        #[sampler(set = 0, binding = 2)] samp: Sampler,
    ) -> #[color_output] Vec4 {
        texture_sample(albedo, samp, color.xy())
    }
}
```

**All supported shader stages:**

| Category | Macros |
|:---------|:-------|
| Classic | `#[vertex_shader]`, `#[fragment_shader]`, `#[compute_shader]`, `#[geometry_shader]`, `#[tess_control_shader]`, `#[tess_eval_shader]` |
| Mesh | `#[mesh_shader]`, `#[task_shader]` |
| Ray Tracing | `#[ray_generation_shader]`, `#[closest_hit_shader]`, `#[miss_shader]`, `#[any_hit_shader]`, `#[intersection_shader]`, `#[callable_shader]` |
| Resources | `#[uniform_buffer]`, `#[storage_buffer]`, `#[sampled_texture]`, `#[storage_texture]`, `#[sampler]`, `#[push_constant]` |
| Derives | `#[derive(GpuVertex)]`, `#[derive(GpuUniforms)]`, `#[derive(GpuData)]` |

### 4.2 Compiler IR (`lumina-ir`)

Full compiler infrastructure:

| Component | Description |
|:----------|:------------|
| **SSA Form** | Static Single Assignment construction/destruction |
| **CFG** | Control flow graph analysis |
| **Dominator Trees** | Domination frontier computation |
| **Optimization Passes** | Dead code elimination, constant folding, inlining, etc. |
| **Intrinsics** | Built-in GPU operations |
| **Validation** | IR correctness verification |

### 4.3 SPIR-V Code Generation (`lumina-spirv`)

| Feature | Details |
|:--------|:--------|
| **SPIR-V versions** | 1.0 through 1.6 |
| **Generator magic** | `0x4C554D49` ("LUMI") |
| **Modules** | encoder, decoder, types, instructions, optimizer, validator, reflection, extensions |
| **Errors** | 14 error variants with `SpirVResult<T>` |

---

## 5. Rendering Engine

### 5.1 Render Graph (`lumina-render`)

```rust
use lumina_render::*;

let mut graph = RenderGraph::new();

// Declare resources
let depth = graph.create_texture("depth", TextureDesc::depth(1920, 1080));
let color = graph.create_texture("color", TextureDesc::color(1920, 1080));

// Add passes
graph.add_pass("geometry", |pass| {
    pass.write_color(color);
    pass.write_depth(depth);
    pass.execute(|cmd| {
        // Record draw commands
    });
});

graph.add_pass("post-process", |pass| {
    pass.read_texture(color);
    pass.write_color(swapchain);
    pass.execute(|cmd| {
        // Tone mapping, bloom, etc.
    });
});

// Compile + execute
graph.compile()?;
graph.execute()?;
```

**Advanced render features:**

| Module | Types | Description |
|:-------|:------|:------------|
| `hybrid_rt` | `HybridRenderer`, `RtAccelerationStructure` | Combined rasterization + ray tracing |
| `neural` | `NeuralUpscaler`, `NeuralDenoiser` | AI-powered upscaling (DLSS/FSR style) |
| `volumetric` | `VolumetricRenderer`, `FogVolume` | Volumetric lighting and fog |
| `gi` | `GiProbe`, `GiRenderer` | Global illumination |
| `terrain` | `TerrainRenderer`, `HeightField` | GPU-driven terrain |
| `ocean` | `OceanRenderer`, `OceanSpectrum` | FFT ocean simulation |
| `particles` | `ParticleSystem`, `ParticleEmitter` | GPU particle systems |
| `atmosphere` | `AtmosphereRenderer`, `AtmosphereParams` | Atmospheric scattering |

### 5.2 3D Renderer (`lumina-3d`)

```rust
use lumina_3d::*;

let config = RendererConfig {
    width: 1920,
    height: 1080,
    hdr: true,
    msaa: MsaaSamples::X4,
    quality: QualityPreset::High,
    features: RenderFeatures {
        pbr: true,
        shadows: true,
        gi: true,
        ao: true,
        ssr: true,
        bloom: true,
        ..Default::default()
    },
};

let mut renderer = Renderer3D::new(config);

// Submit renderables
renderer.submit(Renderable {
    mesh: mesh_handle,
    material: material_handle,
    transform: Transform::from_position(Vec3::new(0.0, 0.0, 0.0)),
    bounds: BoundingBox::unit(),
    blend_mode: BlendMode::Opaque,
});

// Render frame
let stats = renderer.render(camera)?;
// stats.draw_calls, stats.triangles, stats.gpu_time_ms
```

### 5.3 Scene Graph (`lumina-scene`)

```rust
use lumina_scene::*;

let mut scene = Scene::new();

// Node-based hierarchy + ECS hybrid
let root = scene.create_node("root");
let child = scene.create_child(root, "mesh_object");

// Attach ECS components
scene.add_component(child, MeshComponent { mesh_id: 0, submesh: 0 });
scene.add_component(child, MaterialComponent { material_id: 0 });
scene.set_transform(child, Transform::from_position(Vec3::new(1.0, 0.0, 0.0)));

// Cull + batch for rendering
let batch: RenderBatch = scene.prepare_render(camera_frustum);
// batch contains culled, sorted, instanced items ready for GPU
```

---

## 6. Material System (`lumina-material`)

### PBR Material Properties

```rust
use lumina_material::*;

let material = PbrMaterial {
    base_color: Vec4::new(1.0, 0.8, 0.6, 1.0),
    metallic: 0.0,
    roughness: 0.5,
    normal_scale: 1.0,
    occlusion_strength: 1.0,
    emissive: Vec3::ZERO,
    alpha_mode: AlphaMode::Opaque,
    double_sided: false,
    // Textures
    base_color_texture: Some(texture_handle),
    normal_texture: Some(normal_handle),
    metallic_roughness_texture: Some(mr_handle),
    ..Default::default()
};
```

**Supported PBR extensions (glTF-compatible):**

| Extension | Types |
|:----------|:------|
| Metallic-Roughness | `PbrMaterial`, `PbrMetallicRoughness` |
| Specular-Glossiness | `SpecularGlossiness` |
| Clear Coat | `ClearCoat` |
| Sheen | `Sheen` |
| Transmission | `Transmission` |
| Volume | `Volume` |
| Iridescence | `Iridescence` |

### Shader Graph

```rust
// Node-based material authoring
let mut graph = ShaderGraph::new();
let tex_node = graph.add_node(TextureNode::new(albedo_texture));
let mul_node = graph.add_node(MathNode::Multiply);
graph.connect(tex_node, 0, mul_node, 0);
graph.connect(color_node, 0, mul_node, 1);
graph.set_output(mul_node, 0, MaterialOutput::BaseColor);
let compiled = graph.compile()?;
```

---

## 7. GPU Geometry (`lumina-mesh`)

### Meshlet Pipeline (Nanite-style)

```mermaid
flowchart LR
  INPUT["Input Mesh\nVertices + Indices"] --> SPLIT["Meshlet\nSplitter"]
  SPLIT --> BOUNDS["Bounds\nCalculator"]
  BOUNDS --> LOD["LOD\nGenerator"]
  LOD --> COMPRESS["Geometry\nCompression"]
  COMPRESS --> STREAM["GPU\nStreaming"]
  STREAM --> RENDER["Mesh Shader\nRendering"]
```

| Module | Key Types | Description |
|:-------|:----------|:------------|
| `geometry` | `Mesh`, `Vertex`, `MeshTopology` | Core mesh representation |
| `meshlet` | `Meshlet`, `MeshletData`, `MeshletBuildConfig` | 64-vertex clusters |
| `virtual_geo` | `VirtualMesh`, `VirtualGeometryConfig` | Nanite-style streaming |
| `lod` | `LodChain`, `LodLevel`, `LodSelector` | Automatic LOD |
| `streaming` | `MeshStreamer`, `StreamRequest` | GPU geometry streaming |
| `compression` | `CompressedMesh`, `CompressionConfig` | Quantization + delta encoding |
| `blas` | `BlasBuilder`, `BlasInput` | Ray tracing acceleration structures |

---

## 8. GPU Memory Management (`lumina-memory`)

### Allocator Strategies

| Allocator | Type | Best For |
|:----------|:-----|:---------|
| **TLSF** | Two-Level Segregated Fit | General-purpose, O(1) alloc/free |
| **Buddy** | Power-of-2 blocks | Large allocations, low fragmentation |
| **Linear** | Bump allocator | Per-frame scratch memory |

### Memory Architecture

```rust
use lumina_memory::*;

// Create GPU heap
let heap = GpuHeap::new(heap_config);

// Allocate with strategy
let alloc = heap.allocate(MemoryRequirements {
    size: 1024 * 1024,
    alignment: 256,
    memory_type: MemoryLocation::GpuOnly,
})?;

// Staging + streaming
let staging = StagingAllocator::new(staging_config);
let upload = staging.stage_buffer(&data)?;

// Pool allocator for uniform buffers
let pool = MemoryPool::new(pool_config);
```

**Advanced features:** LZ4/ZSTD compression, content-hash deduplication, defragmentation.

---

## 9. Backend Abstraction (`lumina-backend`)

### Supported APIs

| Backend | Feature Flag | Status |
|:--------|:-------------|:-------|
| Vulkan | `vulkan` | Primary target |
| Metal | `metal` | Planned |
| DX12 | `dx12` | Planned |
| WebGPU | `webgpu` | Planned |
| Software | *(none)* | Fallback |

### Backend Modules

| Module | Key Types | Description |
|:-------|:----------|:------------|
| `device` | `Device`, `DeviceConfig`, `DeviceCapabilities` | GPU device management |
| `command` | `CommandPool`, `CommandBuffer` | Command recording + submission |
| `pipeline` | `PipelineState`, `PipelineLayout` | Pipeline objects |
| `descriptor` | `DescriptorPool`, `DescriptorSet` | Resource binding |
| `memory` | `MemoryAllocator`, `MemoryBlock` | Backend memory |
| `render_pass` | `RenderPass`, `Framebuffer` | Render targets |
| `swapchain` | `Swapchain`, `Surface` | Window presentation |
| `sync` | `Fence`, `Semaphore`, `Timeline` | Synchronization |
| `query` | `QueryPool`, `QueryType` | GPU queries |
| `transfer` | `TransferQueue`, `TransferOp` | Upload/download |
| `shader` | `ShaderModule`, `ShaderStage` | Shader management |
| `texture` | `TextureView`, `TextureBarrier` | Image management |
| `compute` | `ComputeDispatch`, `ComputeState` | Compute pipeline |
| `extensions` | *(advanced GPU features)* | Vendor extensions |
| `bindless` | *(bindless resource model)* | GPU-driven |
| `ray_tracing` | *(RT pipeline)* | Ray tracing |
| `mesh_shader` | *(mesh pipeline)* | Mesh shading |

---

## 10. Tooling & Debug

### 10.1 Debug & Validation (`lumina-debug`)

```rust
use lumina_debug::*;

let debug = DebugContext::new(DebugConfig {
    validation: true,
    gpu_profiling: true,
    capture: true,
    markers: true,
    ..Default::default()
});

// GPU profiling with hardware counters
let profiler = GpuProfiler::new(profiler_config);
profiler.begin_frame();
profiler.begin_zone("geometry_pass");
// ... render ...
profiler.end_zone();
let stats = profiler.end_frame();
// 40+ hardware counter types available
```

### 10.2 Frame Inspector (`lumina-inspector`)

| Module | Description |
|:-------|:------------|
| `capture` | GPU frame capture (64MB buffer) |
| `timeline` | Draw call timeline |
| `resources` | Live resource inspection |
| `shader_debug` | Shader step-through |
| `mesh_viewer` | Geometry visualization |
| `texture_viewer` | Texture/mipmap viewer |
| `state` | Pipeline state inspector |

### 10.3 Asset Pipeline (`lumina-asset`)

```mermaid
flowchart LR
  SRC[".fbx / .gltf\n.png / .exr"] --> IMPORT["Import\nParser"]
  IMPORT --> PROCESS["Process\nCompress + LOD"]
  PROCESS --> PACK["Pack\n.lumesh / .lumtex\n.lummat"]
  PACK --> CACHE["Content-Addressed\nStorage"]
  CACHE --> STREAM["Runtime\nStreaming"]
```

**Custom formats:** `.lumesh` (mesh), `.lumtex` (texture), `.lummat` (material) — designed for zero-copy GPU loading.

**Texture compression:** BC7, ASTC, ETC2.

### 10.4 UI Framework (`lumina-ui`)

| Module | Description |
|:-------|:------------|
| `immediate` | ImGui-style debug UI |
| `retained` | Reactive retained-mode UI |
| `widgets` | Widget library |
| `layout` | CSS flexbox-style layout engine |
| `style` | Styling system |
| `theme` | Dark/light theme engine |
| `text` | SDF text rendering |
| `input` | Input state management |
| `renderer` | Render command generation |
| `animation` | Hardware-accelerated animations |

---

## 11. Mathematics (`lumina-math`)

All types are `#[repr(C)]` for GPU compatibility:

| Type | Description |
|:-----|:------------|
| `Vec2`, `Vec3`, `Vec4` | f32 vectors |
| `IVec2`, `IVec3`, `IVec4` | i32 vectors |
| `UVec2`, `UVec3`, `UVec4` | u32 vectors |
| `Mat2`, `Mat3`, `Mat4` | f32 matrices |
| `Quat` | Quaternion rotation |
| `AABB` | Axis-aligned bounding box |
| `Sphere` | Bounding sphere |
| `Plane` | Plane (normal + distance) |
| `Ray` | Origin + direction |
| `Frustum` | 6-plane view frustum |
| `LinearColor` | Linear-space HDR color |

Key operations: `dot`, `cross`, `normalize`, `lerp`, `slerp`, `inverse`, `transpose`, `perspective`, `look_at`, frustum culling.

---

## 12. Feature Flags Reference

### `lumina-core`

| Feature | Description |
|:--------|:------------|
| `std` *(default)* | Standard library support |
| `validation` | Runtime validation checks |
| `ray-tracing` | Ray tracing types |

### `lumina-render`

| Feature | Description |
|:--------|:------------|
| `ray-tracing` | Hybrid ray tracing passes |
| `mesh-shaders` | Mesh shader support |
| `neural` | AI upscaling/denoising |
| `virtual-geometry` | Nanite-style virtual geometry |

### `lumina-pipeline`

| Feature | Description |
|:--------|:------------|
| `hot-reload` | Runtime shader reloading |
| `persistent-cache` | Disk-persistent pipeline cache |
| `bindless` | Bindless descriptor support |
| `mesh-shaders` | Mesh shader pipelines |
| `ray-tracing` | RT pipeline objects |

### `lumina-material`

| Feature | Description |
|:--------|:------------|
| `shader-graph` | Node-based shader authoring |
| `hot-reload` | Runtime material reloading |
| `virtual-textures` | Virtual/streaming textures |
| `gpu-instancing` | GPU-driven instancing |
| `layered-materials` | Layer blending |

### `lumina-mesh`

| Feature | Description |
|:--------|:------------|
| `virtual-geometry` | Nanite-style virtual geometry |
| `meshlets` | Meshlet generation & rendering |
| `mesh-shaders` | Hardware mesh shader support |
| `gpu-driven` | GPU-driven culling/rendering |
| `streaming` | Geometry streaming |
| `auto-lod` | Automatic LOD generation |
| `compression` | Geometry compression |
| `ray-tracing` | BLAS construction |

### `lumina-memory`

| Feature | Description |
|:--------|:------------|
| `defragmentation` | Memory defragmentation |
| `compression` | GPU data compression (LZ4/ZSTD) |
| `deduplication` | Content-hash deduplication |
| `statistics` | Allocation statistics |

### `lumina-3d`

| Feature | Description |
|:--------|:------------|
| `pbr` | Physical-based rendering |
| `shadows` | Shadow mapping |
| `gi` | Global illumination |
| `post-fx` | Post-processing effects |
| `atmosphere` | Atmospheric scattering |
| `volumetrics` | Volumetric effects |
| `raytracing` | Ray tracing |
| `quality-low/medium/high/ultra` | Quality presets |

---

## 13. Dependency Graph

```mermaid
graph BT
  MATH["lumina-math\n(0 deps)"]
  CORE["lumina-core\n(bitflags)"]
  IR["lumina-ir"] --> CORE
  IR --> MATH
  SPIRV["lumina-spirv"] --> IR
  SPIRV --> CORE
  SHADER["lumina-shader"] --> CORE
  BACKEND["lumina-backend"] --> CORE
  BACKEND --> MATH
  MEM["lumina-memory"] --> CORE
  SYNC["lumina-sync"] --> CORE
  DEBUG["lumina-debug"] --> CORE
  ASSET["lumina-asset"] --> CORE
  RENDER["lumina-render"] --> CORE
  RENDER --> MATH
  PIPE["lumina-pipeline"] --> CORE
  PIPE --> MATH
  MAT["lumina-material"] --> CORE
  MAT --> MATH
  MAT --> PIPE
  MESH["lumina-mesh"] --> CORE
  MESH --> MATH
  R3D["lumina-3d"] --> CORE
  R3D --> BACKEND
  SCENE["lumina-scene"] --> CORE
  SCENE --> R3D
  INSP["lumina-inspector"] --> CORE
  INSP --> TOOLS
  TOOLS["lumina-tools\n(0 deps)"]
  UI["lumina-ui\n(0 deps)"]
  DERIVE["lumina-derive\n(proc-macro)"] -.->|dev| IR
  DERIVE -.->|dev| SPIRV
  DERIVE -.->|dev| CORE
```

---

## 14. Audit Findings

### 🔴 Critical

| # | Finding | Location |
|:--|:--------|:---------|
| C1 | **`lumina-cli` is an empty dead placeholder** — Cargo.toml doesn't exist, src/lib.rs is empty. Listed in neither workspace members nor anywhere else. | `lumina-cli/` |
| C2 | **Feature flags declared but never gated** — Modules are always compiled regardless of feature flags (`#[cfg(feature = "...")]` not used on `mod` declarations) | All rendering crates |

### 🟠 Medium

| # | Finding | Location |
|:--|:--------|:---------|
| M1 | **Synchronization type duplication** — `Fence`, `Semaphore`, `Event`, `Barrier` defined in both `lumina-core` and `lumina-sync`, and again in `lumina-backend` | core, sync, backend |
| M2 | **Debug/Inspector overlap** — Both `lumina-debug` and `lumina-inspector` provide capture, profiling, and validation with no clear boundary | debug, inspector |
| M3 | **`lumina-3d` skips mid-layer crates** — Depends on `lumina-backend` but NOT on `lumina-render`, `lumina-pipeline`, `lumina-material`, or `lumina-mesh`. Duplicates internal render graph, LOD, and culling logic | lumina-3d |
| M4 | **`lumina-tools` and `lumina-ui` have zero dependencies** — No connection to any Lumina crate, likely mostly stubs or self-contained duplicates | tools, ui |
| M5 | **`lumina-asset` uses toy XOR hash** — Content-addressed storage uses a non-cryptographic rolling XOR as `ContentHash` | lumina-asset |
| M6 | **Edition inconsistency** — Mix of edition 2021 (core, render, pipeline, material, mesh, shader, ir, derive) and 2024 (spirv, debug, asset, ui, inspector, 3d, scene) | workspace |

### 🟡 Low

| # | Finding | Location |
|:--|:--------|:---------|
| L1 | **Nightly-only features** — `lumina-shader` uses `#![feature(min_specialization)]` (stable since 1.36), `lumina-ui` uses `#![feature(trait_alias)]` | shader, ui |
| L2 | **Heavy glob re-exports** at crate root in `lumina-backend`, `lumina-ir`, `lumina-inspector`, `lumina-asset` risk namespace pollution | multiple |
| L3 | **`Transform` defined in multiple crates** — `lumina-3d` (lib.rs) and `lumina-scene` (transform module) have separate `Transform` types | 3d, scene |
| L4 | **`no_std` but many crates use `alloc`** — All crates are `#![no_std]` but import `extern crate alloc` and use `Vec`, `String`, `BTreeMap` extensively | all |
| L5 | **`lumina-ir` has contradictory feature** — `no-optimization` feature is redundant when you can just not enable `optimization` | lumina-ir |

### ℹ️ Info

| # | Finding |
|:--|:--------|
| I1 | Only `bitflags` is used as an external dependency across the entire stack (plus `proc-macro2`/`quote`/`syn` for the derive crate) — extremely minimal external footprint |
| I2 | `lumina-core` at 67,595 lines is larger than many entire graphics engines — consider splitting into `lumina-core-types`, `lumina-core-pipeline`, `lumina-core-commands` |
| I3 | MAGMA GPU driver (`drivers/gpu/`) is referenced in docs but the directory is empty — Lumina currently has no actual hardware backend |
| I4 | The shader compilation chain (`shader` → `ir` → `spirv`) is a real compiler with SSA, dominators, and optimization passes — impressive infrastructure |
| I5 | Total codebase (197K lines) is comparable to mid-size graphics engines like bgfx (~120K) or sokol (~50K) |

---

## 15. Workspace Configuration

### Current Workspace Members

```toml
[workspace]
members = [
    # Core crates (Phase 1-2)
    "lumina-core", "lumina-math", "lumina-shader",
    "lumina-ir", "lumina-spirv", "lumina-derive",
    # Advanced Rendering (Phase 3)
    "lumina-render", "lumina-pipeline", "lumina-material", "lumina-mesh",
    # Backend Integration (Phase 4)
    "lumina-backend", "lumina-sync", "lumina-memory", "lumina-debug",
]
```

**Not in workspace** (orphaned/planned): `lumina-3d`, `lumina-scene`, `lumina-ui`, `lumina-tools`, `lumina-inspector`, `lumina-asset`, `lumina-cli`

### Phased Rollout

| Phase | Crates | Status |
|:------|:-------|:-------|
| **Phase 1** — Foundation | `lumina-core`, `lumina-math` | ✅ In workspace |
| **Phase 2** — Shader Chain | `lumina-shader`, `lumina-ir`, `lumina-spirv`, `lumina-derive` | ✅ In workspace |
| **Phase 3** — Rendering | `lumina-render`, `lumina-pipeline`, `lumina-material`, `lumina-mesh` | ✅ In workspace |
| **Phase 4** — Backend | `lumina-backend`, `lumina-sync`, `lumina-memory`, `lumina-debug` | ✅ In workspace |
| **Phase 5** — High-Level | `lumina-3d`, `lumina-scene`, `lumina-ui`, `lumina-inspector`, `lumina-asset`, `lumina-tools` | ⏳ Not in workspace |

---

## 16. Quick Reference — Key Types

| Type | Crate | Purpose |
|:-----|:------|:--------|
| `Handle<T>` | core | Generational type-safe GPU handle |
| `GpuBuffer<T>` | core | Typed GPU buffer |
| `GpuTexture<F>` | core | Format-typed GPU texture |
| `CommandEncoder` | core | GPU command recording |
| `GraphicsPipelineBuilder` | core | Pipeline construction |
| `BindlessHeap` | core | GPU-driven descriptor array |
| `RenderGraph` | render | Frame render graph |
| `Renderer3D` | 3d | High-level 3D renderer |
| `Scene` | scene | Scene graph + ECS |
| `PbrMaterial` | material | PBR material |
| `Mesh` / `Meshlet` | mesh | Geometry + meshlets |
| `Device` | backend | GPU device abstraction |
| `GpuHeap` | memory | GPU memory allocator |
| `ShaderGraph` | material | Node-based material authoring |
| `InferenceEngine` | ir | SSA IR compilation |
| `SpirVModule` | spirv | SPIR-V binary module |
| `DebugContext` | debug | Validation + profiling |
| `Inspector` | inspector | Frame debugger |
| `UiContext` | ui | UI framework entry |

---

**See also:** [[Subsystem — NEXUS]] · [[Architecture Overview]] · [[Home]]
