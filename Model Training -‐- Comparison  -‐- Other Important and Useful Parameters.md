You can read about all the parameters in the [Kohya SS Documentation](https://github.com/bmaltais/kohya_ss/blob/master/docs/LoRA/options.md). I will only explore the most important and useful for me.

#### LoRA Network Weights

You can use an existing model as a starting point for a new training. It might be useful if your training stopped for some reason or if your model turned out undertrained.

#### Save Every N Epochs | Save Every N Steps

By default, the model is only saved at the end of the training. You can change this behavior and save the model every N epochs or steps. I highly recommend you to save the model every 5% or 10% of the training. If the model overtrains, you will have some options to choose from.

#### Caption Extension

You may prepare a caption file for each image. It should help the model to better understand what it should learn and what should not. But it is only required if you are training a style or more than one character at once. In case of one character captions doesn't actually help. I will probably add the comparison later.

Anyway, default extension is `.caption`. If you don't have any `.caption` files next to the images then captions aren't being used.

#### Seed

Setting seed will help you to reproduce the result. Models with the same seed and same other settings will most likely give the same results. But it actually depends on different factors, probability isn't `100%`. By default, random seed is generated during every training so you won't get the same results with `100%` probability.

#### Cache Latents to Disk

With this option turned on, compressed images will be saved to disk. If you have a lot of images in the dataset or if you are using regularisation images, then it will save some time in subsequent trainings.

#### Learning Rate | Text Encoder Learning Rate | U-Net Learning Rate

As we've discussed, manually setting `LR` is required for non-adaptive optimizers. Because we're using adaptive optimizer, it's fine to set all these `LR` to `1`, as [mentioned in the optimizer documentation](https://pytorch-optimizers.readthedocs.io/en/latest/optimizer/#pytorch_optimizer.DAdaptAdam).

### LR warmup

Despite documentation says this parameter only affects `constant_with_warmup` scheduler, it's not. If you set it to `N%`, then `Learning Rate` will grow from `0` to `1` during `N%` of the training. With `10%` it will look like this.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/LR%20Warmup.png?raw=true)

#### Gradient Checkpointing

By default, the whole checkpoint is being loaded into VRAM during training. With this parameter turned on, checkpoint loads into VRAM gradually and is being used piece by piece. It actually saves **A LOT OF VRAM**. And it doesn't affect result quality. I don't understand why it is disabled by default.

#### CrossAttention

Here we can set optimization algorithms.

[xFormers](https://github.com/facebookresearch/xformers) is a library developed by the Meta AI team. It speeds up training and reduces memory usage by implementing [memory-efficient attention](https://arxiv.org/abs/2112.05682) and [Flash Attention](https://arxiv.org/abs/2205.14135). `SDPA` is [`Scaled Dot Product Attention`](https://pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention.html) optimization. It's native PyTorch implementation of the same algorithms.

Here's how these optimizations impacts my RTX 4080 PC during training with 7 Gb model [`2.8D STABLE BEST VERSION`](https://civitai.com/models/77446/28d-stable-best-version):

- `xFormers` + `Gradient Checkpointing` - `8.3 Gb` VRAM | `15 min` training,

- `SDPA` + `Gradient Checkpointing` - `8.7 Gb` VRAM | `23 min` training,

- `xFormers` - `15.6 Gb` VRAM | `33 min` training,

- `Gradient Checkpointing` - `Out of Memory Error`.

Winner is pretty obvious.

Some people say that these cross attention optimizations has negative impact on result quality. As you could see, we made some pretty good results with usage of `xFormers`. And in case of large models you don't have an alternative option.

#### Samples

You can generate sample images during training with checkpoint you're training on. It can really help you in some sutiations and will allow you to see the training progress. For example, from these samples you can understand that the model has overtrained and stop training. But if you train on one checkpoint but are going to use another checkpoint to generate images (according to the guide) then overtraining on the current checkpoint may not happen on another checkpoint. Anyway, sampling doesn't make anything worse.

You can generate samples every N epochs or steps. I suggest you to sample every 5% or 10% of the training.

Sample prompt should be something that doesn't exist in the training dataset. You can use my prompt `masterpiece, best quality, (<instance prompt> <class prompt>:1.2), green t-shirt, beach, ocean, upper body, looking at viewer --n low quality, worst quality, bad anatomy, bad composition, poor, low effort --w 768 --h 768 --l 3.5 --s 50 --d 1`.  Don't forget to replace placeholders. All the prompt parameters are well described in the UI.

---

> Next - [**Model Training** ‐ Comparison - Summary](./Model-Training--‐--Comparison---‐--Summary)