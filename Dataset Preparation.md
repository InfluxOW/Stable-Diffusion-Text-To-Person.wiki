To train the model, you will need photos of the desired person, ranging from `10-15` pictures to an `infinite`. The most reasonable range is `15-30` photos. It's crucial that each photo should contain **only one person**. The higher the quality of the photos, the better: this includes both resolution and clarity. It's advisable to gather highly diverse photos: different lighting, environments, poses, and facial expressions. The less diverse your dataset, the more limited your final model may become. However, it's also important that the person's appearance in the photos remains relatively stable. Having significant variations such as weight, age, or facial tattoos in the dataset is not ideal.

In a general sense, considering the inherent randomness of the results, you can disregard all the optional rules and simply use all the decent photos you have. Graphic styles like `2D`, `3D`, `anime`, `Pixar`, and others can produce good results with any dataset. However, if you want to create something more realistic and resembling real photos, high-quality photos in the dataset are essential. Without them, generated faces may appear plastic and blurry.

Let's take a look at samples from the datasets used to generate the images from the [Examples](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/wiki/Examples).

---

<sub>Danila Poperechnij | [More](https://disk.yandex.ru/d/MxxeQtzP_w5cug/Danila%20Poperechnij)</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Datasets/Danila%20Poperechnij.jpg?raw=true)

<sub>Karina Istomina | [More](https://disk.yandex.ru/d/MxxeQtzP_w5cug/Karina%20Istomina)</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Datasets/Karina%20Istomina.jpg?raw=true)

<sub>Lana Del Rey | [More](https://disk.yandex.ru/d/MxxeQtzP_w5cug/Lana%20Del%20Rey)</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Datasets/Lana%20Del%20Rey.jpg?raw=true)

<sub>Skryptonite | [More](https://disk.yandex.ru/d/MxxeQtzP_w5cug/Skryptonite)</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Datasets/Skryptonite.jpg?raw=true)

---

And let's also take a look at our today's main character the ideal model of which we will be training further - **Billie Eilish**.

---

<sub>Billie Eilish| [More](https://disk.yandex.ru/d/MxxeQtzP_w5cug/Billie%20Eilish)</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Datasets/Billie%20Eilish.jpg?raw=true)

---

As you could see, in half of these datasets I deviated from some of the described rules, but the results turned out at least decent. We'll find out how it turns out with Billie as we go further.

---

> Next - [**Model Training** ‐ Introduction](./Model-Training--‐--Introduction)