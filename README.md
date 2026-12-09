# Awesome AI Archviz [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> AI-assisted architectural visualization: turning photos, plans and building models into renders and walkthroughs.

The sections follow the order of a project: capture the existing space, draw the plan, model and furnish it, add the site, render it, then walk through it. Most entries are either models that turn pictures into geometry, or MCP servers and skills that let an AI agent operate design software.

The tag after each name is the project's license. `non-commercial`, `custom license` and `no license` mean you should read the terms before using the project on paid work. Licenses were read from each repository on 2026-12-01. Projects are listed because they fit this workflow, and they have not been benchmarked against each other. Repositories with no commits in two years are in [inactive.md](inactive.md).

## Contents

- [Capture](#capture)
  - [End to end](#end-to-end)
  - [Reconstruction models](#reconstruction-models)
  - [Floor plans and room layouts](#floor-plans-and-room-layouts)
  - [Scan to BIM](#scan-to-bim)
- [Plans as code](#plans-as-code)
  - [Floor plan generation research](#floor-plan-generation-research)
- [Furnishing and scene generation](#furnishing-and-scene-generation)
  - [Layouts and scenes](#layouts-and-scenes)
  - [3D assets](#3d-assets)
- [MCP servers](#mcp-servers)
  - [Blender](#blender)
  - [SketchUp](#sketchup)
  - [AutoCAD](#autocad)
  - [Revit and Navisworks](#revit-and-navisworks)
  - [Rhino and Grasshopper](#rhino-and-grasshopper)
  - [Archicad](#archicad)
  - [3ds Max](#3ds-max)
  - [FreeCAD, OpenSCAD and open modelers](#freecad-openscad-and-open-modelers)
  - [IFC and openBIM](#ifc-and-openbim)
  - [Real-time engines](#real-time-engines)
  - [Image generation](#image-generation)
  - [GIS](#gis)
  - [Simulation and takeoff](#simulation-and-takeoff)
- [Agent skills](#agent-skills)
- [BIM and computational design](#bim-and-computational-design)
- [CAD as code](#cad-as-code)
- [Rendering](#rendering)
- [Splats and walkthroughs](#splats-and-walkthroughs)
- [Site and context](#site-and-context)
- [Climate, energy and structure](#climate-energy-and-structure)
- [Datasets](#datasets)
- [Related lists](#related-lists)

## Capture

Turn listing photos, phone video or laser scans into cameras, depth, point clouds, room layouts and floor plans.

### End to end

- [OpenHouse 3D](https://github.com/yunfanye/openhouse-3d) `MIT` - Turns real-estate listing photos into a 3D house model and a walkthrough video using camera solving, procedural Blender modeling and headless Cycles renders.
- [Roomsmith](https://github.com/Rumeasiyan/roomsmith) `MIT` - Interior design agent that turns room photos into scaled floor plans, wall elevations, renders and a design report.
- [SpatialLM](https://github.com/manycore-research/SpatialLM) `custom license` - Language model that reads a room point cloud and writes out walls, doors, windows and object boxes as structured code.
- [mesh2cad](https://github.com/emirmrkaljevic/mesh2cad) `MIT` - Converts STL, OBJ and PLY meshes into editable STEP and parametric CadQuery, OpenSCAD or FreeCAD models, with a CLI and an MCP server.

### Reconstruction models

- [VGGT](https://github.com/facebookresearch/vggt) `custom license` - Feed-forward model that predicts cameras, depth and point maps from one or many photos.
- [MapAnything](https://github.com/facebookresearch/map-anything) `Apache-2.0` - Feed-forward metric 3D reconstruction from images.
- [DUSt3R](https://github.com/naver/dust3r) `non-commercial` - Dense 3D reconstruction from uncalibrated, unposed photos.
- [MASt3R](https://github.com/naver/mast3r) `non-commercial` - DUSt3R successor that adds dense image matching grounded in 3D.
- [COLMAP](https://github.com/colmap/colmap) `BSD-3-Clause` - Structure-from-motion and multi-view stereo, the usual way to solve cameras for photogrammetry and splats.
- [SHARP](https://github.com/apple-aiml-research/ml-sharp) `custom license` - Synthesizes nearby views from a single photo in under a second.
- [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) `Apache-2.0` - Monocular depth estimation, useful for depth-conditioned renders and rough massing from one photo.

### Floor plans and room layouts

- [SceneScript](https://github.com/facebookresearch/scenescript) `non-commercial` - Describes a scanned room as a sequence of structured commands for walls, doors, windows and boxes.
- [RoomFormer](https://github.com/ywyue/RoomFormer) `MIT` - Single-stage floor plan reconstruction from point clouds, output as room polygons.
- [HorizonNet](https://github.com/sunset1995/HorizonNet) `MIT` - Estimates room layout from a single 360° panorama.
- [floorplan-to-3d](https://github.com/Yytsi/floorplan-to-3d) `MIT` - Segments floor plans with a network trained on CubiCasa5k, then extrudes walls, doors and windows for a browser viewer.

### Scan to BIM

- [Scan-to-BIM](https://github.com/LTTM/Scan-to-BIM) `no license` - Research code for automated scan-to-BIM through point cloud instance segmentation.

## Plans as code

File formats and editors that store the building as data an agent can read and edit.

- [ArchLang](https://github.com/ChanMeng666/archlang) `MIT` - Floor plans as code: the agent writes ArchLang, and the compiler draws a dimensioned plan (SVG, DXF, PDF) and reports what is wrong.
- [Pascal Editor](https://github.com/pascalorg/editor) `MIT` - Browser-first 3D architecture editor for AECO with scan-to-BIM, an MCP server and a CLI.
- [3D New Era AI](https://github.com/leandrodaf/3d-new-era-ai) `Apache-2.0` - Home design and floor plan editor in Rust with a built-in MCP server, so an agent can draw walls and furnish rooms.
- [OpenConstructionDesign](https://github.com/datadrivenconstruction/OpenConstructionDesign) `AGPL-3.0` - CAD-BIM editor in Rust with IFC import and export, MCP and Lua scripting.
- [MutinyBIM](https://github.com/permitzip/mutinybim) `Apache-2.0` - Building model engine with a script-first tool server, so people and agents edit the same model.
- [OpenCalque](https://github.com/laurent512/opencalque) `MIT` - Architectural 2D editor with a Figma-like interface and a local CLI for agent workflows.
- [Aedifex](https://github.com/TangSY/aedifex) `MIT` - Architectural 3D editor with an assistant that builds walls, doors, windows and furniture from natural language.
- [BimDown](https://github.com/NovaShang/BimDown) `MIT` - Plain-text BIM format: a building as a folder of CSV tables and GeoJSON geometry that agents can edit, diff and query with SQL.
- [openPlan3D](https://github.com/laanlabs/openPlan3D) `MIT` - Floor plan editor in 2D and 3D, built with SvelteKit and Three.js.
- [Arcada](https://github.com/mehanix/arcada) `Apache-2.0` - Floor plan creator and interior design tool built with React and Pixi.js.
- [House Planner](https://github.com/egmalt/house-planner) `MIT` - Self-hosted true-scale 2D and 3D house planner with services layouts and a priced bill of materials.
- [blueprint3d-modern](https://github.com/charmlinn/blueprint3d-modern) `MIT` - TypeScript rewrite of the blueprint3d floor planner.

### Floor plan generation research

- [HouseDiffusion](https://github.com/aminshabani/house_diffusion) `non-commercial` - Generates vector floor plans with a diffusion model.

## Furnishing and scene generation

Lay out furniture, generate whole rooms, and produce the 3D assets to fill them.

### Layouts and scenes

- [Holodeck](https://github.com/allenai/Holodeck) `Apache-2.0` - Generates furnished 3D environments from a text prompt.
- [Infinigen](https://github.com/princeton-vl/infinigen) `BSD-3-Clause` - Procedural generator of photorealistic scenes in Blender, including indoor rooms.
- [SpatialGen](https://github.com/manycore-research/SpatialGen) `MIT` - Generates 3D indoor scenes guided by a layout.
- [LayoutVLM](https://github.com/sunfanyunn/LayoutVLM) `no license` - Optimizes 3D object layouts from language instructions with a vision-language model.
- [InstructScene](https://github.com/chenguolin/InstructScene) `MIT` - Instruction-driven indoor scene synthesis with a semantic graph prior.
- [DiffuScene](https://github.com/tangjiapeng/DiffuScene) `custom license` - Diffusion model for indoor scene synthesis.
- [Scene Language](https://github.com/zzyunzhi/scene-language) `MIT` - Represents scenes as programs, words and embeddings for text- or image-driven generation.
- [HunyuanWorld 1.0](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) `custom license` - Generates explorable 3D worlds from text or an image; the license excludes the EU, UK and South Korea.

### 3D assets

- [TRELLIS](https://github.com/microsoft/TRELLIS) `MIT` - Generates 3D assets from text or images.
- [Hunyuan3D 2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) `custom license` - High-resolution textured 3D asset generation; the license excludes the EU, UK and South Korea.
- [TripoSR](https://github.com/VAST-AI-Research/TripoSR) `MIT` - Fast 3D object reconstruction from a single image.
- [SAM 3D Objects](https://github.com/facebookresearch/sam-3d-objects) `custom license` - Reconstructs objects in a photo in 3D.

## MCP servers

Servers that let an agent operate a design tool directly.

### Blender

- [Blender MCP](https://github.com/ahujasid/mcp-for-blender) `GPL-3.0` - Community add-on and server for controlling Blender from any LLM client.

### SketchUp

*The host application is commercial software; these servers need a licensed copy of it.*

- [SketchUp MCP](https://github.com/mhyrr/sketchup-mcp) `no license` - MCP server for SketchUp.
- [ADAI SketchUp Skill MCP](https://github.com/laowang-wy/adai-sketchup-skill-mcp) `CPAL-1.0` - SketchUp MCP server and skill with managed Ruby transactions and geometry readback.
- [Supex](https://github.com/darwin/supex) `MIT` - Bridge between SketchUp and AI agents.

### AutoCAD

- [AutoCAD MCP](https://github.com/U-C4N/Autocad-MCP) `MIT` - More than 240 tools to draw, edit and read DWG and DXF, either through live AutoCAD or headless on ezdxf with no AutoCAD installed.
- [dwg-mcp](https://github.com/bimwright/dwg-mcp) `Apache-2.0` - Local MCP gateway for AutoCAD 2022-2027 to query, draft and edit DWG, with DXF export and C# scripting; needs AutoCAD.

### Revit and Navisworks

*The host application is commercial software; these servers need a licensed copy of it.*

- [rvt-mcp](https://github.com/bimwright/rvt-mcp) `Apache-2.0` - Local .NET MCP gateway for Revit 2022-2027 to query and edit elements, views, schedules and families.
- [mcp-servers-for-revit](https://github.com/mcp-servers-for-revit/mcp-servers-for-revit) `MIT` - Fork of the archived revit-mcp server.
- [mcp-server-for-revit-python](https://github.com/mcp-servers-for-revit/mcp-server-for-revit-python) `MIT` - Python MCP server for Revit from the same organization.
- [AEC Model Bridge](https://github.com/Sam-AEC/aec-model-bridge) `GPL-3.0` - MCP server and native Revit add-in for model inspection, QA checks and controlled AI-assisted changes.
- [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp) `Apache-2.0` - MCP for Revit 2023-2027 that ships as a Windows installer with the runtime included.
- [Zexus](https://github.com/QuanZ827/zexus) `Apache-2.0` - In-process Revit agent with dynamic C# execution and a guardrail system.
- [Naviscoord MCP](https://github.com/HorizunGroup/naviscoord-mcp) `MIT` - MCP server for Navisworks Manage 2024-2026 for clash detection and coordination workflows.

### Rhino and Grasshopper

*The host application is commercial software; these servers need a licensed copy of it.*

- [RhinoMCP](https://github.com/jingcheng-chen/rhinomcp) `MIT` - Connects Rhino to AI agents over MCP.
- [RhinoAI](https://github.com/mcneel/RhinoAI) `MIT` - AI features for Rhino, published by McNeel.
- [Cordyceps](https://github.com/brookstalley/cordyceps) `MIT` - MCP bridge that lets an agent control Grasshopper.
- [LAMCP](https://github.com/gramaziokohler/lamcp) `MIT` - MCP server from Gramazio Kohler Research for driving Grasshopper from an LLM.

### Archicad

*The host application is commercial software; these servers need a licensed copy of it.*

- [Tapir Archicad MCP](https://github.com/SzamosiMate/tapir-archicad-MCP) `MIT` - Exposes every command of the Tapir add-on to models as generated tools.
- [Archicad MCP](https://github.com/lgradisar/archicad-mcp) `MIT` - MCP server for Archicad.

### 3ds Max

*The host application is commercial software; these servers need a licensed copy of it.*

- [3dsmax-mcp](https://github.com/cl0nazepamm/3dsmax-mcp) `MIT` - MCP server for 3ds Max.

### FreeCAD, OpenSCAD and open modelers

- [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp) `MIT` - MCP server for FreeCAD.
- [OpenSCAD MCP Server](https://github.com/jhacksman/OpenSCAD-MCP-Server) `MIT` - Takes a prompt and produces a preview image and a 3D file through OpenSCAD.
- [Serpentine3D](https://github.com/chisomobanzi/Serpentine3D) `MIT` - NURBS surface modeler on the OpenCASCADE kernel with MCP built in.

### IFC and openBIM

- [IFC-Lite](https://github.com/LTplus-AG/ifc-lite) `MPL-2.0` - Parses, views, queries, edits, validates and exports building models, with a WebGPU viewer, TypeScript SDK, CLI and MCP server.
- [IFC Bonsai MCP](https://github.com/Show2Instruct/ifc-bonsai-mcp) `MIT` - Connects LLMs to IFC-based BIM workflows in Blender through the Bonsai add-on.
- [ifcMCP](https://github.com/smartaec/ifcMCP) `Apache-2.0` - Lets agents query IFC files.
- [ifcx-mcp](https://github.com/louistrue/ifcx-mcp) `no license` - Authoring of IFC5/IFCX models through an assistant, with validation and glTF previews.
- [ifc-ids-mcp](https://github.com/vinnividivicci/ifc-ids-mcp) `MIT` - Creates IDS files deterministically with IfcOpenShell's IfcTester.

### Real-time engines

- [Unity MCP](https://github.com/CoplayDev/unity-mcp) `MIT` - Bridge between AI assistants and the Unity Editor for scenes, assets and scripts.
- [Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) `Apache-2.0` - Skills, MCP tools and a CLI for Unity.
- [Unreal MCP (ChiR24)](https://github.com/ChiR24/Unreal_mcp) `MIT` - Controls Unreal Engine through a native C++ automation bridge plugin.
- [Unreal MCP (chongdashu)](https://github.com/chongdashu/unreal-mcp) `no license` - Controls Unreal Engine from MCP clients in natural language.

### Image generation

- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) `MIT` - MCP server and sidebar agent that authors and runs ComfyUI workflows.
- [comfyui-mcp-server](https://github.com/joenorton/comfyui-mcp-server) `Apache-2.0` - Lightweight Python MCP server for a local ComfyUI.

### GIS

- [QGIS MCP](https://github.com/jjsantos01/qgis_mcp) `no license` - Lets LLMs use QGIS Desktop.
- [qgis-mcp](https://github.com/nkarasiak/qgis-mcp) `GPL-2.0` - Connects QGIS to AI agents over MCP.

### Simulation and takeoff

- [EnergyPlus MCP](https://github.com/LBNL-ETA/EnergyPlus-MCP) `BSD-3-Clause-LBNL` - MCP server from Lawrence Berkeley National Laboratory for EnergyPlus building energy simulation.
- [OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) `AGPL-3.0` - PDF quantity takeoff engine for construction that an agent drives over MCP.

## Agent skills

Skill packs that teach coding agents such as Claude Code, Codex and Cursor a domain workflow.

- [Blender Skills](https://github.com/arjun988/blender-skills) `MIT` - Set of 94 Blender skills covering a pipeline from blockout to engine export.
- [blender-skills (EL4CTEO)](https://github.com/EL4CTEO/blender-skills) `MIT` - Blender 5.3 workflows as agent skills: modeling, UVs, PBR, baking, rigging, animation, export and QA.
- [DDC Skills](https://github.com/datadrivenconstruction/DDC_Skills_for_AI_Agents_in_Construction) `MIT` - Collection of 221 skills for BIM analysis, cost estimation, scheduling and document control.
- [OmniAiLab AI Architect](https://github.com/tomatoparkdao/omniailab-ai-architect) `MIT` - End-to-end architecture and interior design skill, from brief and concept to DXF drawings, 3D models and quantities (Chinese and English).
- [Gridline](https://github.com/MakeItEzzz555/Gridline) `MIT` - Portable skills, subagents and plugins for architecture and AEC workflows.
- [Blender, Bonsai, IfcOpenShell and Sverchok skills](https://github.com/Impertio-Studio/Blender-Bonsai-ifcOpenshell-Sverchok-Claude-Skill-Package) `MIT` - Set of 73 Claude skills for AEC Python development.
- [That Open skills](https://github.com/Impertio-Studio/ThatOpen-Claude-Skill-Package) `MIT` - Set of 18 Claude Code skills for building web BIM applications on That Open Engine.
- [Speckle skills](https://github.com/Impertio-Studio/Speckle-Claude-Skill-Package) `MIT` - Set of 25 Claude skills for the Speckle data platform.
- [ArchSight AIOS](https://github.com/ArchSightLabs/archsight-aios) `Apache-2.0` - Skills, workflows and a multi-agent toolkit for BIM, IFC and retrieval in building-industry work (Chinese and English).
- [revit-skills](https://github.com/Nice3point/revit-skills) `MIT` - Agent skills for Revit add-in development.
- [interior-design-skills](https://github.com/liuqing0224/interior-design-skills) `no license` - Set of 15 interior design skills from brief and layout to drawings, budget and review (Chinese).
- [construction-agent-skills](https://github.com/constructelligence-lab/construction-agent-skills) `CC-BY-4.0` - Set of 28 skills for estimating, architecture, rendering, scheduling and site work.
- [arch-render](https://github.com/dakhlallah/arch-render) `MIT` - Architectural skills for Codex covering rendering, plan-to-3D, materials and reviews.
- [Mint Three.js Skills](https://github.com/mintdotgg/mint-threejs-skills) `MIT` - Agent skills for building and verifying interactive Three.js and WebGL 3D scenes (pairs with [mint-threejs-qa](https://github.com/mintdotgg/mint-threejs-qa)).

## BIM and computational design

The libraries that the servers and skills above are built on.

- [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell) `LGPL-3.0` - IFC library and geometry engine, and the home of Bonsai, the BIM add-on for Blender.
- [web-ifc](https://github.com/ThatOpen/engine_web-ifc) `MPL-2.0` - Reads and writes IFC files in JavaScript at native speed.
- [That Open Components](https://github.com/ThatOpen/engine_components) `MIT` - Component library for building BIM applications on the web.
- [xeokit SDK](https://github.com/xeokit/xeokit-sdk) `AGPL-3.0` - WebGL viewer SDK for BIM and IFC with double-precision coordinates.
- [Speckle Server](https://github.com/specklesystems/speckle-server) `Apache-2.0` - Data hub for AEC models with a web viewer; some modules are under a separate enterprise license.
- [BIMserver](https://github.com/opensourceBIM/BIMserver) `AGPL-3.0` - Model server for storing and querying BIM data.
- [Bldrs Share](https://github.com/bldrs-ai/Share) `AGPL-3.0` - Browser-based BIM and CAD viewer for IFC, STEP, STL, OBJ and glTF.
- [DDC Converters](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG) `MIT` - Converts RVT, IFC and DWG to open formats; the scripts are MIT but the converter binaries are proprietary.
- [pyRevit](https://github.com/pyrevitlabs/pyRevit) `GPL-3.0` - Rapid application development environment for Revit, scripted in Python; needs Revit.
- [Dynamo](https://github.com/DynamoDS/Dynamo) `Apache-2.0` - Visual programming for computational design and automation.
- [Sverchok](https://github.com/nortikin/sverchok) `GPL-3.0` - Node-based parametric modeling and computational geometry in Blender.
- [Hypar Elements](https://github.com/hypar-io/Elements) `MIT` - Small code-first BIM library in C#.
- [COMPAS](https://github.com/compas-dev/compas) `MIT` - Python framework for computational design with integrations for Rhino, Grasshopper and Blender.
- [topologicpy](https://github.com/wassimj/topologicpy) `LGPL-3.0` - Python library for topological modeling of buildings and spaces.

## CAD as code

Tools where geometry is written as code, so a language model can write it too.

- [text-to-cad](https://github.com/earthtojake/text-to-cad) `MIT` - Harness for generating CAD models with coding agents.
- [CADAM](https://github.com/Adam-CAD/CADAM) `GPL-3.0` - Text-to-CAD web application.
- [CadQuery](https://github.com/CadQuery/cadquery) `Apache-2.0` - Python parametric CAD scripting on the OpenCASCADE kernel.
- [build123d](https://github.com/gumyr/build123d) `Apache-2.0` - Python CAD programming library.
- [OpenSCAD](https://github.com/openscad/openscad) `GPL-2.0` - Script-based solid 3D modeler.
- [FreeCAD](https://github.com/FreeCAD/FreeCAD) `LGPL-2.1` - Parametric 3D modeler with a Python API.
- [LibreCAD](https://github.com/LibreCAD/LibreCAD) `GPL-2.0` - Drafting application for 2D CAD that reads and writes DXF and DWG.
- [ezdxf](https://github.com/mozman/ezdxf) `MIT` - Python interface to DXF, a common way for agents to emit 2D drawings.
- [brepjs](https://github.com/andymai/brepjs) `Apache-2.0` - CAD in TypeScript with exact B-Rep solids on OpenCascade, built for agents to write and check parts.
- [Multi-Agent CAD](https://github.com/Pan-Chera/Multi-Agent-CAD) `MIT` - Multi-agent framework for text-to-CAD generation.
- [Text2CAD](https://github.com/SadilKhan/Text2CAD) `non-commercial` - Generates sequential CAD designs from text prompts.

## Rendering

Diffusion and physically based renderers, plus add-ons that connect them to Blender and Revit.

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) `GPL-3.0` - Node-graph diffusion GUI, API and backend, the usual engine behind AI render passes.
- [Dream Textures](https://github.com/carson-katri/dream-textures) `GPL-3.0` - Stable Diffusion built into Blender.
- [ComfyUI-BlenderAI-node](https://github.com/AIGODLIKE/ComfyUI-BlenderAI-node) `GPL-3.0` - Runs ComfyUI graphs from inside Blender for rendering and texture generation.
- [AI Render](https://github.com/benrugg/AI-Render) `MIT` - Stable Diffusion renders of a Blender scene.
- [AIxArchviz Basic ComfyUI](https://github.com/paulh4x/AIxArchviz_BASIC_ComfyUI) `no license` - Tutorial ComfyUI workflows for archviz.
- [ComfyUI-ArchAi3d-Qwen](https://github.com/amir84ferdos/ComfyUI-ArchAi3d-Qwen) `non-commercial` - Interior design node toolkit for ComfyUI; a commercial license is sold separately.
- [interior-designer-ai](https://github.com/siegblink/interior-designer-ai) `MIT` - Web app that returns a redesign from an uploaded room photo.
- [blendit](https://github.com/lewismconte/blendit) `MIT` - One-click Revit to Blender renderer; needs Revit.
- [BlendLuxCore](https://github.com/LuxCoreRender/BlendLuxCore) `GPL-3.0` - Blender integration for the LuxCore physically based renderer.
- [Mitsuba 3](https://github.com/mitsuba-renderer/mitsuba3) `BSD-3-Clause` - Research-oriented forward and inverse renderer.
- [ArchViz-Lite](https://github.com/yui277/ArchViz-Lite) `non-commercial` - Lightweight WebGL archviz tool built on Three.js with AI features.

## Splats and walkthroughs

Gaussian splats and NeRFs for capturing a real space and moving through it.

- [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting) `non-commercial` - Original reference implementation of 3D Gaussian splatting.
- [Nerfstudio](https://github.com/nerfstudio-project/nerfstudio) `Apache-2.0` - Framework for training NeRFs and splats from photos or video.
- [gsplat](https://github.com/nerfstudio-project/gsplat) `Apache-2.0` - CUDA-accelerated Gaussian splatting rasterization library.
- [SuperSplat](https://github.com/playcanvas/supersplat) `MIT` - Editor for 3D Gaussian splats.

## Site and context

Real terrain, streets and surrounding buildings.

- [BlenderGIS](https://github.com/domlysz/BlenderGIS) `GPL-3.0` - Brings geographic data such as terrain, imagery and OpenStreetMap into Blender.
- [Blosm](https://github.com/vvoovv/blosm) `GPL-3.0` - Imports OpenStreetMap, terrain and Google 3D cities into Blender; source and license are on the `release` branch.
- [OSMnx](https://github.com/gboeing/osmnx) `MIT` - Downloads, models and analyzes street networks and other features from OpenStreetMap.
- [CesiumJS](https://github.com/CesiumGS/cesium) `Apache-2.0` - JavaScript library for 3D globes and maps.
- [GaussianCity](https://github.com/hzxie/GaussianCity) `non-commercial` - Generative Gaussian splatting for unbounded 3D cities.

## Climate, energy and structure

Sun, daylight, energy and structural analysis.

- [Ladybug](https://github.com/ladybug-tools/ladybug) `AGPL-3.0` - Core library for weather data analysis and visualization.
- [Honeybee Core](https://github.com/ladybug-tools/honeybee-core) `AGPL-3.0` - Detailed building geometry model that the Honeybee simulation extensions share.
- [Honeybee Radiance](https://github.com/ladybug-tools/honeybee-radiance) `AGPL-3.0` - Radiance extension for Honeybee.
- [Honeybee Energy](https://github.com/ladybug-tools/honeybee-energy) `AGPL-3.0` - Honeybee extension for energy simulation.
- [Ladybug Tools for Grasshopper](https://github.com/ladybug-tools/lbt-grasshopper) `AGPL-3.0` - All the Ladybug Tools plugins for Grasshopper; needs Rhino.
- [EnergyPlus](https://github.com/NatLabRockies/EnergyPlus) `BSD-style` - Whole-building energy simulation engine.
- [OpenStudio](https://github.com/NatLabRockies/OpenStudio) `BSD-style` - Tools for whole-building energy modeling with EnergyPlus and daylight analysis with Radiance.
- [Radiance](https://github.com/LBNL-ETA/Radiance) `no license` - Validated lighting simulation tool; the repository has no license file.
- [pvlib python](https://github.com/pvlib/pvlib-python) `BSD-3-Clause` - Functions for simulating the performance of photovoltaic systems.
- [eppy](https://github.com/santoshphilip/eppy) `MIT` - Python scripting for EnergyPlus input files.
- [City Energy Analyst](https://github.com/architecture-building-systems/CityEnergyAnalyst) `MIT` - Urban building energy modeling for low-carbon districts.
- [Pynite](https://github.com/JWock82/Pynite) `MIT` - Structural finite element library for 3D analysis in Python.
- [OpenSees](https://github.com/OpenSees/OpenSees) `custom license` - Framework for structural and earthquake engineering simulation.

## Datasets

Training and evaluation data for plans and interiors.

- [CubiCasa5k](https://github.com/CubiCasa/CubiCasa5k) `non-commercial` - Floor plan image dataset with annotations and a parsing model.
- [Structured3D](https://github.com/bertjiazheng/Structured3D) `MIT` - Large photo-realistic synthetic dataset for structured 3D modeling of interiors.
- [Mint Free 3D Models](https://mint.gg/free-3d-models) `CC0-1.0` - Open catalog of 8,500+ downloadable CC0 1.0 GLB 3D models (furniture, interiors, props across 38 categories) with a public JSON feed.

## Related lists

- [Awesome AECO](https://github.com/awesome-aeco/Awesome-AECO) - Broad list of open-source tools for architecture, engineering, construction and operations.
- [Awesome AEC AI Tools](https://github.com/barbosaihan/Awesome-AEC-AI-Tools) - MCP servers, skills and AI applications across AEC.
- [awesome-cad-agent](https://github.com/mlightcad/awesome-cad-agent) - CAD MCP servers, agents, skills and harness plugins.
- [awesome-aec-mcp](https://github.com/Daviidro/awesome-aec-mcp) - MCP servers for AEC, GIS and 3D workflows.
- [geo-mcp-servers](https://github.com/sparkgeo/geo-mcp-servers) - MCP servers for geospatial, GIS and mapping work.
- [awesome-architectural-visualization](https://github.com/Ratiovisuals123/awesome-architectural-visualization) - Render engines, tools and AI workflows for archviz.
- [awesome-blender](https://github.com/agmmnn/awesome-blender) - Blender add-ons, AI and MCP tools, tutorials and resources.
- [Awesome Floorplan Generation](https://github.com/adeerkhan/Awesome-Floorplan-Generation) - Research index for floor plan generation and reconstruction.
- [Awesome 3D Scene Generation](https://github.com/hzxie/Awesome-3D-Scene-Generation) - Papers on 3D scene generation.
- [Awesome-LLM-3D](https://github.com/ActiveVisionLab/Awesome-LLM-3D) - Multimodal language models in the 3D world.
- [Awesome AIGC4AEC](https://github.com/THUCBIMS/Awesome-AIGC4AEC) - Papers on generative AI for the AEC industry.
- [awesome-bim-datasets](https://github.com/nbharathik/awesome-bim-datasets) - Open datasets for BIM: IFC, point clouds and floor plans.

## Contributing

See the [contribution guidelines](contributing.md).
