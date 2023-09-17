<sub>[Models](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/Comparison/Weight%20Decay) | [Logs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Weight%20Decay/logs) | [Graphs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Weight%20Decay/graphs) | [Configs](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/tree/master/Comparison/Weight%20Decay/configs)</sub>

---

Let's continue examining the optimizer parameters.

`Weight Decay` (`WD`) is a regularization technique that helps to prevent model overfitting, ensuring that the model performs well not only on training data but also on unseen data.

<br>

Compared values:

- **0.00** - `D`,

- **0.01**,

- **0.20**,

- **0.60** - `B`,

- **1.00**.

**ChatGPT**:

> When applying weight decay, the optimization process adjusts the model's weights with the following modification to the parameter update step:
> 
> `weight = weight - learning_rate * (gradient + weight_decay * weight)`
> 
> Here, `weight` represents the model's weight for a specific parameter, `gradient` is the gradient of the loss with respect to that weight, `learning_rate` is the step size of the optimization, and `weight_decay` is the regularization strength.
> 
> 1. `weight_decay = 0.00`: In this scenario, there is no weight decay applied during the optimization process. The model's weights are updated using only the gradient of the loss with respect to the weights and the learning rate. This could lead to overfitting if the model starts to memorize the training data, especially if the model architecture is complex and the dataset is relatively small. The lack of weight decay means there's no explicit penalty for larger weights, so the model might become overly sensitive to noise in the training data.
> 
> 2. `weight_decay = 0.01`: With a small weight decay value like 0.01, the regularization effect is relatively mild. The optimization process still heavily relies on the gradient of the loss, but a small penalty is applied to the weights to discourage them from becoming too large. This can help prevent some degree of overfitting and improve generalization to unseen data. It strikes a balance between learning from the training data and preventing excessive weight growth.
> 
> 3. `weight_decay = 0.20`: Increasing the weight decay to 0.20 introduces a stronger regularization effect. The penalty for larger weights becomes more significant, which can help the model generalize better. This level of weight decay might be appropriate when dealing with a moderately complex model and a medium-sized dataset. It reduces the risk of overfitting by constraining the model's capacity to fit noise in the training data.
> 
> 4. `weight_decay = 0.60`: A weight decay value of 0.60 implies a substantial regularization effect. The optimization process places significant emphasis on preventing the model's weights from growing too large. This can be useful when dealing with very complex models and relatively small datasets. However, using such a high weight decay value might also risk underfitting, where the model might struggle to capture important patterns in the data due to the strong regularization.
> 
> 5. `weight_decay = 1.00`: With a weight decay of 1.00, the regularization effect is very strong. This would usually lead to severe underfitting, as the model's weights are heavily penalized, making it difficult for the model to learn from the data effectively. It's unlikely that such a high weight decay value would be useful in practice, as it would likely result in poor model performance on both the training and validation datasets.

---

<sub>`DLR(step)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/DLR.png?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/DLR.png?raw=true)

It's evident that, overall, `WD` doesn't have a significant impact on `DLR`.

<br>

<sub>`Loss(epoch)`</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/Loss.png?raw=true)

With `GR = 1.02`, `WD` has no impact on the model's loss, and all the graphs almost merge into one. The only distinguishable graph is due to the temporal difference in model training.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/Loss.png?raw=true)

With `GR = ∞`, the impact on the model's loss is more evident. However, there is some error introduced by the fact that there was a time gap between training the model with `WD = 0.60` and the others, which may result in its loss graph being lower than it should be. It seems more logical for the `WD = 0.60` graph to fall between `WD = 0.20` and `WD = 1.00`.

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/ER%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/ER%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/DS%20-%20Simple%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/DS%20-%20Complex%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/DS%20-%20Complex%20Prompt.jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/ER%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%201.02/DS%20-%20Random%20Prompt.jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/Weight%20Decay/graphs/GR%20%E2%88%9E/DS%20-%20Random%20Prompt.jpg?raw=true)

As seen from the graphs, `WD` doesn't have any significant impact on the results with `GR = 1.02`. With `GR = ∞`, the difference between `WD = 0.00` and `WD = 0.01` is minimal in most cases, and `WD = 1.00` occasionally produces unstable results.

---

##### CONCLUSION

When `GR` is low, it seems most logical to forget about `WD` and use the **default value**. However, with an unlocked `GR`, based on the graphs, grids, and information from ChatGPT, it appears that you can use any value within the range of **0.01 - 0.60**.

---

> Next - [**Model Training** ‐ Comparison - [Bias Correction]](./Model-Training--‐--Comparison---‐--%5BBias-Correction%5D)
