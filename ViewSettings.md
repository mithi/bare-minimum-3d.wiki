```ts
interface ViewSettings {
    camTx: number
    camTy: number
    camTz: number
    camZoom: number
    canvasToViewRatio: number
    cubeRx: number
    cubeRy: number
    cubeRz: number
    defaultCamOrientation: string
    defaultCamZoffset: number
}

```
The `defaultCamOrientation` specifies the orientation of the cube when `cubeRx=0`, `cubeRy=0` and `cubeRz=0` (which are rotations of the cube) are all zero. 

As discussed in the other pages, The world coordinate frame has the yellow point as the origin, the yellow axis is the z axis, the red axis is the y axis and the blue axis is the y axis, and `dataZoffset=1` (the pyramid).

| `defaultCamOrientation="z-forward-x-left"` | ``defaultCamOrientation="z-up-x-left"` |
|---|---|
|<img width="1150" alt="Screen Shot 2020-08-31 at 4 14 59 PM" src="https://user-images.githubusercontent.com/1670421/91698440-510a9280-eba5-11ea-8854-9828e11490c5.png">|<img width="1161" alt="Screen Shot 2020-08-31 at 4 15 11 PM" src="https://user-images.githubusercontent.com/1670421/91698448-549e1980-eba5-11ea-8659-d8bcbb95db8f.png">|

| `defaultCamOrientation="z-up-x-forward"` | `defaultCamOrientation=z-forward-x-right` |
|---|---|
|<img width="1160" alt="Screen Shot 2020-08-31 at 4 15 23 PM" src="https://user-images.githubusercontent.com/1670421/91698449-5536b000-eba5-11ea-9625-0a8bffdc6173.png">|<img width="1150" alt="Screen Shot 2020-08-31 at 4 15 33 PM" src="https://user-images.githubusercontent.com/1670421/91698454-55cf4680-eba5-11ea-8e78-0822199e3b20.png">|

# `defaultCamZoffset`
- `defaultCamZoffset` is the distance of the camera coordinate frame from the world coordinate frame origin when `camTz=0` in the `zAxis` direction of the world coordinate frame. 
- `camTx` is the distance of the camera from the world coordinate frame origin in the `xAxis` direction of the world coordinate frame. 
- `camTy` is the distance of the camera from the world coordinate from  origin in the `yAxis` direction of the world coordinate frame.

<img width="537" alt="Screen Shot 2020-08-31 at 4 23 48 PM" src="https://user-images.githubusercontent.com/1670421/91700655-d04d9580-eba8-11ea-895b-8e305227bdb9.png">

#  `cubeRx`, `cubeRy`, and `cubeRz`

The world coordinate frame has the yellow point as the origin. `cubeRx`, `cubeRy`, and `cubeRz` are angles in degrees for which the cube is rotated where the turning point is the origin of the coordinate frame. In the picture below `cubeRx=0`, `cubeRy=27.5`, `cubeRz=0` which is wrt to the origin of the world coordinate frame.
  
<img width="1243" alt="Screen Shot 2020-08-31 at 4 58 03 PM" src="https://user-images.githubusercontent.com/1670421/91702327-29b6c400-ebab-11ea-9876-a979886a0c6d.png">

# If you want the cube to rotate with respect to the center of the `floor` of the cube. Make the `cubeZoffset=1`
In the picture below `Rx=-25`, `Ry=0` `Rz=-25.8` which is wrt to the origin of the world coordinate frame.

<img width="1265" alt="Screen Shot 2020-08-31 at 5 05 58 PM" src="https://user-images.githubusercontent.com/1670421/91703105-44d60380-ebac-11ea-837c-a0d82ea08262.png">


# `cam.zoom` and `canvasToViewRatio`
To better understand the `cam.zoom` and `canvasToViewRatio` I'm going to borrow some images from the following:

- [x] [Scratch a Pixel 2.0: Finding the 2D pixel coordinates of a 3D Point Explained from Beginning to End](https://www.scratchapixel.com/lessons/3d-basic-rendering/computing-pixel-coordinates-of-3d-point/mathematics-computing-2d-coordinates-of-3d-points)

- [x] [Gabriel Gambeta: Computer Graphics from scratch (Perspective Projection)](https://www.gabrielgambetta.com/computer-graphics-from-scratch/perspective-projection.html)

<img width="778" alt="Screen Shot 2020-08-31 at 4 26 19 PM" src="https://user-images.githubusercontent.com/1670421/91700667-d479b300-eba8-11ea-9f24-bc56c8ad8eeb.png">
<img width="798" alt="Screen Shot 2020-08-31 at 4 26 40 PM" src="https://user-images.githubusercontent.com/1670421/91700670-d5aae000-eba8-11ea-8f67-a0a557b26024.png">
<img width="259" alt="Screen Shot 2020-08-31 at 4 27 51 PM" src="https://user-images.githubusercontent.com/1670421/91700673-d6437680-eba8-11ea-954d-2ae46d84702a.png">
<img width="803" alt="Screen Shot 2020-08-31 at 4 37 02 PM" src="https://user-images.githubusercontent.com/1670421/91700679-d6dc0d00-eba8-11ea-9077-e40f0b2167b8.png">

# Bottomline if you increase the `cam.zoom` **or** `canvasToViewRatio` everything will appear bigger. If you decrease them, they will appear smaller.











