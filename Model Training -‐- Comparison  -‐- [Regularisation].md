<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Regularisation) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Regularisation/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Regularisation/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Regularisation/configs)</sub>

---

You can use regularisation images to make the model produce better results. I couldn't find a simple and clear description of how it works ANYWHERE. Anyway, if you are training a `woman` model, you may use different images of `women` as your regularisation images and so on.

Regularisation images are processing with your training images. If you have `N` training images with `M` repeats then you need `N * M` regularisation images. That's why it doesn't make sense to use regularisation images with small number of repeats. So, you have to reduce the number of epochs and increase the number of repeats as we did in `Epochs x Repeats` comparison. I will use `10` epochs with `10` repeats and `33` training images which leads to requirement of `330` regularisation images (`10 * 33`).

Some articles suggest you to use images out from `Stable Diffusion` itself. Fewer articles suggest you to use real photos. We'll try both. I will use [Unsplash](https://unsplash.com/) as a source for real photos due to free license. I will also crop them all to `1:1` aspect ratio.

<br>

Compared values:

- `No Regularisation` - `B`,

- `Regularisation with Realistic Vision 2.0 Images at 768x768 Resolution`,

- `Regularisation with SDXL Images at 1024x1024 Resolution`,

- `Regularisation with Unsplash Photos at Max Resolution`,

- `Regularisation with Unsplash Photos at 1024x1024 Resolution`,

- `Regularisation with Unsplash Photos at 768x768 Resolution`.

All the regularisation images you can find [here](https://disk.yandex.ru/d/w2vNeRiu4teLjA).

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

Graphs are, once again, pretty hard to analyse. I couldn't find any patterns.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

With `GR = 1.02` model isn't training enough so I excluded it from further comparison.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/1.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/GR%20%E2%88%9E/2.jpg?raw=true)

To find the intermediate winner we'll again divide images by groups. First group is images from `RV2.0` based models. At first I thought that `Unsplash 768x768` is a winner. Using these regularisation images, I trained a second group of 2 models (`Epic Realism 5` and `Realistic Vision 5.1`), but it showed poor results. Later I changed my mind about first group winner to `Unsplash Original Cropped`. Using these regularisation images, I trained a third group of 2 models. `SD1.5` model, once again, turned out controversial. `28D28` model was my second favorite in `Checkpoint Comparison` and with regularisation images it outperformed itself, somehow.

---

Now we'll compare these intermediate winners with basic models.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Common/DS%20-%20Random%20Prompt%20(1).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Common/DS%20-%20Random%20Prompt%20(2).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Common/1.jpg?raw=true)

Somehow, `28D28` model outperforms every other model.

---

So, we'll compare these models using random prompts and random checkpoints.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(1).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(2).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(3).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(4).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(5).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(6).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(7).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(8).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(9).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(10).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(11).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(12).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(13).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(14).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(15).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(16).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(17).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(18).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(19).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(20).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(21).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(22).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(23).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(24).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(25).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Billie%20-%20Random/1%20(26).jpg?raw=true)

`28D28` is a clear winner again! It copied a photo from dataset once and missed a prompt a few times. But in terms of similarity this is 100% winner.

---

I couldn't believe that random checkpoint can show such results. That's why I decided to train another models on a different character I showed you before - Karina Istomina. Settings are exactly the same as with Billie Eilish.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(1).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(2).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(3).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(4).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(5).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(6).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(7).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(8).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(9).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(10).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(11).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(12).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(13).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(14).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(15).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(16).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(17).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(18).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(19).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(20).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(21).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(22).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(23).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(24).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(25).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Regularisation/graphs/Karina%20-%20Random/1%20(26).jpg?raw=true)

This time `28D28` isn't such a clear winner. But both models with regularisation images are outperforming models without regularisation. There wasn't a single result where regularisation made an image worse in terms of similarity and quality.

---

##### CONCLUSION

Regularisation images actually help and make the result better. But you have to use high quality photos of real things. Not the generated ones. Some checkpoints (`realism` checkpoints mostly) works better with `RV2.0` based models, while some others (`graphic` checkpoints mostly) works better with `28D28` based models. So, I highly recommend you to train both models.

I trained a lot of models without regularisation images and made a lot of good images using them. But most of the time I had to make `100` images to find `3` good ones. Best case scenario was like `10%` of good outputs but average case scenario was `3%`. It seems that with regularisation images you can increase this chance to `10-20%`.

**#UPD**: during additional experiments with different datasets, I repeatedly had situations where a model on `2.8D STABLE BEST VERSION` was incompatible with almost all checkpoints, while a model on `Realistic Vision 2.0` was compatible with almost all checkpoints. However, there were still exceptions. In general, I advise you to start with the model on `Realistic Vision 2.0` and then look at the situation from there.

---

> Next - [**Model Training** ‐ Comparison - [Optimizer]](./Model-Training--‐--Comparison---‐--%5BOptimizer%5D)
