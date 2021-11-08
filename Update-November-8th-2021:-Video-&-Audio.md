I decided to add a new step in the roadmap, before 1.0 Video Processing will be available.

While the branch is currently not merged, it will add OpenCVs `videoio` module as a dependency. I don't plan on using any features of OpenCVs other modules as the whole point of `crisp` was to do what OpenCV does except from scratch. I'm making an exception for file i/o, it's just convenient to have a solution that's portable and already supports most video formats. If you're curious, the interface code uses about ~100 lines of OpenCV functionality total, compared to the thousands of `crisp` only code.

I'm also thinking about audio processing, though it may be pushed past 1.0 at a later point. It is kind of a different world. `crisp` strives to be generic and while this is true so far as all functions that can be applied to images can also be applied to videos, audio signals are 1D (instead of 2D like images) and are thus inherently not supported by the library as it is currently. I'm unsure for now on how audio will be handled but I do think I will add it at some point.

To follow the progress on the video module, consider visiting the official [Roadmap](https://github.com/Clemapfel/crisp/projects/1)
