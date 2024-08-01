## For 3-dimensional parts made up of multiple layers

**1. Create a 3D model of the part** [Onshape, Solidworks, Fusion360, CATIA, CREO, Tinkercad, Blender, Sketchup, etc].  
**2. slice the model into 2D drawings** [uses the same program]

**2b. Export out of the program into a DXF file for each** [uses the same program]

## <or For 2-dimensional parts of uniform cross section>

**1 - Create a 2D vector graphics file of a 2D profile part** [Inkscape, Adobe Illustrator, CorelDRAW, Figma, etc.]  
**2.  Export out of the program as a DXF file** [uses the same program] 

**3. Generate the CNC instructions using CAM (Computer aided manufacturing software)** from the DXF file [Fusion360, VCarve, Mastercam, SheetCAM, FreeMill, BlenderCAM] 

**4. Translate the CNC instructions to G-code** [Uses a "PostProcessor" typically resident within the CAM software from step 3]

**5. Execute the G-code on the foam cutter hardware** [LinuxCNC ]

# CNC Router Workflow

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

