<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Batch%20Size) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Batch%20Size/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Batch%20Size/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Batch%20Size/configs)</sub>

---

`Batch Size` (`BS`) determines the number of images processed in parallel, thereby reducing the overall training time. This parameter also affects the total number of training steps, reducing them by a factor of `BS`.

As I mentioned before when explaining the concept of `Buckets`, the number of images in a single group should be a multiple of `BS` (or a multiple of its `Repeats` if it's greater than `1`). If we have only one group, then the number of images in that group should also be a multiple of `BS` or `Repeats`. I have `33` images in the dataset and `Repeats` is `1`, so compared values are:

- `1` - `D`,

- `3` - `B`,

- `11`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/DLR.png?raw=true)

Yes, that little blue line is the `DLR(step)` graph with `BS = 11`. Due to the low `GR`, `DLR` cannot increase as rapidly as required by the small number of steps because of the increased `BS`, which is another drawback of having a low `GR`.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

The main concern raised against `BS > 1` is that it degrades the final image quality, [as even mentioned in the documentation](https://github.com/bmaltais/kohya_ss/blob/master/docs/LoRA/options.md#train-batch-size). To avoid this, it is recommended to manually increase `LR`, but in our case, we're not modifying it, and as seen in the graphs, our optimizer increases `DLR` for us.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

The graphs show that with `BS = 11`, the loss is indeed higher compared to the other two cases. Additionally, increasing `BS` directly affects training time and VRAM consumption:

- `1` - `26 min`, `8.2 Gb`;

- `3` - `17 min`, `9.2 Gb`;

- `11` - `15 min`, `13.3 Gb`.

With each increment of `BS` by 1, approximately `0.5 GB` of VRAM is consumed. It's evident that while there is an initial significant speedup in the training, when increasing `BS`, there comes a point where the speed improvement becomes insignificant, but VRAM usage continues to increase. Therefore, it's crucial to manually determine the optimal `BS` value, considering these trade-offs.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

With `BS = 11` and `GR = 1.02` the model doesn't learn effectively, so we will exclude it from further comparisons.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Batch%20Size/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

So, personally, once again, I cannot choose a clear winner in terms of quality; in all cases, there are both successful and unsuccessful results.

---

##### CONCLUSION

Our smart optimizer handles all the issues, so it makes sense to choose based on training speed and VRAM consumption. Also, keep in mind that the number of images in your dataset/image group should ideally be a multiple of your `BS` or `Repeats`. In most cases, there's probably no need to go beyond the range of `2-5`.

---

> Next - [**Model Training** ‐ Comparison - [Network Rank]](./Model-Training--‐--Comparison---‐--%5BNetwork-Rank%5D)
