# Defining Areas

Areas of operations are used in most of the area coverage algorithms. Three different entities are 
used in defining areas: Regions, Prioritized Regions, and Search Areas. 

***

Table of Contents
=================

   * [Defining Areas](#defining-areas)
   * [Regions](#regions)
      * [C   Example](#c-example)
   * [Prioritized Regions](#prioritized-regions)
      * [C   Example](#c-example-1)
   * [Search Area](#search-area)
      * [C   Example](#c-example-2)

***

# Regions

[C++ API](http://gams.readthedocs.io/en/latest/d3/dcb/classgams_1_1pose_1_1Region.html)

[Java API](https://static.javadoc.io/ai.gams/gams/1.2.0/ai/gams/utility/Region.html)

Regions are the base of the rest of the area entities. They are defined by a sequence of points. 
The points are interpreted based on the type of the region. The only implemented type so far is 
type 0 which are convex polygons. The points must be ordered such that if they are traversed in 
order they would form a single convex polygon. 

## C++ Example

```
std::vector<gams::utility::GPS_Position> points;
points.push_back(gams::utility::GPS_Position(40,80));
points.push_back(gams::utility::GPS_Position(41,80));
points.push_back(gams::utility::GPS_Position(41,81));
points.push_back(gams::utility::GPS_Position(40,81));
Region region(points, 0, "square_region");
```

This defines a region named `square_region` consisting of the GPS points (40,80), (41,80), 
(41,81), and (40,81). 

```
Madara::Knowledge_Engine::Knowledge_Base kb;
region.to_container(kb); // insert region into kb using name already assigned to object
region.to_container(kb, "region.0"); // change name and put in different kb location
```

This creates a representation of the region in the Knowledge_Base kb. 

```
region.modify();
```

Modify resends the region information using the name and Knowledge_Base previously used in 
`to_container`.

```
Region copy;
copy.from_container(kb, "square_region");
```

This creates a copy of the Region object from `kb`. The method looks at variables with the prefix 
"square_region" and reports back true or false based on whether `kb` holds a complete Region object 
at "square_region". The values are stored in a MADARA Knowledge_Base like this:

```
square_region.object_type=1;
square_region.type=0;
square_region.size=4;
square_region.0=[40,80,0];
square_region.1=[41,80,0];
square_region.2=[41,81,0];
square_region.3=[40,81,0];
```

This format can be used in initialization files to seed a knowledge base with known regions. 
`object_type` is an internally used value in `to_container` to verify that an object is of the same 
type or a valid conversion type. Regions have `object_type` of 1. The third value in each position 
is the altitude, which defaults to 0. 

***

# Prioritized Regions

[C++ API](https://static.javadoc.io/ai.gams/gams/1.2.0/ai/gams/utility/PrioritizedRegion.html)

[Java API](http://jredmondson.github.io/gams/docs/java/index.html?com/gams/utility/PrioritizedRegion.html)

Prioritized_Regions are a subclass of Regions with an added priority value. Priority values 
must be integers greater than zero. 

## C++ Example

```
std::vector<gams::utility::GPS_Position> points;
points.push_back(gams::utility::GPS_Position(40,80));
points.push_back(gams::utility::GPS_Position(41,80));
points.push_back(gams::utility::GPS_Position(41,81));
points.push_back(gams::utility::GPS_Position(40,81));
Prioritized_Region pr(points, 0, "prioritized_square_region");
pr.priority = 5;
```

This defines a Prioritized_Region named `prioritized_square_region` consisting of the GPS points 
(40,80), (41,80), (41,81), and (40,81). The next line sets the priority of the region to 5. 

```
Madara::Knowledge_Engine::Knowledge_Base kb;
pr.to_container(kb); // insert prioritized region into kb using name already assigned to object
pr.to_container(kb, "new_prioritized_region"); // change name and put in different kb location
```

This creates a representation of the region in the Knowledge_Base kb. 

```
pr.modify();
```

Modify resends the region information using the name and Knowledge_Base previously used in 
`to_container`.

```
Prioritized_Region copy;
copy.from_container(kb, "square_region"); // copy Region
copy.from_container(kb, "prioritized_square_region"); // copy Prioritized_Region
```

This creates a copy of the Prioritized_Region object from `kb`. The first option looks at variables 
with the prefix "square_region" and reports back true or false based on whether `kb` holds a valid 
Prioritized_Region object at "square_region". In the case of copying a Region, the priority is 
defaulted to 1. The values are stored in a MADARA Knowledge_Base like this:

```
prioritized_square_region.object_type=2;
prioritized_square_region.type=0;
prioritized_square_region.size=4;
prioritized_square_region.priority=5;
prioritized_square_region.0=[40,80,0];
prioritized_square_region.1=[41,80,0];
prioritized_square_region.2=[41,81,0];
prioritized_square_region.3=[40,81,0];
```

This format can be used in initialization files to seed a knowledge base with known regions. 
`object_type` is an internally used value in `to_container` to verify that an object is of the same 
type or a valid conversion type. Prioritized_Region objects have `object_type` of 2.

***

# Search Area

[C++ API](http://gams.readthedocs.io/en/latest/d1/d9e/classgams_1_1pose_1_1SearchArea.html)

[Java API](https://static.javadoc.io/ai.gams/gams/1.2.0/ai/gams/utility/SearchArea.html)

A Search Area is a collection of Prioritized_Region objects. 

## C++ Example

```
std::vector<gams::utility::GPS_Position> points1;
points1.push_back(gams::utility::GPS_Position(40,80));
points1.push_back(gams::utility::GPS_Position(41,80));
points1.push_back(gams::utility::GPS_Position(41,81));
points1.push_back(gams::utility::GPS_Position(40,81));
Prioritized_Region pr1(points1, 0, "pr1");
pr1.priority = 5;

std::vector<gams::utility::GPS_Position> points2;
points2.push_back(gams::utility::GPS_Position(41,80));
points2.push_back(gams::utility::GPS_Position(42,80));
points2.push_back(gams::utility::GPS_Position(42,81));
points2.push_back(gams::utility::GPS_Position(41,81));
Prioritized_Region pr2(points2, 0, "pr2");
pr2.priority = 50;

```

This defines two Prioritized_Region objects named `pr1` and `pr2`. `pr1` consists of the GPS points 
(40,80), (41,80), (41,81), and (40,81) and has priority 5; `pr2` consists of the GPS points 
(41,80), (42,80), (42,81), and (41,81) and has priority 50. 

```
std::vector<gams::utility::Prioritized_Region> regions;
regions.push_back(pr1);
regions.push_back(pr2);
Search_Area sa(regions, "sa");
```

This creates a Search_Area object consisting of the two Priority_Regions already created. 

```
Madara::Knowledge_Engine::Knowledge_Base kb;
sa.to_container(kb); // insert prioritized region into kb using name already assigned to object
sa.to_container(kb, "new_sa"); // change name and put in different kb location
```

This creates a representation of the Search_Area in the Knowledge_Base kb. 

```
sa.modify();
```

Modify resends the region information using the name and Knowledge_Base previously used in 
`to_container`.

```
Search_Area copy;
copy.from_container(kb, "sa"); // copy Search_Area
copy.from_container(kb, "pr1"); // copy Prioritized_Region
copy.from_container(kb, "square_region"); // copy Prioritized_Region
```

This initializes a Search_Area from the Knowledge_Base. The first example copies an existing 
Search_Area object. The second version is the name of a Prioritized_Region. This creates a 
Search_Area with a single Prioritized_Region. The third version copies an existing Region. This 
gets casted to a Prioritized_Region with the priority defaulted to 1. With the first method, the 
Knowledge_Base would have the following:

```
sa.object_type=4;
sa.size=2;
sa.0="pr1";
sa.1="pr2";
pr1.object_type=2;
pr1.priority=5;
pr1.type=0;
pr1.size=4;
pr1.0=[40,80,0];
pr1.1=[41,80,0];
pr1.2=[41,81,0];
pr1.3=[40,81,0];
pr2.object_type=2;
pr2.priority=50;
pr2.type=0;
pr2.size=4;
pr2.0=[41,80,0];
pr2.1=[42,80,0];
pr2.2=[42,81,0];
pr2.3=[41,81,0];
```

This format can be used in initialization files to seed a knowledge base with known Search_Area. 
`object_type` is an internally used value in `to_container` to verify that an object is of the same 
type or a valid conversion type. Search_Area objects have `object_type` of 4. `sa.size` is the 
number of regions in the Search_Area. `sa.0` and `sa.1` are the locations of the regions that 
belong in the Search_Area. 
