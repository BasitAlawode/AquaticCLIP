# AquaticCLIP: A Vision-Language Foundation Model for Underwater Scene Analysis

![AquaticCLIP](./images/model.png "Overview of AquaticCLIP architecture and training process.")


### Abstract
The preservation of aquatic biodiversity is critical in mitigating the effects of climate change. Aquatic scene understanding plays a pivotal role in aiding marine scientists in their decision-making processes. In this paper, we introduce AquaticCLIP, a novel contrastive language-image pre-training model tailored for aquatic scene understanding. AquaticCLIP presents a new unsupervised learning framework that aligns images and text in aquatic environments, enabling tasks such as segmentation, classification, detection, and object counting. By leveraging our large-scale underwater image-text paired dataset without the need for ground-truth annotations, our model enriches existing vision-language models in the aquatic domain. For this purpose, we construct a 2 million underwater image-text paired dataset using heterogeneous resources including YouTube, Netflix, NatGeo, etc. To fine-tune AquaticCLIP, we propose a prompt-guided vision encoder that progressively aggregates patch features via learnable prompts, while a vision-guided mechanism enhances the language encoder by incorporating visual context. The model is optimized through a contrastive pre-training loss to align visual and textual modalities. AquaticCLIP achieves notable performance improvements in zero-shot settings across multiple underwater computer vision tasks, outperforming existing methods in both robustness and interpretability. Our model sets a new benchmark for vision-language applications in underwater environments. 

## Two (2) Million Image-Text Paired Dataset Creation
Construction and cleaning process of our proposed 2 million image-text paired dataset used for the pre-training of our AquaticCLIP model.

![Two (2) Million Image-Text Paired Dataset](./images/image_caption_gen.png "2 Million Image-Text Paired Dataset.")

## Sample Image-Caption Pair
![Image-Caption Pair](./images/image_caption_pair.png "Image-Caption Pair.")

### The Dataset Download

A large chunk of our dataset is still private. We are working on the copyright. Once resolved, the full dataset will be made public. 

In the meantime, please find below the link parts of the dataset with over 65,000 image-caption pair.

 - [Images Link](https://drive.google.com/file/d/1LE6XoQQaM-RPAvV-JYsP9Tfjj3_uLF05/view?usp=sharing) - Size: 14.23 GB.
 - [Captions Link](https://drive.google.com/file/d/1ZJA4isolW4_pKwQdKKkmkCbkdkN7buoa/view?usp=sharing) - Size: 23 MB.

## Environment Setup 

This setup is tested only on Linux.

1. Clone this repository and navigate to AquaticCLIP

```
git clone https://github.com/BasitAlawode/AquaticCLIP.git AquaticCLIP
cd AquaticCLIP
```

2. Create environment and install dependencies

```
conda env create -f environment.yml
conda activate aquaticclip
```

## Text Generation with MarineGPT

3. Download the Vicuna-7b model weights from [here](https://huggingface.co/Vision-CAIR/vicuna-7b/tree/main) and put them in side the vicuna-7b folder. NOTE: all files (8 in total) 
in this link should be downloaded.

4. Download MarineGPTVicuna 7B stage 2 model from [here](https://www.dropbox.com/scl/fi/8uimfr9vjk8sa6yyvvnbk/marinegpt_vicuna_7B_stage2_ckpt.pth?rlkey=4cwn4cmgi8gjnqfyds2aqnw8s&e=1&dl=0) and put it inside the marinegpt_weight folder. NOTE: This weights are obtained from marinegpt repository.

5. Run the below file to generate captions for our sample images (located in the test_images folder). Generated captions will be located in the same folder.

```
python generate_captions_for_imgs.py
```

Unsupervised image and instance levels captions generation processes on a sample image using our object detector MRegionCLIP and MarineGPT:

<table align="center" border="0">
  <tr>
    <th><div align="center">
  <img src="images/image_text_gen1.png" width="400px" />
</div></th>
    <th><div align="center">
  <img src="images/image_text_gen2.png" width="420px" />
</div></th>
  </tr>
</table>


## AquaticCLIP Training and Downstream Analysis

![AquaticCLIP Training](./images/intro.png "AquaticCLIP Training and Inference.")

1. Step 1: Two Million Aquatic Image-Text Pairs. The dataset consists of paired aquatic images and enriched textual descriptions, which serve as input to the model. 
2. Step 2: Contrastive Loss Pretraining. Text and image pairs are processed by a text encoder and an image encoder. The embeddings are aligned through contrastive loss, reducing the distance between matching pairs and improving the model's ability to associate images with their corresponding textual descriptions. 
3. Step 3: Downstream Analysis.
4. Open and run ```train_inference.ipynb```.

Note: train_inference.ipynb contains our implementations of the following:
- Text Encoder
- Image Encoder
- Image - Text Caption Cleaning
- Prompt-Guided Vision Encoder (PGVE)
- Vision-Guided Text Encoder (VGTE)
- Cross-modal Contrastive Pre-training
- Downstream Analysis

## Results

<table align="center" border="0">
  <tr>
    <th><div align="center">
    <p>Instance Segmentation</p>
  <img src="images/Results_Inst.png" width="425px" />
</div></th>
    <th><div align="center">
    <p>Semantic Segmentation</p>
  <img src="images/Results_sem.png" width="400px" />
</div></th>
  </tr>
  <tr>
    <th><div align="center">
    <p>Object Counting</p>
  <img src="images/Results_count.png" width="400px" />
</div></th>
    <th><div align="center">
    <p>Object Detection</p>
  <img src="images/Results_Det.png" width="440px" />
</div></th>
  </tr>
</table>

## Acknowledgement
 - A part of our work is based on [MarineGPT](https://github.com/hkust-vgd/MarineGPT) and [RegionCLIP](https://github.com/microsoft/RegionCLIP).

## Citation

If you find our work useful for your research, please consider citing:

```bibtex
@article{alawode2025aquaticclip,
  title={AquaticCLIP: A Vision-Language Foundation Model for Underwater Scene Analysis}, 
  author={Basit Alawode and Iyyakutti Iyappan Ganapathi and Sajid Javed and Naoufel Werghi and Mohammed Bennamoun and Arif Mahmood},
  year={2025},
  eprint={2502.01785},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2502.01785}, 
}
```
