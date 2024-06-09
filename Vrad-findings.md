VRAD.cpp

unsigned	numbounce = 256; -Seems to control Ray trace bounces
float		maxchop = 1.5; -Seems to control Subdivision
float		minchop = 1.5; -Seems to control Subdivision
float		coring = 0.5; -Seems to make luxels under 0.5 (black) completely black
int			extrapasses = 8; -Seems to control how many Passes VRAD dose (more = nice lighting?)
