Welcome to the RotationToolbox_Learning wiki!
Just a place to collect usefull code snippets and links to good articles and youtube videos!
````
## Gimbal lock
Why care? 
The problem is described well here:
* https://www.youtube.com/watch?v=zc8b2Jo7mno  
We could avoid this problem using  quatarions  
This also explains why ROV should calculate its euler angles in the order Y-->X-->Z

## Usefull youtube links
### Quatarions:
https://www.youtube.com/watch?v=KdW9ALJMk7s

### Lattice multiplication  
* intro:
https://www.youtube.com/watch?v=gS6TfWUv97I&feature=iv&src_vid=KdW9ALJMk7s&annotation_id=annotation_290160
* Example on quatarions:
https://www.youtube.com/watch?v=tf7mpLG48Wk&feature=iv&src_vid=KdW9ALJMk7s&annotation_id=annotation_737442
* Calculating a example
https://www.youtube.com/watch?v=8gST0He4sdE

           <sudo apt-get install>

## Representation of "Coordinate systems"

### Rotation quatarion
* Axis of spin --> "Unit vector"
* Angle of spin --> "Alpha"

### Point in 3D space
* described with X,Y,Z from origio(0,0,0)
* Uses euler angles to describe rotation
* Should be converted from degrees to radians before one would convert to quatarions. 
