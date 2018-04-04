Welcome to the hwtIde wiki!

This is prototype of schematic editor used as visualizer for HWToolkit.

Automatic layout algorithm is based on classification of components into columns based on its connections.
Component which has most components connected is considered as root and it is placed in the middle others are placed on the sides like they are connected. For connections there are made rooting nodes and A* algorithm search the best was from source to destination. These two steps are repeated until there is not any rooting node which will overflow due to many connection in it.

Routing algorithm is not ideal. I am searching for improvement.

Maybe useful links

http://www.c-sharpcorner.com/article/using-generic-algorithms-to-layout-circuit-boards/

http://rtsys.informatik.uni-kiel.de/~biblio/downloads/theses/msp-dt.pdf

https://notebooks.azure.com/trackdr/libraries/patrickfuller-jgraph/html/python/force_directed_layout.py

http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=FB110B21635101CF9C87B20551AF4E8E?doi=10.1.1.47.7745&rep=rep1&type=pdf

http://www.eclipse.org/elk/documentation/tooldevelopers/graphdatastructure/jsonformat.html

https://github.com/eclipse/elk

https://rtsys.informatik.uni-kiel.de/confluence/display/KIELER/KLay+Layered


https://github.com/ogdf/ogdf/tree/master/src/ogdf

https://docs.yworks.com/yfileshtml