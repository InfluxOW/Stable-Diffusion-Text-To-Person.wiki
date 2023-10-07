We've discovered a lot of things. Given this knowledge, lets start with default settings and iterate over all the meaningful parameters.

##### Dataset

`10-50` photos with exactly one person on them. The better the photo quality, the better the result. The higher the resolution, the better. Crop them to `1:1` aspect ratio to avoid possible issues.

##### Batch Size

It should be a multiple of number of images in your dataset. Increase it by `1` and analyse training speed and VRAM consumption until you get to the point when increasing doesn't speed up the training. In most cases, there's probably no need to go beyond the range of `2-5`.

##### Epochs | Total Steps

Optimal total steps count to start with is in range from `3000` to `6000`. `10` epochs is a nice number. So, `300-600` steps in a single epoch should be fine. Depending on these parameters, set repeats count.

Some Examples:

- `30` images, `10` repeats, `10` epochs - `3000` total steps,

- `15` images, `20` repeats, `10` epochs - `3000` total steps,

- `10` images, `30` repeats, `10` epochs - `3000` total steps,

- `50` images, `10` repeats, `10` epochs - `5000` total steps.

I think it's better to increase total steps count with dataset growth. If you want to go further and increase total steps even more, then increase epochs count, not the repeats count. Don't make epochs containing a lot of steps.

##### Save every N epochs

In our case saving every `1` epoch is fine.

##### Precision

Use `bf16` in both `Mixed Precision` and `Save Precision` if your GPU supports it. If it doesn't, then use `fp16`, there's almost no difference. If you're using `bf16` and you're running out of VRAM, then you can also set `Full bf16 Training` parameter. Using `fp16` and `Full fp16 Training` isn't working for some reason.

##### Number of CPU threads per core

Keep default `2`. It doesn't affect anything.

##### Seed

Keep default unless you want to compare different models. In that case you can set it to any number and use it in every comparable model.

##### Cache latents to disk

Turn on.

##### LR scheduler

`cosine` is the most trusted option.

##### Optimizer

`DAdaptAdam` is the choise.

##### Optimizer extra arguments

`decouple=True` is must have argument.

`Weight Decay` should be in range from `0.01` to `0.60`. It doesn't affect results too much so I'll use intermediate value.

If you have wierd artefacts in your results then try `use_bias_correction=True` argument.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/Artefacts.png?raw=true)

It's better to keep everything else at default. So, our arguments will be `decoupe=True weight_decay=0.20 use_bias_correction=True`.

##### Learning rate | Text Encoder learning rate | Unet learning rate

Optimizer suggests us to use `1` for all of them. I won't complain.

##### LR warmup

We have a smart optimizer so we want to keep `Learning Rate` at `1` from the start. Set this parameter to `0`.

##### Resolution

`768,768` is the best choice. If you are running out of VRAM, you can try lower resolutions, but it's definitely worse in terms of quality. You can use `1024,1024` if you have enough VRAM and you are eager to experiment. It might work. It might not.

##### Network Rank

The range of optimal values seems to be between `128` and `256`. Going higher doesn't make sense because the increase in VRAM usage isn't compensated by a corresponding improvement in quality. Going lower makes sense only if you are constrained by VRAM limitations, but it may decrease overall quality and similarity to the character.

##### Network Alpha

Leave the default value of `1`.

##### Clip Skip

It seems that the difference between `1` and `2` is not significant, but I prefer to use `2` both during model training and image generation.

##### Gradient Checkpointing

Turn on.

##### CrossAttention

Compare `SDPA` and `xFormers` and choose the best working option.

##### Min SNR gamma

`5` is the recommended value.

##### Noise Offset

Default value is fine. `0.05` showed a little better but a little unstable results. `SDXL` has been trained with `0.0357`. I guess, it could be good option too.

##### Samples

Sample every `1` epoch should be fine in our case.

Sample prompt should be something that doesn't exist in the training dataset. You can use my prompt `masterpiece, best quality, (<instance prompt> <class prompt>:1.2), green t-shirt, beach, ocean, upper body, looking at viewer --n low quality, worst quality, bad anatomy, bad composition, poor, low effort --w 768 --h 768 --l 3.5 --s 50 --d 1`. Don't forget to replace placeholders. All the prompt parameters are well described in the UI.

##### Checkpoint

[`Realistic Vision 2.0`](https://civitai.com/models/4201?modelVersionId=29460) is the best and most versatile option by default if you arent' going to use regularisation images.

##### Regularisation

Regularisation images actually help and make the result better. But you have to use high quality photos of real things. Not the generated ones. You need `Image Count * Repeats` count of regularisation images. For `man` and `woman`, you can use [my regularisation images](https://github.com/InfluxOW/Stable-Diffusion-Regularisation-Images).

It is better to train a model on both  [`Realistic Vision 2.0`](https://civitai.com/models/4201?modelVersionId=29460) and [`2.8D STABLE BEST VERSION`](https://civitai.com/models/77446/28d-stable-best-version). I highly recommend it because some checkpoints (`realism` checkpoints mostly) works better with `RV2.0` based models, while some others (`graphic` checkpoints mostly) works better with `28D28` based models. If you want to cover more checkpoints, you'll require both models.

**#UPD**: during additional experiments with different datasets, I repeatedly had situations where a model on `2.8D STABLE BEST VERSION` was incompatible with almost all checkpoints, while a model on `Realistic Vision 2.0` was compatible with almost all checkpoints. However, there were still exceptions. In general, I advise you to start with the model on `Realistic Vision 2.0` and then look at the situation from there.

---

> Next - [**Model Training** ‐ Comparison - Final](./Model-Training--‐--Comparison---‐--Final)