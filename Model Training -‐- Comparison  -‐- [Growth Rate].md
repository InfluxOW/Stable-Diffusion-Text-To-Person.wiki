<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Growth%20Rate) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Growth%20Rate/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Growth%20Rate/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Growth%20Rate/configs)</sub>

---

And we will begin with a parameter that gave me the most difficulty, forcing me to train a bunch of additional models - `Growth Rate` (`GR`). This is an optimizer parameter that needs to be set in the `Optimizer extra arguments` field. It determines how much the `DLR` can grow in one training step. 

<br>

Compared values:

- **1.02** - `B`,

- **1.06**,

- **1.10**,

- **∞** - `D`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/DLR.png?raw=true)

From this graph, we can observe that as `GR` increases, `DLR` starts to grow more rapidly, and the training process begins earlier. There doesn't seem to be a significant difference between `1.06`, `1.10`, and `∞`, which we will further confirm.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/Loss.png?raw=true)

From this graph, you can observe that as `GR` increases, `loss` decreases , which theoretically should indicate a better trained model. Overall, it also appears that there is no significant difference between `1.06`, `1.10`, and `∞`.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/DS%20-%20Complex%20Prompt.jpg?raw=true)

From these grids, it's clear that as `GR` increases, the model starts training much earlier. At `1.02`, the training result only begins to manifest at 40% of the training, at `1.06`, it's already noticeable at 20% of the training, and at `1.10` and `∞`, it's visible at just 10% of the training. This clearly correlates with the peaks in `DLR` on the graph.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Growth%20Rate/graphs/DS%20-%20Random%20Prompt.jpg?raw=true)

By the last epoch, the difference between the models is almost negligible: there is almost no difference in image quality, as all the models both hit and miss in terms of capturing the desired appearance.

---

##### CONCLUSION

This parameter will be relevant throughout the further comparisons, so making a final conclusion about it is difficult at this point. Therefore, let's draw an interim conclusion.

As of now, **default value** with no restriction on `GR` seems like the most logical choice:

- there's no need to monitor another parameter;

- since training starts earlier and occurs faster, you can use fewer training steps to save time and expedite the entire process.

---

> Next - [**Model Training** ‐ Comparison - [Betas]](./Model-Training--‐--Comparison---‐--%5BBetas%5D)
