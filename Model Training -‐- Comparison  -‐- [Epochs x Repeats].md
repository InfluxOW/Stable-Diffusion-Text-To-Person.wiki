<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Epochs%20x%20Repeats) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Epochs%20x%20Repeats/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Epochs%20x%20Repeats/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Epochs%20x%20Repeats/configs)</sub>

---

One of the first questions that every guide provides its own answer to is, "What's better: 100 epochs with 1 repeat, or 50 epochs with 2 repeats, or 25 epochs with 4 repeats...?" In general, does the ratio of epochs to repeats affect the result if the total number of steps remains the same?

<br>

Compared values:

- **100x1** - `B`,

- **50x2**,

- **20x5**,

- **10x10**.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

The peak `DLR` varies slightly, but a clear logic of growth doesn't seem to be apparent.

<br>

<sub>`Loss(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

As the number of epochs varies in each case while the total number of steps remains constant, we will use the `loss(step)` graph.

It is evident that the graphs are almost identical, and the lowest graphs are only slightly different, likely due to the time difference between training the models. The only notable observation is that with more epochs and fewer repetitions, the graph tends to be more irregular. At `10x10`, the graph is very smooth, while at `100x1`, it is much more jagged.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Epochs%20x%20Repeats/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

While many results may look different, the quality appears to be nearly identical across all of them. The models produce results that fit the general style and exhibit both successful and unsuccessful outcomes in each case.

---

##### CONCLUSION

There is one nuance that is influenced by the ratio of the number of epochs to the number of repeats, which we will discuss a bit later, but for now, there seems to be **no difference**, and the quality of the result is more influenced by randomness. The only advantage of having more epochs is that, if desired, we can choose from a larger number of models.

---

> Next - [**Model Training** ‐ Comparison - [Resolution]](./Model-Training--‐--Comparison---‐--%5BResolution%5D)
