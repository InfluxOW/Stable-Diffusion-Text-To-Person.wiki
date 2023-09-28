<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Scheduler) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Scheduler/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Scheduler/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Scheduler/configs)</sub>

---

`Scheduler` defines the function of `LR` changing during the training.

<br>

Compared values:

- `cosine` - `BD`,

- `constant`,

- `polynomial`.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/LR.png?raw=true)

In `TensorBoard`, in addition to the graphs we have previously discussed, there are also graphs showing the changes in `LR` for the `U-Net` and `Text Encoder`. It's easy to understand which function is which.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

`DLR` initially gradually increases and then follows the function defined by the `Scheduler`.

<br>

<sub>`Loss(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/Loss.png?raw=true)

In the case of `GR = 1.02`, all the graphs converge into one, which suggests that `Scheduler` may not have a significant impact on the results.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

On the other hand, with `GR = ∞`, the graphs differ, but it's strange that with `constant` we get the highest loss, even though intuitively it might seem like it should be the opposite.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

As for these grids, it's clear that the assumption was correct - `Scheduler` doesn't have a significant impact on the result with `GR = 1.02`. However, with `GR = ∞`, its influence is hard to ignore. If on the final epochs, `cosine` and `polynomial` lead to the model barely learning since `DLR` gets closer to zero, with `constant` training continues at full strength.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Scheduler/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

The results with the `cosine` and `polynomial` are similar across all cases, and subjectively, they appear to be better than `constant`. It's possible that this outcome could be due to a random chance, or perhaps the intermediate epochs might yield better results than the final ones.

##### CONCLUSION

Given the similarity between `cosine` and `polynomial` schedulers, it's easier to stick with the standard `cosine` scheduler. In theory, `constant` scheduler should significantly speed up training as it doesn't slow down over time, but the results may be less stable, and you might need to select the best epoch, whereas with the other two schedulers, the final epoch usually provides high quality results almost always.

---

> Next - [**Model Training** ‐ Comparison - [Noise Offset]](./Model-Training--‐--Comparison---‐--%5BNoise-Offset%5D)