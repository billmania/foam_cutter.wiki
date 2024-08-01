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