<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Noise%20Offset) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Noise%20Offset/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Noise%20Offset/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Noise%20Offset/configs)</sub>

---

`Noise Offset` (`NO`) allows you to add additional noise to the training images, theoretically making the generated images more contrasted and vivid.

<br>

Compared values:

- `0.00` - `BD`,

- `0.05`,

- `0.10`,

- `0.15`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

It's indeed strange that the `DLR` slightly decreases with increasing `NO` for `GR = 1.02`, while for `GR = ∞`, it skyrockets.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

And the `loss` increases in all cases except for `0.05`, which is often recommended to use. However, for `GR = ∞` and `NO = 0.15`, something very creepy seems to happen.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Noise%20Offset/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

Finally, we have a clear example of an overtrained model with noticeable artifacts :)

Actually, the image periodically becomes more vivid and contrasted. However, in the case of `GR = 1.02` with `NO = 0.10` and `NO = 0.15`, the similarity with the character seriously deteriorates, and the colors can become significantly washed out. But now we finally understand what the `GR` restriction protects us from :) In the case of `GR = ∞`, good results are achieved with both `NO = 0.05` and `NO = 0.10`, but in the latter case, the initial epochs are terrible, and something of quality is obtained only towards the end of training.

---

##### CONCLUSION

I would say it's safer to use the default value of `0.00`, but for the sake of experimentation, you can try `0.05`. It's also worth mentioning that `SDXL` model has been trained with `0.0357` noise offset and it could be good choice too. Beyond that, various issues start to arise.

---

> Next - [**Model Training** ‐ Comparison - [Min SNR Gamma]](./Model-Training--‐--Comparison---‐--%5BMin-SNR-Gamma%5D)
