<sub>[Model](https://disk.yandex.ru/d/rUzOvcQnFE0d2g/model_sdxl.safetensors) | [Config](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Comparison/config_SDXL.json)</sub>

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Billie%20Eilish/1%20(1).jpg?raw=true)

---

#### Review

It is also possible to apply slightly adjusted final settings to train the model on the `SDXL` checkpoint. `SDXL` has its own pros and cons.

**Pros**:

- Significantly increased result quality. 

- Better anatomy.

- Significantly increased result resolution.

- Supports portrait, wide, ultrawide resolutions out of the box.

- No need to look for the best checkpoint to train the `LoRA` on. Base `SDXL` checkpoint already gives great results. From theory, it should be the most compatible with all the other checkpoints.

- Produces good results much more often.

- Doesn't require `Negative Embeddings`.

- Better reacts to prompts, especially stylization ones.

- Has way more interesting stylization `LoRAs`.

**Cons**:

- Requires **A LOT** of VRAM. Bare minimum is `8 Gb`, recommended minimum is `12 Gb`.

- Checkpoints and LoRAs are **A LOT** larger. `7 Gb` checkpoint and `0.5 Gb` LoRA are the things you should get used to.

- Increased training time.

- Increased image generation time.

- `AUTOMATIC 1111` has enormous RAM leaks when you switch between `SDXL` checkpoints.

- Due to checkpoint size, switching between `SDXL` checkpoints may take up to `10` seconds in the best case scenario. I my case it took up to `30` seconds. If you're storing checkpoints on HDD, then multiply this time by `2`, at least.

- Fewer `ControlNet` models available.

- May require Refiner model to further increase final image quality.

#### Training

Ok, lets open our final settings and adjust parameters step by step. 

- Enable `SDXL Model` checkbox in the `Source model` tab.

- Select `SDXL` model in the `Pretrained model name or path` field.

- Most likely, you'll had to reduce the `Batch Size`. Depends on your VRAM.

- Increase the resolution to `1024,1024`.

- In the `SDXL Specific Parameters` enable both checkboxes.

- Divide your `Network Rank` by `2` or even `3`. Even `128` is high enough.

- Add `--network_train_unet_only` to `Additional parameters`, otherwise you'll most likely receive an error.

- Enable `Full bf16 training` if your GPU supports `bf16`. It will significantly reduce VRAM usage.

- If you have training images with resolution lower than `1024x1024`, you can also disable `Don't upscale bucket resolution` checkbox to upscale the low resolution images.

- Set `Noise Offset` to `0.0357` if you didn't have it set up before.

- Disable sampling if you want to speed up the training a little. Otherwise, in prompt change `--w 768 --h 768` to `--w 1024 --h 1024`.

If you're receiving `Out of VRAM` error, try decreasing `Batch Size` first, then try decreasing `Network Rank`. Close all the OS applications. If training takes too long, decrease epochs a little, could still be fine.

Here's VRAM usage distribution with all the specified settings updated:

- `Batch Size = 5`, `Network Rank = 128` - `15.1 Gb`;

- `Batch Size = 1`, `Network Rank = 128` - `11.2 Gb`;

- `Batch Size = 1`, `Network Rank = 64` - `9.6 Gb`.

It's pretty hard to fit into `8 Gb` with these settings. But `Adafactor` optimizer requires less VRAM:

- `Batch Size = 5`, `Network Rank = 128` - `13.3 Gb`;

- `Batch Size = 1`, `Network Rank = 128` - `9.2 Gb`;

- `Batch Size = 1`, `Network Rank = 64` - `8.6 Gb`.

But I'm not going to go deep into it because it requires different set up.

**Anyway, you can find model and the settings in the header.**

#### Generation

Add `--no-half-vae` flag to `AUTOMATIC 1111` launch parameters to avoid possible errors. Don't forget to remove `SD1.5` VAE. Change it to `Automatic` or download [`SDXL` VAE](https://huggingface.co/stabilityai/sdxl-vae/blob/main/sdxl_vae.safetensors).

Mostly, generation is no different from `SD1.5`. You have significantly increased resolution range available. There's also no need to add any `Negative Embeddings` in the `Negative Prompt`. It's enough to add a few words to the `Negative Prompt`. For example, `low quality, worst quality, bad anatomy, bad composition, poor, low effort`.

The main thing changed is the `Sampler`. For some reason, previously used `DPM++ 2M Karras` sampler produces a lot of artifacts so it's better to use something else. I use `DPM++ 2S a Karras`, but it could be not the best possible option.

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Stable%20Diffusion/Sampler%20-%20SDXL.jpg?raw=true)

Anyway, that's it. You can use everything you know from `SD1.5`. I'll only show you how you can select different resolutions in prompt.

```
{[set height]1024[/set][set width]1024[/set]|[set height]1344[/set][set width]768[/set]|[set height]1480[/set][set width]1024[/set]|[set height]1144[/set][set width]915[/set]|[set height]886[/set][set width]1182[/set]|[set height]836[/set][set width]1254[/set]|[set height]768[/set][set width]1365[/set]|[set height]670[/set][set width]1564[/set]}
```

#### Results

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Billie%20Eilish/1%20(2).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Billie%20Eilish/1%20(3).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Billie%20Eilish/1%20(4).jpg?raw=true)

---

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Karina%20Istomina/1%20(1).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Karina%20Istomina/1%20(2).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Karina%20Istomina/1%20(3).jpg?raw=true)

![](https://github.com/InfluxOW/Stable-Diffusion-Text-To-Person/blob/master/Images/Examples/SDXL/Karina%20Istomina/1%20(4).jpg?raw=true)

---

> Next - [**Useful Links**](./Useful-Links)