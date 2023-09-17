<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Decouple) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Decouple/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Decouple/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Decouple/configs)</sub>

---

The last optimizer parameter in the comparison.

**Google**:

> `Decouple` instructs the optimizer to learn `U-Net` and `Text Encoder` at different rates.

**ChatGPT**:

> `Text Encoder` transforms natural language descriptions into numerical representations, typically using word embeddings and sequence encoding.

**Habr**:

> `U-Net` performs iterative transformation of noise into the resulting image.

<br>

Compared values:

- **true** - `B`,

- **false** - `D`.

Similarly to the previous parameter, it's not entirely clear where this one came from because if you look at the [optimizer parameters](https://pytorch-optimizers.readthedocs.io/en/latest/optimizer_api.html#dadaptadam), you won't find either this parameter or the previous one. Strange.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Decouple/graphs/GR%201.02/DLR.png?raw=true)

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Decouple/graphs/GR%201.02/Loss.png?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Decouple/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Decouple/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

Despite the fact that with `decouple = false`, the `DLR` graph shows a sharp increase, and `loss` is the same as in other models, in fact, the model at any stage of training does not have any effect on the result.

---

##### CONCLUSION

`decouple = true` is a must have optimizer parameter.

---

> Next - [**Model Training** ‐ Comparison - [Epochs x Repeats]](./Model-Training--‐--Comparison---‐--%5BEpochs-x-Repeats%5D)
