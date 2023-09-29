<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Number%20of%20CPU%20Threads%20per%20Core) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Number%20of%20CPU%20Threads%20per%20Core/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Number%20of%20CPU%20Threads%20per%20Core/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Number%20of%20CPU%20Threads%20per%20Core/configs)</sub>

---

The name of the parameter speaks for itself. I have always wondered what it is and why it is needed.

<br>

Compared values:

- `1`,

- `2` - `BD`,

- `4`,

- `8`,

- `16`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Number%20of%20CPU%20Threads%20per%20Core/graphs/GR%201.02/DLR.png?raw=true)

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Number%20of%20CPU%20Threads%20per%20Core/graphs/GR%201.02/Loss.png?raw=true)

All the graphs merge into one of two according to a completely random principle.

---

To avoid the hassle of looking at a million grids of identical images, I kept only two.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Number%20of%20CPU%20Threads%20per%20Core/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Number%20of%20CPU%20Threads%20per%20Core/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

Even from the graphs it was clear that the parameter most likely did not affect anything, and that turned out to be the case. When it is increased, the `CPU` load increases, but it doesn't have any impact on the quality of the results or the training speed.

---

##### CONCLUSION

The parameter does not affect the result. It is easier to leave the **default value**.

---

> Next - [**Model Training** ‐ Comparison - [Checkpoint]](./Model-Training--‐--Comparison---‐--%5BCheckpoint%5D)
