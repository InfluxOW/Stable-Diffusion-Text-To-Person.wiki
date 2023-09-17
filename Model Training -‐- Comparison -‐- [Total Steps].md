<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Total%20Steps) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Total%20Steps/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Total%20Steps/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Total%20Steps/configs)</sub>

---

Now, we will see how the total number of training steps affects the result. We can influence it in two ways: either increase the number of epochs or increase the number of repeats per image. I have chosen the first path.

<br>

Compared values:

- `1650`,

- `3300` - `B`,

- `6600`,

- `13200`.

I should note that this is the number of training steps without taking into account the `Batch Size`. So, with `BS = 3`, there will effectively be three times fewer steps because three images will be processed in one step.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/DLR.png?raw=true)

Again, it's evident that due to the small number of steps and the limited `GR`, the model with 1650 steps will be undertrained.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

On the other hand, with unlocked `GR`, everything looks good in all cases. `DLR` increases to its peak value, and then depending on the number of steps, it decreases more quickly or more slowly.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

Due to the different number of epochs and steps, it's challenging to compare these graphs, but it's evident that overall, the graphs with fewer total steps tend to resemble the graphs with more total steps.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Total%20Steps/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

As predicted, with `GR = 1.02` and `1650` steps, the model remained underfit and lacked similarity to the character, while for the same number of steps and `GR = ∞`, the result was much better. However, with `GR = ∞` and `13200` steps, the model ended up overfitting towards the later epochs. This is reflected in a decrease in similarity, clear artifacts, simplification of the background, and, in rare cases, a decrease in the model's "mobility", meaning it responds less effectively to prompts. But around the 70-80% epoch mark with `13200` steps, the results should be better.

---

##### CONCLUSION

So far, the main advantage of `GR = 1.02` is that we can train the model extensively without it overfitting. However, this advantage is somewhat questionable.

In general, we have two approaches to training:

1. train for a small number of total steps (`1500-3000`) and make additional training if the model is undertrained;

2. train for a large number of total steps (`6000-12000`) and select the most successful epochs before model becomes overtrained.

Personally, I prefer the second approach.

---

> Next - [**Model Training** ‐ Comparison - [Scheduler]](./Model-Training--‐--Comparison---‐--%5BScheduler%5D)
