<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Clip%20Skip) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Clip%20Skip/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Clip%20Skip/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Clip%20Skip/configs)</sub>

---

`Clip Skip` (`CS`) determines which layer from the end of the `CLIP` model vectors will be sent to the `U-Net`. There are a total of `12` layers, and by default, the vectors are sent from the last layer. However, in leaked `Novel AI` checkpoint, the vectors are sent from the second-to-last layer. Due to the merging of this checkpoint with many others, `CS = 2` went around the world.

That's what the guides, documentation and Google say. However, even if we try to change `CS` at the base `SD1.5` checkpoint, it will still influence the result, although it would seem that it should not.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Stable%20Diffusion/Clip%20Skip/Stable%20Diffusion%201.5.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Stable%20Diffusion/Clip%20Skip/Realistic%20Vision%205.1.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Stable%20Diffusion/Clip%20Skip/Epic%20Realism%205.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Stable%20Diffusion/Clip%20Skip/Dreamshaper%208.jpg?raw=true)

<br>

Compared values:

- `1` - `D`,

- `2` - `B`.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/Loss.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

Neither `DLR` nor `loss` are affected.

---

The grids this time will be a little unusual: we will set `CS` not only when training the model, but also when generating images.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Clip%20Skip/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

---

##### CONCLUSION

It seems that the difference is not significant, but I prefer to use `CS = 2` both during training and generation.

---

> Next - [**Model Training** ‐ Comparison - [Precision]](./Model-Training--‐--Comparison---‐--%5BPrecision%5D)
