This part is a fork of **_VertexMitchellNetravaliHeightMap_ by Niako**, forked by **ballisticfox**.

Same as **PQSMod_VertexHeightMap16Grayscale**, **VertexMitchellNetravaliHeightMap16** uses 16bit grayscale heightmap too but uses bicubic sampling for a smoother terrain.

### Dependencies:
* ModuleManager
* Kopernicus
* (Not a mod) Use [TopoConv](https://github.com/KSP-RO/RSS-Textures/tree/master/tools/TopoConv) to get the proper 16-bit DDS format grayscale heightmap
* (Not a mod) [GrayscaleGenerator](https://github.com/newo-ether/GrayscaleGenerator) is a tool to generate grayscale maps for 3D models. Specifically, it calculates the distance of each point on the surface relative to the origin point, and converts the result to an image using spherical projection. This project aims to solve the problem of importing custom celestial bodies into **_Kerbal Space Program_**. **You can use this tool to generate 16-bit grayscale heightmap directly from 3D models**
### Incompatibilities: No
### Usage:
	Kopernicus
	{
		Body
		{
			PQS
			{
				Mods
				{
					VertexMitchellNetravaliHeightMap16
					{
						map = YourPath/16bitGrayscaleHeightmap.dds
						offset = offset_value
						deformity = deformity_value
						scaleDeformityByRadius = false/true
						order = order_value
						enabled = true/false
					}
				}
			}
		}
	}

All credits give to KSP-RO team.

License: CC-BY-NC-SA, the same as RealSolarSystem.
