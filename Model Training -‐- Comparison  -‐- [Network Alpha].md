<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Network%20Alpha) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Network%20Alpha/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Network%20Alpha/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Network%20Alpha/configs)</sub>

---

`Network Alpha` (`NA`) determines how easily the model memorizes information. However, this value makes sense not on its own but in relation to `NR` - `NA/NR`. In other words, the "memorization strength" of the model is reduced by a factor of `NA/NR` (always between `0` and `1`).

<br>

Compared values:

- `1` - `BD`,

- `32`,

- `64`,

- `128`,

- `192`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

According to the `DLR(step)` graphs, increasing `NA` results in a lower `DLR`, meaning that the worse the model's memorization ability, the harder it learns.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

Which, in turn, leads to almost identical `loss(epoch)` graphs for all cases.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Network%20Alpha/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

It seems like the smart optimizer is handling everything for us, preventing any mistakes and resulting in consistent quality across different scenarios.

---

##### CONCLUSION

You can use any value within the range of `1` to `NR`, but it's easiest to leave it at the default value of `1` and not pay much attention to it.

---

> Next - [**Model Training** ‐ Comparison - [Total Steps]](./Model-Training--‐--Comparison---‐--%5BTotal-Steps%5D)
