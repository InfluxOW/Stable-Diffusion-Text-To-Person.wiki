<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Optimizer) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Optimizer/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Optimizer/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Optimizer/configs)</sub>

---

The optimizer is responsible for finding the best values for the parameters of the trainable model. In simple terms, optimizers differ in the algorithms they use to search for these best values.

We won't compare all the possible optimizers because it will require changing a lot of other parameters and retraining the models. So, we will try `Prodigy` optimizer that is considered an successor of `DAdaptAdam` optimizer we've been using all this time. `Prodigy` also requires setting some additional optimizer args, you can find them in the configs.

<br>

Compared values:

- `DAdaptAdam` - `B`,

- `Prodigy`.

But we won't just compare them face to face as we did before. We'll also add regularisation to our comparison. So, we'll how it performs in these cases:

- `GR = 1.02`,

- `GR = ∞`,

- `Regularisation with Unsplash Photos at Max Resolution using RV2.0 model`,

- `Regularisation with Unsplash Photos at Max Resolution using 28D28 model`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

With `GR = ∞` graph has some wierd bumps we've never seen before.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

But it doesn't affect `loss` as I see.

---

I guess, we all are a little tired of the grids. So, lets compare models with the base settings and models with our most successful settings, but only change the optimizer in both cases.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(1).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(2).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(3).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(4).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(5).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(6).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(7).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(8).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(9).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(10).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(11).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(12).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(13).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(14).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(15).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(16).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Optimizer/graphs/Common/1%20(17).jpg?raw=true)

Ok, nothing actually changed. Results are pretty similar.

---

##### CONCLUSION

I don't see enough difference to change the optimizer. It's easier to stick with known `DAdaptAdam` optimizer for now.

---

> Next - [**Model Training** ‐ Comparison - [Other Important and Useful Parameters]](./Model-Training--‐--Comparison---‐--%5BOther-Important-and-Useful-Parameters%5D)
