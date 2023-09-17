<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Resolution) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Resolution/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Resolution/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Resolution/configs)</sub>

---

So, we can train our model at different resolutions. The model's resolution affects the minimum resolution of images we should use for training.

<br>

Compared values:

- **512x512** - `D`,

- **768x768** - `B`,

- **1024x1024**,

- **1280x1280**.

---

And let's immediately look at one nuance that will arise with this parameter, as well as with some others.

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/Loss%20-%20Epoch.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/Loss%20-%20Epoch.png?raw=true)

If we look at the `loss(epoch)` graphs, we will see that the number of epochs changes depending on the resolution. But we didn't change it, did we? The answer is `Batch Size` and `Buckets`.

A `Bucket` is a group of images with the same resolution.

The principle of how they work is well described in the [Kohya GUI documentation](https://github.com/bmaltais/kohya_ss/blob/master/docs/LoRA/options.md#bucket-resolution-steps):

> Each training image will be sorted into separate buckets by *<Bucket Resolution Steps>* (default is `64`) pixels according to their size. This sorting is done for each vertical and horizontal.
> 
> If the image size does not fit the specified size of the bucket, the protruding part will be cut off.
> 
> For example, if the maximum resolution is 512 pixels and the bucket step size is every 64 pixels , then the buckets will be 512, 448, 384... but a 500 pixel image will be put into a 448 pixel bucket, with an extra 52 pixels are clipped.

`Batch size` is the number of images processed in parallel.

Regardless of the chosen resolution, all larger images are downscaled to it, while smaller images are either upscaled to it (if the corresponding setting is enabled) or, when cropped, fall into the group of images with lower resolution according to the step size.

Now, let's break it down with our example. All images in the dataset are initially cropped to a `1:1` aspect ratio, and the `Batch Size` is set to `3`. The minimum image resolution in the dataset is `862x862`. Essentially, this is the maximum model resolution we can choose to ensure all images fall into one group. So, when we select `512x512` and `768x768` resolutions, the number of epochs remains unchanged because all images fit into one corresponding larger group. However, when we choose a resolution larger than the resolution of the smallest image in the dataset, such as `1024x1024` and `1280x1280` in our case, all images with resolutions smaller than the selected one start to split into groups. In general, the more of these groups there are, the worse the training becomes.

And this is how `Batch Size` affects:

> Note that we always load images from the same bucket for each batch, so having too few images in a bucket will unintentionally reduce the number of batches.

> Since all the images read at the same time for each batch must be the same size, if the sizes of the training images are different, the number of images that are processed simultaneously may be less than the specified number of batches.

So, if the number of images in a group is not a multiple of `Batch Size`, then `Batch Size` is reduced. However, it's not entirely clear whether it is reduced for a specific `Bucket` or overall. In any case, this reduction in `Batch Size` leads to a decrease in the number of epochs, even though the total number of steps remains the same, and a large number of image groups introduces instability into the training process. More details on `Batch Size` as well as the `Aspect Ratio` of images in the dataset will be discussed a bit later.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

With `GR = 1.02`, as the resolution increases, `DLR` also slightly increases, but with `GR = ∞`, the logic changes, and for `1280x1280`, `DLR` is lower than for `1024x1024`, which is unusual. Perhaps in this case, the `Buckets` and `Batch Size` played a role.

<br>

<sub>`Loss(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/Loss%20-%20Step.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/Loss%20-%20Step.png?raw=true)

The `loss` decreases with increasing resolution. Since `SD1.5` was originally trained on `512x512` resolution images, and some checkpoints based on it were fine-tuned on `768x768`, the lowest `loss` is achieved for them.

Additionally, resolution is the first among the parameters we've discussed that directly impacts training time and VRAM:

- `512x512` - `11 min`, `8.6 Gb`;

- `768x768` - `17 min`, `9.7 Gb`;

- `1024x1024` - `25 min`, `10.9 Gb`;

- `1280x1280` - `39 min`, `13.1 Gb`.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

The grids clearly show that the checkpoint has a significant impact on the results. On `EpicRealism`, results on models with higher resolutions are much less stable and of lower quality compared to `DreamShaper`. This aligns with the observation that [checkpoints indeed have a substantial influence](https://youtu.be/Wk88rK9Zh1Y?t=663). Some results on `DS` in `1024x1024` and `1280x1280` resolutions are notably better than those at lower resolutions. However, with `ER`, the difference is not as clear. It's also evident that there are often deformations in the results for the `1280x1280` model, and the `512x512` results appear less detailed and of lower quality.

---

The question arises: "If we trained the models at a higher resolution, should we generate images at a higher resolution than `768x768`?" Let's try increasing the resolution to `1024x1024`.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/ER%20-%20Simple%20Prompt%20-%201024x1024.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt%20-%201024x1024.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/DS%20-%20Simple%20Prompt%20-%201024x1024.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt%20-%201024x1024.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/ER%20-%20Random%20Prompt%20-%201024x1024.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt%20-%201024x1024.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%201.02/DS%20-%20Random%20Prompt%20-%201024x1024.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Resolution/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt%20-%201024x1024.jpg?raw=true)

So, it's evident that even models trained at a higher resolution don't guarantee that results at this higher resolution will be of good quality. In the case of `DS`, you can still notice some improvement in quality, and the percentage of deformations is not very high. However, with `ER`, it's as if all images at high resolution immediately become worse. In other words, we introduce even more randomness into the result, depending on the specific checkpoint.

---

##### CONCLUSION

Here's a summary:

1. `512x512` occasionally suffers from quality issues and deformations, so it's recommended only if you're limited by VRAM.

2. `768x768` produces the most stable and high-quality results, both at `768x768` and `1024x1024`.

3. `1024x1024` may improve results on some checkpoints while increasing the chance of deformations but is not critical. You can train models at this resolution in addition to `768x768`, but it's unlikely to replace it.

4. `1280x1280` significantly increases the deformation rate without substantial improvements in results. Given the vastly increased training time and VRAM consumption, there's no practical reason to train models at this resolution.

---

> Next - [**Model Training** ‐ Comparison - [Aspect Ratio]](./Model-Training--‐--Comparison---‐--%5BAspect-Ratio%5D)
