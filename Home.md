A small package to transform declared 3d data (points, polygons, lines)
to 2d data. The output is intended to be fed to a [`bare-minimum-2d`](https://github.com/mithi/bare-minimum-2d) plot.

But you can checkout a demo application in: https://mithi.github.io/hello-3d-world/ and play with the parameters.
See also: [Why I created this project](https://github.com/mithi/bare-minimum-3d/wiki/Why-I-created-this-project)

This is how you use it:

```js 
import BareMinimum2d from "@mithi/bare-minimum-2d"
import renderScene from "@mithi/bare-minimum-3d"

const { container, data } = renderScene(
        viewSettings,
        sceneSettings,
        sceneOptions,
        data3d
    )

<BareMinimum2d {...{container, data} />

```

These are the shapes of [viewSettings, sceneSettings, and sceneOptions](https://github.com/mithi/bare-minimum-3d/blob/master/src/parameter-types.ts). Here is a [concrete example](https://github.com/mithi/bare-minimum-3d/blob/master/test/data/input-settings.ts). This is an [example of the data](https://github.com/mithi/bare-minimum-3d/blob/master/test/data/input-data-3d.ts) you pass in (`data3d`).
And finally, [this](https://github.com/mithi/bare-minimum-3d/blob/master/test/data/output-data-2d.ts) is what the function `renderScene` spits out, which you are expected to feed to the [`BareMinimum2d`](https://github.com/mithi/bare-minimum-2d) component.

- [`SceneOptions`](https://github.com/mithi/bare-minimum-3d/wiki/SceneOptions)
- [`SceneSettings`](https://github.com/mithi/bare-minimum-3d/wiki/SceneSettings)
- [`ViewSettings`](https://github.com/mithi/bare-minimum-3d/wiki/ViewSettings)

## Limitations

This library does not perform [clipping](https://www.gabrielgambetta.com/computer-graphics-from-scratch/clipping.html) or [hidden surface removal](https://www.gabrielgambetta.com/computer-graphics-from-scratch/hidden-surface-removal.html). It would be best to implement the **painter’s algorithm**, **back face culling**, and **depth buffering** , but this is not a priority in the foreseeable future.





