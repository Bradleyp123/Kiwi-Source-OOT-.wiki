Vrad,
VRAD is Valves Command line Radiosity Calculator, it uses a radiosity algorithm to calculate light bouncing, this creates "Realistic" lighting.

VRAD subdivided the map into patches, in Vrad these are "Pixels", on the lightmap they are "Luxels" (lightPixel).

For more information visit:
https://github.com/noodlecollie/gpurad/blob/master/How%20VRAD%20works.md

KiwiSrc Discoverys:
Another of the subdivision code (and probably radiosity algorithm) is in "Vrad.cpp" in the main vrad project. 
This appears to dictate some of the subdivision and a single value related to radiosity "
unsigned	numbounce = 256; // 25; /* Originally this was 8 */

float		maxchop = #; // coarsest allowed number of luxel widths for a patch
float		minchop = #; // "-chop" tightest number of luxel widths for a patch, used on edges
float		dispchop = #f;	// number of luxel widths for a patch
float		g_MaxDispPatchRadius = 1500.0f;			// Maximum radius allowed for displacement patches
qboolean	g_bDumpPatches;"
The changes from stock:
Numbounce 100 > 256
Minchop 4 > 2
Maxchop 4 > 2
This should give up slightly better lightmaps for now, but changes will probably need to be made to get smaller patches (higher res lightmap)

Pases,
in VRAD Passes are how many times vrad dose the Ray Tracing, 
Higher number = Better Lightmap but Higher number = Longer compile time


Resources:
https://graphics.stanford.edu/courses/cs348b-00/lectures/
https://en.wikipedia.org/wiki/Radiosity_(computer_graphics)