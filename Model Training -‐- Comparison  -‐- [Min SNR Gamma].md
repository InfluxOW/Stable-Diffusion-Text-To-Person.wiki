<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Min%20SNR%20Gamma) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Min%20SNR%20Gamma/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Min%20SNR%20Gamma/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Min%20SNR%20Gamma/configs)</sub>

---

`Min SNR Gamma` (`SNR`) is a [training technique](https://github.com/TiankaiHang/Min-SNR-Diffusion-Training) that aims to make the training process more stable.

<br>

Compared values:

- `0` - `D`,

- `5` - `B`,

- `10`,

- `20`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

The change in `SNR` is minor but affects `DLR`.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

And it has a much more significant effect on `loss`. [Documentation](https://github.com/bmaltais/kohya_ss/blob/master/docs/LoRA/options.md#min-snr-gamma) gives `5` as the most optimal value, and indeed - with `SNR = 5` we get the minimum `loss` in both cases.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Min%20SNR%20Gamma/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

The scary `loss(epoch)` graphs showed that the results in the case of `SNR = 0` should be categorically not similar to the character, but this is far from the case and there are similarities in all cases.

---

##### CONCLUSION

Although all the results seem very similar and with approximately the same level of quality, I will still trust the graphs and documentation, choosing recommended value `5`.

---

> Next - [**Model Training** ‐ Comparison - [Clip Skip]](./Model-Training--‐--Comparison---‐--%5BClip-Skip%5D)
