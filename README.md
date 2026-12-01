# Awesome AI Archviz [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open-source and source-available tools for AI-assisted architectural visualization, from a phone photo to a walkthrough.

Photo → plan → 3D → furnish → BIM → site → render → walkthrough. This list follows that pipeline and collects the models that turn pictures into geometry, the MCP servers and skills that let an AI agent operate design software, and the code-first libraries they stand on.

Each entry ends with its license. `non-commercial`, `custom license` and `no license` mean the terms are restrictive, unusual or missing, so read them before using the project on paid work. *(last push ...)* marks a repository with no pushes in the 12 months before the last check. Licenses and activity were checked against the GitHub API on 2026-12-01; inclusion means a project fits the pipeline and matches what its authors describe, not that it has been benchmarked here.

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
- [Contributing](#contributing)

## Capture

Turn listing photos, phone video or laser scans into cameras, depth, point clouds, room layouts and floor plans.

### End to end

- [OpenHouse 3D](https://github.com/yunfanye/openhouse-3d) - Turns real-estate listing photos into a 3D house model and a walkthrough video using camera solving, procedural Blender modeling and headless Cycles renders. `MIT`
- [Roomsmith](https://github.com/Rumeasiyan/roomsmith) - Interior design agent that turns room photos into scaled floor plans, wall elevations, renders and a design report. `MIT`
- [SpatialLM](https://github.com/manycore-research/SpatialLM) - Language model that reads a room point cloud and writes out walls, doors, windows and object boxes as structured code. `custom license`
- [mesh2cad](https://github.com/emirmrkaljevic/mesh2cad) - Converts STL, OBJ and PLY meshes into editable STEP and parametric CadQuery, OpenSCAD or FreeCAD models, with a CLI and an MCP server. `MIT`

### Reconstruction models

- [VGGT](https://github.com/facebookresearch/vggt) - Feed-forward model that predicts cameras, depth and point maps from one or many photos. `custom license`
- [MapAnything](https://github.com/facebookresearch/map-anything) - Feed-forward metric 3D reconstruction from images. `Apache-2.0`
- [DUSt3R](https://github.com/naver/dust3r) - Dense 3D reconstruction from uncalibrated, unposed photos. `non-commercial` *(last push Sep 2025)*
- [MASt3R](https://github.com/naver/mast3r) - DUSt3R successor that adds dense image matching grounded in 3D. `non-commercial` *(last push Jun 2025)*
- [COLMAP](https://github.com/colmap/colmap) - Structure-from-motion and multi-view stereo, the usual way to solve cameras for photogrammetry and splats. `BSD-3-Clause`
- [SHARP](https://github.com/apple-aiml-research/ml-sharp) - Synthesizes nearby views from a single photo in under a second. `custom license`
- [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) - Monocular depth estimation, useful for depth-conditioned renders and rough massing from one photo. `Apache-2.0`

### Floor plans and room layouts

- [SceneScript](https://github.com/facebookresearch/scenescript) - Describes a scanned room as a sequence of structured commands for walls, doors, windows and boxes. `non-commercial`
- [RoomFormer](https://github.com/ywyue/RoomFormer) - Single-stage floor plan reconstruction from point clouds, output as room polygons. `MIT` *(last push Apr 2025)*
- [HorizonNet](https://github.com/sunset1995/HorizonNet) - Estimates room layout from a single 360° panorama. `MIT`
- [Raster-to-Vector](https://github.com/art-programmer/FloorplanTransformation) - Converts raster floor plan images into vector walls, openings and rooms. `MIT` *(last push Jun 2022)*
- [FloorplanToBlender3d](https://github.com/grebtsew/FloorplanToBlender3d) - Detects walls and rooms in a floor plan image and builds them in Blender. `GPL-3.0` *(last push Oct 2024)*
- [floorplan-to-3d](https://github.com/Yytsi/floorplan-to-3d) - Segments floor plans with a network trained on CubiCasa5k, then extrudes walls, doors and windows for a browser viewer. `MIT`

### Scan to BIM

- [Scan-to-BIM](https://github.com/LTTM/Scan-to-BIM) - Research code for automated scan-to-BIM through point cloud instance segmentation. `no license` *(last push Mar 2025)*
- [A-Scan2BIM](https://github.com/weiliansong/A-Scan2BIM) - Research code for assistive scan-to-BIM modeling. `no license` *(last push Jun 2024)*

## Plans as code

Formats and editors where the building is data that an agent can read, write and validate.

- [ArchLang](https://github.com/ChanMeng666/archlang) - Floor plans as code: the agent writes ArchLang, and the compiler draws a dimensioned plan (SVG, DXF, PDF) and reports what is wrong. `MIT`
- [Pascal Editor](https://github.com/pascalorg/editor) - Browser-first 3D architecture editor for AECO with scan-to-BIM, an MCP server and a CLI. `MIT`
- [3D New Era AI](https://github.com/leandrodaf/3d-new-era-ai) - Home design and floor plan editor in Rust with a built-in MCP server, so an agent can draw walls and furnish rooms. `Apache-2.0`
- [OpenConstructionDesign](https://github.com/datadrivenconstruction/OpenConstructionDesign) - CAD-BIM editor in Rust with IFC import and export, MCP and Lua scripting. `AGPL-3.0`
- [MutinyBIM](https://github.com/permitzip/mutinybim) - Building model engine with a script-first tool server, so people and agents edit the same model. `Apache-2.0`
- [OpenCalque](https://github.com/laurent512/opencalque) - 2D architectural editor with a Figma-like interface and a local CLI for agent workflows. `MIT`
- [Aedifex](https://github.com/TangSY/aedifex) - 3D architectural editor with an assistant that builds walls, doors, windows and furniture from natural language. `MIT`
- [BimDown](https://github.com/NovaShang/BimDown) - Plain-text BIM format: a building as a folder of CSV tables and GeoJSON geometry that agents can edit, diff and query with SQL. `MIT`
- [openPlan3D](https://github.com/laanlabs/openPlan3D) - 2D and 3D floor plan editor built with SvelteKit and Three.js. `MIT`
- [Arcada](https://github.com/mehanix/arcada) - Floor plan creator and interior design tool built with React and Pixi.js. `Apache-2.0`
- [House Planner](https://github.com/egmalt/house-planner) - Self-hosted true-scale 2D and 3D house planner with services layouts and a priced bill of materials. `MIT`
- [blueprint3d-modern](https://github.com/charmlinn/blueprint3d-modern) - TypeScript rewrite of the blueprint3d floor planner. `MIT`

### Floor plan generation research

- [HouseDiffusion](https://github.com/aminshabani/house_diffusion) - Generates vector floor plans with a diffusion model. `non-commercial`
- [House-GAN++](https://github.com/ennauata/houseganpp) - Generates and refines floor plan layouts with a GAN. `non-commercial` *(last push Mar 2024)*
- [Graph2Plan](https://github.com/HanHan55/Graph2plan) - Generates floor plans from a layout graph and a building boundary. `no license` *(last push Mar 2023)*

## Furnishing and scene generation

Lay out furniture, generate whole rooms, and produce the 3D assets to fill them.

### Layouts and scenes

- [Holodeck](https://github.com/allenai/Holodeck) - Generates furnished 3D environments from a text prompt. `Apache-2.0` *(last push Apr 2025)*
- [Infinigen](https://github.com/princeton-vl/infinigen) - Procedural generator of photorealistic scenes in Blender, including indoor rooms. `BSD-3-Clause`
- [SpatialGen](https://github.com/manycore-research/SpatialGen) - Generates 3D indoor scenes guided by a layout. `MIT`
- [LayoutGPT](https://github.com/UCSB-AI/LayoutGPT) - Uses a language model as a planner for 2D and 3D indoor layouts. `MIT` *(last push Apr 2024)*
- [LayoutVLM](https://github.com/sunfanyunn/LayoutVLM) - Optimizes 3D object layouts from language instructions with a vision-language model. `no license` *(last push Jun 2025)*
- [InstructScene](https://github.com/chenguolin/InstructScene) - Instruction-driven indoor scene synthesis with a semantic graph prior. `MIT`
- [DiffuScene](https://github.com/tangjiapeng/DiffuScene) - Diffusion model for indoor scene synthesis. `custom license` *(last push Apr 2025)*
- [ATISS](https://github.com/nv-tlabs/ATISS) - Autoregressive transformer for indoor scene synthesis. `custom license` *(last push Oct 2023)*
- [Plan2Scene](https://github.com/3dlg-hcvc/plan2scene) - Converts a floor plan and photos of a home into a textured 3D mesh. `MIT` *(last push Oct 2021)*
- [Scene Language](https://github.com/zzyunzhi/scene-language) - Represents scenes as programs, words and embeddings for text- or image-driven generation. `MIT` *(last push Jul 2025)*
- [HunyuanWorld 1.0](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) - Generates explorable 3D worlds from text or an image; the license excludes the EU, UK and South Korea. `custom license`

### 3D assets

- [TRELLIS](https://github.com/microsoft/TRELLIS) - Generates 3D assets from text or images. `MIT`
- [Hunyuan3D 2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) - High-resolution textured 3D asset generation; the license excludes the EU, UK and South Korea. `custom license` *(last push Oct 2025)*
- [TripoSR](https://github.com/VAST-AI-Research/TripoSR) - Fast 3D object reconstruction from a single image. `MIT`
- [SAM 3D Objects](https://github.com/facebookresearch/sam-3d-objects) - Reconstructs objects in a photo in 3D. `custom license`

## MCP servers

Servers that let an agent operate a design tool directly.

### Blender

- [Blender MCP](https://github.com/ahujasid/mcp-for-blender) - Community add-on and server for controlling Blender from any LLM client. `GPL-3.0`

### SketchUp

*The host application is commercial software; these servers need a licensed copy of it.*

- [SketchUp MCP](https://github.com/mhyrr/sketchup-mcp) - MCP server for SketchUp. `no license`
- [ADAI SketchUp Skill MCP](https://github.com/laowang-wy/adai-sketchup-skill-mcp) - SketchUp MCP server and skill with managed Ruby transactions and geometry readback. `CPAL-1.0`
- [Supex](https://github.com/darwin/supex) - Bridge between SketchUp and AI agents. `MIT`

### AutoCAD

- [AutoCAD MCP](https://github.com/U-C4N/Autocad-MCP) - More than 240 tools to draw, edit and read DWG and DXF, either through live AutoCAD or headless on ezdxf with no AutoCAD installed. `MIT`
- [dwg-mcp](https://github.com/bimwright/dwg-mcp) - Local MCP gateway for AutoCAD 2022-2027 to query, draft and edit DWG, with DXF export and C# scripting; needs AutoCAD. `Apache-2.0`

### Revit and Navisworks

*The host application is commercial software; these servers need a licensed copy of it.*

- [rvt-mcp](https://github.com/bimwright/rvt-mcp) - Local .NET MCP gateway for Revit 2022-2027 to query and edit elements, views, schedules and families. `Apache-2.0`
- [mcp-servers-for-revit](https://github.com/mcp-servers-for-revit/mcp-servers-for-revit) - Fork of the archived revit-mcp server. `MIT`
- [mcp-server-for-revit-python](https://github.com/mcp-servers-for-revit/mcp-server-for-revit-python) - Python MCP server for Revit from the same organization. `MIT`
- [AEC Model Bridge](https://github.com/Sam-AEC/aec-model-bridge) - MCP server and native Revit add-in for model inspection, QA checks and controlled AI-assisted changes. `GPL-3.0`
- [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp) - MCP for Revit 2023-2027 that ships as a Windows installer with the runtime included. `Apache-2.0`
- [Zexus](https://github.com/QuanZ827/zexus) - In-process Revit agent with dynamic C# execution and a guardrail system. `Apache-2.0`
- [Naviscoord MCP](https://github.com/HorizunGroup/naviscoord-mcp) - MCP server for Navisworks Manage 2024-2026 for clash detection and coordination workflows. `MIT`

### Rhino and Grasshopper

*The host application is commercial software; these servers need a licensed copy of it.*

- [RhinoMCP](https://github.com/jingcheng-chen/rhinomcp) - Connects Rhino to AI agents over MCP. `MIT`
- [RhinoAI](https://github.com/mcneel/RhinoAI) - AI features for Rhino, published by McNeel. `MIT`
- [Cordyceps](https://github.com/brookstalley/cordyceps) - MCP bridge that lets an agent control Grasshopper. `MIT`
- [LAMCP](https://github.com/gramaziokohler/lamcp) - MCP server from Gramazio Kohler Research for driving Grasshopper from an LLM. `MIT`

### Archicad

*The host application is commercial software; these servers need a licensed copy of it.*

- [Tapir Archicad MCP](https://github.com/SzamosiMate/tapir-archicad-MCP) - Exposes every command of the Tapir add-on to models as generated tools. `MIT`
- [Archicad MCP](https://github.com/lgradisar/archicad-mcp) - MCP server for Archicad. `MIT`

### 3ds Max

*The host application is commercial software; these servers need a licensed copy of it.*

- [3dsmax-mcp](https://github.com/cl0nazepamm/3dsmax-mcp) - MCP server for 3ds Max. `MIT`

### FreeCAD, OpenSCAD and open modelers

- [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp) - MCP server for FreeCAD. `MIT`
- [OpenSCAD MCP Server](https://github.com/jhacksman/OpenSCAD-MCP-Server) - Takes a prompt and produces a preview image and a 3D file through OpenSCAD. `MIT`
- [Serpentine3D](https://github.com/chisomobanzi/Serpentine3D) - NURBS surface modeler on the OpenCASCADE kernel with MCP built in. `MIT`

### IFC and openBIM

- [IFC-Lite](https://github.com/LTplus-AG/ifc-lite) - Parses, views, queries, edits, validates and exports building models, with a WebGPU viewer, TypeScript SDK, CLI and MCP server. `MPL-2.0`
- [IFC Bonsai MCP](https://github.com/Show2Instruct/ifc-bonsai-mcp) - Connects LLMs to IFC-based BIM workflows in Blender through the Bonsai add-on. `MIT`
- [ifcMCP](https://github.com/smartaec/ifcMCP) - Lets agents query IFC files. `Apache-2.0` *(last push Jun 2025)*
- [ifcx-mcp](https://github.com/louistrue/ifcx-mcp) - Authoring of IFC5/IFCX models through an assistant, with validation and glTF previews. `no license`
- [ifc-ids-mcp](https://github.com/vinnividivicci/ifc-ids-mcp) - Creates IDS files deterministically with IfcOpenShell's IfcTester. `MIT`

### Real-time engines

- [Unity MCP](https://github.com/CoplayDev/unity-mcp) - Bridge between AI assistants and the Unity Editor for scenes, assets and scripts. `MIT`
- [Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) - Skills, MCP tools and a CLI for Unity. `Apache-2.0`
- [Unreal MCP (ChiR24)](https://github.com/ChiR24/Unreal_mcp) - Controls Unreal Engine through a native C++ automation bridge plugin. `MIT`
- [Unreal MCP (chongdashu)](https://github.com/chongdashu/unreal-mcp) - Controls Unreal Engine from MCP clients in natural language. `no license` *(last push Apr 2025)*

### Image generation

- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) - MCP server and sidebar agent that authors and runs ComfyUI workflows. `MIT`
- [comfyui-mcp-server](https://github.com/joenorton/comfyui-mcp-server) - Lightweight Python MCP server for a local ComfyUI. `Apache-2.0`

### GIS

- [QGIS MCP](https://github.com/jjsantos01/qgis_mcp) - Lets LLMs use QGIS Desktop. `no license` *(last push Oct 2025)*
- [qgis-mcp](https://github.com/nkarasiak/qgis-mcp) - Connects QGIS to AI agents over MCP. `GPL-2.0`

### Simulation and takeoff

- [EnergyPlus MCP](https://github.com/LBNL-ETA/EnergyPlus-MCP) - MCP server from Lawrence Berkeley National Laboratory for EnergyPlus building energy simulation. `BSD-3-Clause-LBNL`
- [OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) - PDF quantity takeoff engine for construction that an agent drives over MCP. `AGPL-3.0`

## Agent skills

Skill packs that teach coding agents such as Claude Code, Codex and Cursor a domain workflow.

- [Blender Skills](https://github.com/arjun988/blender-skills) - 94 Blender skills covering a pipeline from blockout to engine export. `MIT`
- [blender-skills (EL4CTEO)](https://github.com/EL4CTEO/blender-skills) - Blender 5.3 workflows as agent skills: modeling, UVs, PBR, baking, rigging, animation, export and QA. `MIT`
- [DDC Skills](https://github.com/datadrivenconstruction/DDC_Skills_for_AI_Agents_in_Construction) - 221 skills for BIM analysis, cost estimation, scheduling and document control. `MIT`
- [OmniAiLab AI Architect](https://github.com/tomatoparkdao/omniailab-ai-architect) - End-to-end architecture and interior design skill, from brief and concept to DXF drawings, 3D models and quantities (Chinese and English). `MIT`
- [Gridline](https://github.com/MakeItEzzz555/Gridline) - Portable skills, subagents and plugins for architecture and AEC workflows. `MIT`
- [Blender, Bonsai, IfcOpenShell and Sverchok skills](https://github.com/Impertio-Studio/Blender-Bonsai-ifcOpenshell-Sverchok-Claude-Skill-Package) - 73 Claude skills for AEC Python development. `MIT`
- [That Open skills](https://github.com/Impertio-Studio/ThatOpen-Claude-Skill-Package) - 18 Claude Code skills for building web BIM applications on That Open Engine. `MIT`
- [Speckle skills](https://github.com/Impertio-Studio/Speckle-Claude-Skill-Package) - 25 Claude skills for the Speckle data platform. `MIT`
- [ArchSight AIOS](https://github.com/ArchSightLabs/archsight-aios) - Skills, workflows and a multi-agent toolkit for BIM, IFC and retrieval in building-industry work (Chinese and English). `Apache-2.0`
- [revit-skills](https://github.com/Nice3point/revit-skills) - Agent skills for Revit add-in development. `MIT`
- [interior-design-skills](https://github.com/liuqing0224/interior-design-skills) - 15 interior design skills from brief and layout to drawings, budget and review (Chinese). `no license`
- [construction-agent-skills](https://github.com/constructelligence-lab/construction-agent-skills) - 28 skills for estimating, architecture, rendering, scheduling and site work. `CC-BY-4.0`
- [arch-render](https://github.com/dakhlallah/arch-render) - Architectural skills for Codex covering rendering, plan-to-3D, materials and reviews. `MIT`

## BIM and computational design

The libraries that the servers and skills above are built on.

- [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell) - IFC library and geometry engine, and the home of Bonsai, the BIM add-on for Blender. `LGPL-3.0`
- [web-ifc](https://github.com/ThatOpen/engine_web-ifc) - Reads and writes IFC files in JavaScript at native speed. `MPL-2.0`
- [That Open Components](https://github.com/ThatOpen/engine_components) - Component library for building BIM applications on the web. `MIT`
- [xeokit SDK](https://github.com/xeokit/xeokit-sdk) - WebGL viewer SDK for BIM and IFC with double-precision coordinates. `AGPL-3.0`
- [Speckle Server](https://github.com/specklesystems/speckle-server) - Data hub for AEC models with a web viewer; some modules are under a separate enterprise license. `Apache-2.0`
- [BIMserver](https://github.com/opensourceBIM/BIMserver) - Model server for storing and querying BIM data. `AGPL-3.0`
- [Bldrs Share](https://github.com/bldrs-ai/Share) - Browser-based BIM and CAD viewer for IFC, STEP, STL, OBJ and glTF. `AGPL-3.0`
- [DDC Converters](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG) - Converts RVT, IFC and DWG to open formats; the scripts are MIT but the converter binaries are proprietary. `MIT`
- [pyRevit](https://github.com/pyrevitlabs/pyRevit) - Rapid application development environment for Revit, scripted in Python; needs Revit. `GPL-3.0`
- [Dynamo](https://github.com/DynamoDS/Dynamo) - Visual programming for computational design and automation. `Apache-2.0`
- [Sverchok](https://github.com/nortikin/sverchok) - Node-based parametric modeling and computational geometry in Blender. `GPL-3.0`
- [Hypar Elements](https://github.com/hypar-io/Elements) - Small code-first BIM library in C#. `MIT`
- [COMPAS](https://github.com/compas-dev/compas) - Python framework for computational design with integrations for Rhino, Grasshopper and Blender. `MIT`
- [topologicpy](https://github.com/wassimj/topologicpy) - Python library for topological modeling of buildings and spaces. `LGPL-3.0`

## CAD as code

Geometry written as text, which is the form language models handle best.

- [text-to-cad](https://github.com/earthtojake/text-to-cad) - Harness for generating CAD models with coding agents. `MIT`
- [CADAM](https://github.com/Adam-CAD/CADAM) - Text-to-CAD web application. `GPL-3.0`
- [CadQuery](https://github.com/CadQuery/cadquery) - Python parametric CAD scripting on the OpenCASCADE kernel. `Apache-2.0`
- [build123d](https://github.com/gumyr/build123d) - Python CAD programming library. `Apache-2.0`
- [OpenSCAD](https://github.com/openscad/openscad) - Script-based solid 3D modeler. `GPL-2.0`
- [FreeCAD](https://github.com/FreeCAD/FreeCAD) - Parametric 3D modeler with a Python API. `LGPL-2.1`
- [LibreCAD](https://github.com/LibreCAD/LibreCAD) - 2D CAD application that reads and writes DXF and DWG. `GPL-2.0`
- [ezdxf](https://github.com/mozman/ezdxf) - Python interface to DXF, a common way for agents to emit 2D drawings. `MIT`
- [brepjs](https://github.com/andymai/brepjs) - CAD in TypeScript with exact B-Rep solids on OpenCascade, built for agents to write and check parts. `Apache-2.0`
- [Multi-Agent CAD](https://github.com/Pan-Chera/Multi-Agent-CAD) - Multi-agent framework for text-to-CAD generation. `MIT`
- [Text2CAD](https://github.com/SadilKhan/Text2CAD) - Generates sequential CAD designs from text prompts. `non-commercial` *(last push May 2025)*

## Rendering

Diffusion-based and physically based rendering, with the bridges between them and the modeling tools.

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Node-graph diffusion GUI, API and backend, the usual engine behind AI render passes. `GPL-3.0`
- [ControlNet](https://github.com/lllyasviel/ControlNet) - Conditions diffusion models on depth, edges and line drawings, the basis of sketch-to-render workflows. `Apache-2.0` *(last push Feb 2024)*
- [Dream Textures](https://github.com/carson-katri/dream-textures) - Stable Diffusion built into Blender. `GPL-3.0`
- [ComfyUI-BlenderAI-node](https://github.com/AIGODLIKE/ComfyUI-BlenderAI-node) - Runs ComfyUI graphs from inside Blender for rendering and texture generation. `GPL-3.0` *(last push Nov 2025)*
- [AI Render](https://github.com/benrugg/AI-Render) - Stable Diffusion renders of a Blender scene. `MIT`
- [AIxArchviz Basic ComfyUI](https://github.com/paulh4x/AIxArchviz_BASIC_ComfyUI) - Tutorial ComfyUI workflows for archviz. `no license` *(last push Jul 2025)*
- [ComfyUI-ArchAi3d-Qwen](https://github.com/amir84ferdos/ComfyUI-ArchAi3d-Qwen) - Interior design node toolkit for ComfyUI; a commercial license is sold separately. `non-commercial`
- [interior-designer-ai](https://github.com/siegblink/interior-designer-ai) - Web app that returns a redesign from an uploaded room photo. `MIT`
- [blendit](https://github.com/lewismconte/blendit) - One-click Revit to Blender renderer; needs Revit. `MIT`
- [BlendLuxCore](https://github.com/LuxCoreRender/BlendLuxCore) - Blender integration for the LuxCore physically based renderer. `GPL-3.0`
- [Mitsuba 3](https://github.com/mitsuba-renderer/mitsuba3) - Research-oriented forward and inverse renderer. `BSD-3-Clause`
- [ArchViz-Lite](https://github.com/yui277/ArchViz-Lite) - Lightweight WebGL archviz tool built on Three.js with AI features. `non-commercial`

## Splats and walkthroughs

Capture a real space, or bake a rendered one, into something people can move through.

- [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting) - Original reference implementation of 3D Gaussian splatting. `non-commercial` *(last push Oct 2025)*
- [Nerfstudio](https://github.com/nerfstudio-project/nerfstudio) - Framework for training NeRFs and splats from photos or video. `Apache-2.0` *(last push Jul 2025)*
- [gsplat](https://github.com/nerfstudio-project/gsplat) - CUDA-accelerated Gaussian splatting rasterization library. `Apache-2.0`
- [SuperSplat](https://github.com/playcanvas/supersplat) - Editor for 3D Gaussian splats. `MIT`
- [Gaussian Splatting Blender Addon](https://github.com/ReshotAI/gaussian-splatting-blender-addon) - Blender add-on for working with Gaussian splats. `no license` *(last push Aug 2024)*

## Site and context

Real terrain, streets and surrounding buildings.

- [BlenderGIS](https://github.com/domlysz/BlenderGIS) - Brings geographic data such as terrain, imagery and OpenStreetMap into Blender. `GPL-3.0`
- [Blosm](https://github.com/vvoovv/blosm) - Imports OpenStreetMap, terrain and Google 3D cities into Blender; source and license are on the `release` branch. `GPL-3.0`
- [MapsModelsImporter](https://github.com/eliemichel/MapsModelsImporter) - Blender add-on that imports 3D models from Google Maps. `GPL-3.0` *(last push Apr 2024)*
- [OSMnx](https://github.com/gboeing/osmnx) - Downloads, models and analyzes street networks and other features from OpenStreetMap. `MIT`
- [CesiumJS](https://github.com/CesiumGS/cesium) - JavaScript library for 3D globes and maps. `Apache-2.0`
- [GaussianCity](https://github.com/hzxie/GaussianCity) - Generative Gaussian splatting for unbounded 3D cities. `non-commercial`

## Climate, energy and structure

Checks that keep a good-looking design honest.

- [Ladybug](https://github.com/ladybug-tools/ladybug) - Core library for weather data analysis and visualization. `AGPL-3.0`
- [Honeybee Core](https://github.com/ladybug-tools/honeybee-core) - Detailed building geometry model that the Honeybee simulation extensions share. `AGPL-3.0`
- [Honeybee Radiance](https://github.com/ladybug-tools/honeybee-radiance) - Radiance extension for Honeybee. `AGPL-3.0`
- [Honeybee Energy](https://github.com/ladybug-tools/honeybee-energy) - Honeybee extension for energy simulation. `AGPL-3.0`
- [Ladybug Tools for Grasshopper](https://github.com/ladybug-tools/lbt-grasshopper) - All the Ladybug Tools plugins for Grasshopper; needs Rhino. `AGPL-3.0`
- [EnergyPlus](https://github.com/NatLabRockies/EnergyPlus) - Whole-building energy simulation engine. `BSD-style`
- [OpenStudio](https://github.com/NatLabRockies/OpenStudio) - Tools for whole-building energy modeling with EnergyPlus and daylight analysis with Radiance. `BSD-style`
- [Radiance](https://github.com/LBNL-ETA/Radiance) - Validated lighting simulation tool; the repository has no license file. `no license`
- [pvlib python](https://github.com/pvlib/pvlib-python) - Functions for simulating the performance of photovoltaic systems. `BSD-3-Clause`
- [eppy](https://github.com/santoshphilip/eppy) - Python scripting for EnergyPlus input files. `MIT`
- [City Energy Analyst](https://github.com/architecture-building-systems/CityEnergyAnalyst) - Urban building energy modeling for low-carbon districts. `MIT`
- [Pynite](https://github.com/JWock82/Pynite) - 3D structural finite element library for Python. `MIT`
- [OpenSees](https://github.com/OpenSees/OpenSees) - Framework for structural and earthquake engineering simulation. `custom license`

## Datasets

Training and evaluation data for plans and interiors.

- [CubiCasa5k](https://github.com/CubiCasa/CubiCasa5k) - Floor plan image dataset with annotations and a parsing model. `non-commercial`
- [Structured3D](https://github.com/bertjiazheng/Structured3D) - Large photo-realistic synthetic dataset for structured 3D modeling of interiors. `MIT` *(last push Feb 2025)*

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
- [awesome-bim](https://github.com/mitevpi/awesome-bim) - BIM resources, libraries and frameworks. *(last push Dec 2019)*
- [awesome-bim-datasets](https://github.com/nbharathik/awesome-bim-datasets) - Open datasets for BIM: IFC, point clouds and floor plans.

## Contributing

Additions and corrections are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers have waived all copyright and related rights to this list.
