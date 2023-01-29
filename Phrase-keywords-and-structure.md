At the time of writing, the `dicts.py` containing all of the words for the script to use is saved in a dictionary structure. You can run `dicts.py` in a similar way to `promptgen.py` to quickly see the structure in a terminal/CLI in case you make any changes.

Any one of these can be placed in [brackets] in your template input to replace with a random selection, including categories and sub-categories like [Relations], which will return a value from any randomly-selected list contained within. 

Here is the full list of default keywords:

* Adjectives
    * VisAdjs
    * ObjAdjs
    * CharAdjs
    * Colors
* Subjects
    * Characters
        * Chars
        * CharObjs
    * Creatures
        * LandCreas
        * AirCreas
        * SeaCreas
    * Vehicles
        * LandVehicles
        * AirVehicles
        * SeaVehicles *
        * SpaceVehicles
* Settings
    * CharSets
    * CreaSets
        * LandCreaSets
        * AirCreaSets
        * SeaCreaSets *
    * ObjSets
        * LandObjSets
        * SeaObjSets
        * AirObjSets
        * SpaceObjSets
    * AllSets
* Relations
    * LandRels
    * AirCreaRels
    * AirObjRels
    * SpaceObjRels
* VisualModifiers
    * Styles
    * Qualities

*Sea creature and vehicle settings have the relations embedded in the phrases, so there is no Sea relation list unless you add your own.

Meanwhile, the special keywords [listadj], [liststy], and [listqual] will pull multiple random phrases from the [VisAdjs], [Styles], and [Qualities] lists. Special keywords are defined near the top of `promptgen.py`. You can change what list they reference by simply changing the structure within the prompts dictionary that they reference:

![Selection_236](https://user-images.githubusercontent.com/122599135/215296010-f1eb4660-4a7b-4062-9d07-0b18416c54c1.png)