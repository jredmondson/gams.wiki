# Regions

Regions are defined in the Knowledge Base and referenced by the area coverage algorithms. Below is an example for defining a region.0. Units are not explicitly defined, but assumed to be the same across area coverage algorithms and region definitions.

    region.0.type=0;            // type 0 is a polygon, currently the only defined type
    region.0.priority=0;        // the priority of the region, if supported by the algorithm
    region.0.size=4;            // four vertices define this polygon
    region.0.0[0]=40.443237;    // latitude of point 0
    region.0.0[1]=-79.940570;   // longitude of point 0
    region.0.1[0]=40.443387;
    region.0.1[1]=-79.940270;
    region.0.2[0]=40.443187;
    region.0.2[1]=-79.940098;
    region.0.3[0]=40.443077;
    region.0.3[1]=-79.940398;