With the KeyframeSelection node, images can be extracted from videos.
It supports Sharpness selection and Sparse Distance selection.

In the node settings, click on the (+) icon for Media Paths.

Add the path to the video file.

_Known supported file types:_ .mp4, ...

At the moment, the KeyframeSelection node can not be connected to a following node.
Background: https://github.com/alicevision/meshroom/issues/232#issuecomment-540688506

**Workaround:**

- Copy the folder path from KeyframeExtraction output
- Set it as the Live Reconsturuction Image Folder Path (and set the update interval)
- _Start_ watching the folder and execute the graph.
