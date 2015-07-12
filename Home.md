Welcome to the pydocmap wiki!

![Sample tree map](https://github.com/jacksonofalltrades/pydocmap/blob/master/sample2.png)

The goal of this project is to make use of d3js to visualize code trees and provide navigation through them and ultimately to aid in accessing code documentation.

Currently, this is specifically written for visualizing python code trees and assumes the use of classes as leaf nodes. There's no reason this couldn't be extended to visualize code trees for other languages.

Working Functionality:
- Given the source root directory of a code tree, generate the metadata necessary to visualize the tree. The nodes in the tree are assigned values that are the calculated # of references to each class in the code tree (so classes referenced more frequently show up as larger boxes in the tree map).
- Run a simple http server and display a d3js treemap of the generated code tree
- Load and view multiple code trees. Simply pass multiple root dirs at once. They are cached so you only need pass them once

Future functionality:
- Leaf node classes will link to pydocs that are displayed in separate tabs or in dialogs
- More sophisticated calculation of reference counts
- Support for showing functions as well as classes
- Annotation and back-links from classes to code that references them
- Support specifying a text file with a list of code root paths (one per line) to use to generate tree maps