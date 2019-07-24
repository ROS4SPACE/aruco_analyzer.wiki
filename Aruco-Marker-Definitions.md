There are currently 3 different types of markers.

**Single markers and board markers cannot use the same dictionary!**

## Single Markers
Single markers, as the name implies, consist of only one marker.
They are defined by the following variables:
* dictionary: the dictionary the markers belong to
* marker_length: the edge length of a marker

## Grid Boards
Grid boards consist of single markers arranged in a grid pattern.
They are defined by the following variables:
* type: 'grid'
* dictionary: the dictionary the markers belong to
* x: the number of markers in x-direction
* y: the number of markers in y-direction
* marker_length: the edge length of a single marker
* separation: the distance between two markers
* first_marker: the ID of the first marker on the board, i.e. the lowest ID

The origin of a grid board is the lower left corner of the first marker which is also the lower left corner of the whole grid board.

## Cube Boards
Cube boards consist of single markers arranged in a grid pattern around a cube
They are defined by the following variables:
* type: 'cube'
* dictionary: the dictionary the markers belong to
* marker_length: the edge length of a single marker
* border: the distance between two markers and the thickness of the outer border
* first_marker: the ID of the first marker on the board, i.e. the lowest ID
* marker_per_side: the number of markers on **one** side in **one** direction. There are a total of `marker_per_side`^2 markers on each side

The origin of the cube board is the **center of the cube** around which the markers are arranged.