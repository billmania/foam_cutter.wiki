# CNC Foam Cutter Workflow

## Workflow for 3-Dimensional Parts Made Up of Multiple Layers

1. **Create a 3D Model of the Part:**
   - Use CAD software like Onshape, SolidWorks, Fusion 360, CATIA, CREO, Tinkercad, Blender, SketchUp, etc.

2. **Slice the Model into 2D Drawings:**
   - Use the same CAD program to create cross-sectional slices of the 3D model.

3. **Export Slices as DXF Files:**
   - Export each 2D drawing from the CAD program as a DXF file.

## Workflow for 2-Dimensional Parts of Uniform Cross Section

1. **Create a 2D Vector Graphics File of the Part:**
   - Use vector graphics software like Inkscape, Adobe Illustrator, CorelDRAW, Figma, etc.

2. **Export as DXF File:**
   - Export the 2D vector graphics file as a DXF file from the same program.

## Common Steps for Both Workflows

3. **Generate CNC Instructions Using CAM Software:**
   - Import the DXF files into CAM software such as Fusion 360, VCarve, Mastercam, SheetCAM, FreeMill, BlenderCAM, etc.
   - Create toolpaths and set machining parameters within the CAM software.

4. **Translate CNC Instructions to G-Code:**
   - Use the "PostProcessor" typically integrated within the CAM software to convert the toolpaths into G-code.

5. **Execute the G-Code on the CNC Router:**
   - Load the G-code into the CNC control software like LinuxCNC.
   - Execute the G-code on the CNC hardware to cut the parts.

