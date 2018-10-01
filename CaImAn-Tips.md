## Motion Correction tips

- Non-rigid motion correction is not always necessary. Sometimes, rigid motion correction will be sufficient and it will lead to significant performance gains in terms of speed. Check your data to before/after rigid motion correction to decide what is best for you. The boolean parameter `params.motion.pw_rigid` can be used to alternate between rigid and non-rigid motion correction using the same function `MotionCorrect.motion_correct`.

- When using piecewise rigid motion correction, use parameters that physically make sense. For example, a typical patch size could be around 100um x 100um since motion can in many times be approximated as rigid for smaller patches (if the imaging is not too slow). Similarly, the maximum allowed shifts can in typical 2p recordings chosen to correspond to 10um. The patch size is given by the sum of the parameters `params.motion.strides + params.motion.overlaps`. The maximum shifts parameter is `params.motion.max_shifts`. These values corresponds to pixels so make sure you have a rough idea of the spatial resolution of your data. There is a parameter for that `params.data.dxy`.

- Motion correction works in parallel by splitting each file in multiple chunks and processing them in parallel. Make sure that the length of each chunk is not too small by setting the parameter `params.motion.num_frames_split`.

## Online Processing tips

