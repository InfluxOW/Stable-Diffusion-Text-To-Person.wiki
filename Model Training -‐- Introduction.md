### MODEL TRAINING

So, we will train the `LoRA` model. The essence of `LoRA` comes down to the fact that during image generation it inserts additional layers between the neural network layers. 

We can generate an image of a random person. It is the base image. If we add a `LoRA` to the generation then base image will "shift" in a new direction, such as updating image style or changing person's appearance to the one that `LoRA` has been trained on.

---

<sub>Here is the image with and without Lana Del Rey `Lora`.</sub>

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Model%20Training/LoRA%20Example.jpg)

---

An important advantage we will greatly benefit from is that we can train `LoRA` on any checkpoint and then apply it to all the checkpoints based on the same neural network. I.e. `LoRA` trained on any checkpoint based on `SD1.5` can be applied to all other checkpoints based on `SD1.5`. It may not perform well everywhere, but technically it will work. We will discuss this aspect separately in a further comparison.
