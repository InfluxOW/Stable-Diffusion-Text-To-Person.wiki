<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Bias%20Correction) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Bias%20Correction/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Bias%20Correction/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Bias%20Correction/configs)</sub>

---

The penultimate optimizer parameter in the comparison.

**ChatGPT**:

> Adam bias correction is a technique used in the Adam optimization algorithm to reduce bias in the estimated first and second moments of gradients during early training iterations. It involves scaling the moving averages of gradients and squared gradients by correction terms that depend on the iteration number. This correction helps to provide more accurate and stable updates to model parameters, enhancing optimization performance.

<br>

Compared values:

- `true` - `B`,

- `false` - `D`.

I have a separate story related to this parameter. I found two guides where almost identical settings were presented for model training, but in one case, the models turned out to be good, while in the other, they quickly overtrain and started producing heavily distorted results. By eliminating parameters one by one, I came to the conclusion that this particular parameter had an impact on the results. However...

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Bias%20Correction/graphs/GR%201.02/DLR.png?raw=true)

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Bias%20Correction/graphs/GR%201.02/Loss.png?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Bias%20Correction/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Bias%20Correction/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

...However, if we look at the graphs and grids now, we won't see any difference in the results. Perhaps at the time of my experiment there was some bug that resulted in incorrect results, but now everything is fine.

---

##### CONCLUSION

Again, **default value** is a simpler choice.

### UPDATE

It happened again at a later trainings. Maybe bug came back with another update. Or it is triggered by random. Or it is triggered by another parameter. Anyway, if your results looks like this, use `use_bias_correction=True` optimizer argument.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/Artefacts.png?raw=true)

---

> Next - [**Model Training** ‐ Comparison - [Decouple]](./Model-Training--‐--Comparison---‐--%5BDecouple%5D)