<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Aspect%20Ratio) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Aspect%20Ratio/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Aspect%20Ratio/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Aspect%20Ratio/configs)</sub>

---

We will examine how the dataset aspect ratio affects the results.

<br>

Compared values:

- `cropped images with square aspect ratio` - `B`,

- `original images with random resolutions and aspect ratios`.

---

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/Loss%20-%20Epoch.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/Loss%20-%20Epoch.png?raw=true)

If we look at the `loss(epoch)` graphs, we can see again that there are fewer epochs than expected. The reason here is the same as before - `Buckets` and `Batch Size`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

The `DLR` for both `GR` in the case of original images is slightly lower than for cropped ones.

<br>

<sub>`Loss(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/Loss%20-%20Step.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/Loss%20-%20Step.png?raw=true)

However, the `loss`, on the contrary, is lower, which is strange because previously, when the `DLR` decreased, the `loss` increased.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Aspect%20Ratio/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

So, the quality of the results definitely did not worsen and may have even improved. Despite this, I would still like to warn you about possible issues because a large number of image groups with different resolutions and aspect ratios can negatively impact training.

Once, I tried to train a model on over 300 photos, and the training was not progressing at all, even though I obtained excellent results on a dataset of 50 photos from the same dataset. I couldn't understand what the problem was until, out of curiosity, I decided to crop all these photos to a 1:1 aspect ratio, which surprisingly solved the problem. Perhaps this issue is not as critical on small datasets, but it's still something to keep in mind.

##### CONCLUSION

On small datasets, it seems like you can use uncropped images. However, on larger ones, it's advisable to bring them to a square aspect ratio by cropping. In general, you can always do this to avoid any issues.

---

> Next - [**Model Training** ‐ Comparison - [Batch Size]](./Model-Training--‐--Comparison---‐--%5BBatch-Size%5D)