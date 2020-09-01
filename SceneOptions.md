# `SceneOptions`
```ts
interface SceneOptions {
    paper: ModelOptions
    xyPlane?: ModelOptions
    sceneEdges?: ModelOptions
    crossLines?: ModelOptions
    edgeAxes?: AxesOptions
    worldAxes?: AxesOptions
    cubeAxes?: AxesOptions
}

interface ModelOptions {
    color: string
    opacity?: number
}

interface AxesOptions {
    intersectionPointColor: string
    intersectionPointSize?: number
    xColor: string
    yColor: string
    zColor: string
    lineSize?: number
    edgeOpacity?: number
}
```

Here are some optional elements you can display in addition to your data
- `worldAxes`,
- `edgeAxes`
- `cubeAxes`
- `xyPlane`
- `crosslines`
- `cubeEdges`

<img width="1208" alt="Screen Shot 2020-08-31 at 2 41 55 PM" src="https://user-images.githubusercontent.com/1670421/91690786-20bcf700-eb99-11ea-8f1b-7a8a114e4e6e.png">
<img width="1191" alt="Screen Shot 2020-08-31 at 2 42 11 PM" src="https://user-images.githubusercontent.com/1670421/91690793-24e91480-eb99-11ea-9552-0b31f86ddc51.png">
<img width="1172" alt="Screen Shot 2020-08-31 at 2 42 25 PM" src="https://user-images.githubusercontent.com/1670421/91690795-2581ab00-eb99-11ea-9015-c5903dd813c7.png">
<img width="1258" alt="Screen Shot 2020-08-31 at 2 42 43 PM" src="https://user-images.githubusercontent.com/1670421/91690798-261a4180-eb99-11ea-8a53-5aaa56b161f1.png">
<img width="1249" alt="Screen Shot 2020-08-31 at 2 42 57 PM" src="https://user-images.githubusercontent.com/1670421/91690803-274b6e80-eb99-11ea-8c8e-479e10ed0d3d.png">
<img width="1258" alt="Screen Shot 2020-08-31 at 2 47 21 PM" src="https://user-images.githubusercontent.com/1670421/91690805-27e40500-eb99-11ea-8df4-15de2b56c925.png">


Each element is optional (except for `paper`), if you don't specify the required arguments for any of the elements, this particular element will not be shown.
