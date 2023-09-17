<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Betas) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Betas/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Betas/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Betas/configs)</sub>

---

Since we've started with optimizer parameters, let's continue exploring them. This parameter is a tuple of two coefficients. Since I'm not well-versed in this topic, I'll provide a description from different sources sometimes.

**ChatGPT**:

> **Beta1**: This tool helps you decide how much you want to remember about the slopes (gradients) of the path you've taken so far. If you set it higher, you remember more of the past, which can help you move more steadily. If you set it lower, you pay more attention to recent changes and can react quickly to new information.

> **Beta2**: This tool helps you decide how much to consider the changes in slope (gradients) as you move. If you set it higher, you pay more attention to how the slopes are changing over time. If you set it lower, you focus more on the general trend and might ignore small, sudden changes.

<br>

Compared values:

- **(0.9, 0.99)** - `B`,

- **(0.9, 0.999)** - `D`.

Thus, we will compare the default value with a value that appears in many guides for some reason and which I blindly adopted in my basic settings.

Additionally, we will see how `GR` affects this parameter. Almost all the further comparisons will be divided into two parts: `GR = 1.02` and `GR = ∞`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

It's evident that increasing `beta2` unlocks the growth of `DLR`. And when `GR` is unlocked, an even stronger increase in `DLR` begins.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

Despite `DLR` growth, the `loss` has hardly changed. It can be said with some stretch that it slightly decreased with the increase of `beta2`.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Betas/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

---

##### CONCLUSION

Increasing `beta2` has almost no impact on the quality or accuracy of the results. It seems that, once again, sticking with the **default value** is a simpler choice.

---

> Next - [**Model Training** ‐ Comparison - [Weight Decay]](./Model-Training--‐--Comparison---‐--%5BWeight-Decay%5D)