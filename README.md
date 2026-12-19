<div align="center">

# Calcifer, Croissants & Convolutional Networks ✨

### A most curious little computer vision laboratory

*Four fast.ai experiments · January–February 2020*

![Python](https://img.shields.io/badge/Python-D81B60?style=for-the-badge&logo=python&logoColor=white)
![fast.ai](https://img.shields.io/badge/fast.ai-7B2FF7?style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-FF8A00?style=for-the-badge&logo=pytorch&logoColor=20182A)
![Computer vision](https://img.shields.io/badge/Computer%20Vision-D81B60?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google%20Colab-7B2FF7?style=for-the-badge&logo=googlecolab&logoColor=white)

[My portfolio](https://minervarose.github.io/) · [Knowledge Constellation](https://minervarose.github.io/knowledge-constellation/)

</div>

---

## A little curiosity-driven computer vision

What distinguishes a croissant from a pain au chocolat, a Cyberman from a Dalek, or an ordinary flame from a remarkably charismatic fire demon? (Admittedly, that last distinction could be of tremendous importance in the Moving Castle.)

In early 2020, alongside my other explorations in applied AI, I embarked on a rather eclectic series of computer vision experiments with [fast.ai](https://www.fast.ai/). I was interested in the practical process of building an image classifier: collecting and organising images, adapting pretrained convolutional neural networks to a new task, inspecting their mistakes and investigating what might improve their predictions.

Naturally, there was no reason why the subjects of these experiments could not be a little whimsical. And since my earlier Android adventures had already involved [Dalek deterrence](https://github.com/MinervaRose/d.deterrence), I suppose that particular avenue of inquiry deserved further investigation.

Four original Jupyter notebooks are preserved in this repository. Together, they document experiments in binary and multiclass image classification, dataset preparation, transfer learning and model evaluation.

## The experiments

| Notebook | Classification task | Model |
|---|---|---|
| 🔥 [Fire or Calcifer?](./fire_or_calcifer_classifier.ipynb) | Ordinary fire or Calcifer from *Howl's Moving Castle* | ResNet-34 |
| 🌀 [Doctor Who Villains](./Fast_AI_Dr_Who_Classifier.ipynb) | Adipose, Cybermen, Daleks, the Silence and Weeping Angels | ResNet-50 |
| 🥐 [Bakery Classifier](./Bakery_custom_data_set_and_classifier.ipynb) | Croissants, baguettes and pains au chocolat | ResNet-34 |
| 🦋 [Leeds Butterfly Classifier](./Butterfly_Leeds_classifier.ipynb) | Ten butterfly categories from the Leeds Butterfly Dataset | ResNet-18 |

### 🔥 Fire or Calcifer?

[Open the notebook →](./fire_or_calcifer_classifier.ipynb)

A binary image classification experiment using a custom dataset of ordinary flames and Calcifer illustrations. Image URLs were collected for the two categories, the downloaded examples were inspected and manually cleaned, and a pretrained ResNet-34 was adapted to the task. The notebook explores model interpretation, fine-tuning, learning-rate selection and example predictions.

The essential question, of course, was whether a neural network could recognise a powerful fire demon before breakfast.

### 🌀 Doctor Who Villains

[Open the notebook →](./Fast_AI_Dr_Who_Classifier.ipynb)

A five-class classification experiment built around a custom collection of images. After dataset preparation and manual cleaning, the notebook records 513 training images and 128 validation images. A ResNet-50 model is trained and examined using classification losses, a confusion matrix and individual predictions.

This particular experiment also illustrates an important aspect of applied machine learning: not every prediction is correct, and further fine-tuning does not necessarily improve performance. I explicitly noted misclassifications and the potential value of larger, cleaner datasets.

Apparently, confusing a Cyberman with a Dalek is not an exclusively human problem.

### 🥐 Bakery Classifier

[Open the notebook →](./Bakery_custom_data_set_and_classifier.ipynb)

A three-class image classifier for baguettes, croissants and pains au chocolat. The notebook follows a fast.ai custom-dataset workflow, including image collection, preparation, ResNet-34 transfer learning, fine-tuning and interpretation of predictions.

The exercise also highlights how irrelevant or incorrectly labelled images can affect an apparently straightforward task. An interactive cleaning workflow from the original tutorial is documented but was not executed in the Colab environment.

A little scientific rigour, and a rather excellent excuse to look at pastries.

### 🦋 Leeds Butterfly Classifier

[Open the notebook →](./Butterfly_Leeds_classifier.ipynb)

An exploration of image-based species classification using the [Leeds Butterfly Dataset](http://www.josiahwang.com/dataset/leedsbutterfly/). Unlike the other three experiments, this notebook starts from an established research dataset rather than a custom web-image collection.

It documents the organisation of images into ten labelled categories, image verification, data augmentation (including flips), training a ResNet-18 with accuracy as a metric, and examining the model's confusions and predictions. The original dataset and its attribution are identified in the notebook.

A rather lovely intersection of computer vision and the natural world.

---

## Technical approach

The notebooks use the **historical fast.ai v1 API**, built on PyTorch, and were developed in Google Colab.

Although the individual choices vary by experiment, the collection covers the following practical workflow:

| Stage | Methods explored |
|---|---|
| Dataset preparation | Custom image collections or an existing labelled dataset; class directories; removal of unreadable images; visual inspection |
| Preprocessing | Resizing to 224 × 224 pixels, transformations and ImageNet normalisation |
| Validation | An approximately 80/20 training–validation split, with a fixed seed in the recorded workflows |
| Transfer learning | Pretrained ResNet-18, ResNet-34 and ResNet-50 CNNs with task-specific classification heads |
| Training | One-cycle training; unfreezing and fine-tuning in selected experiments; learning-rate exploration |
| Evaluation | Validation metrics, confusion matrices, high-loss examples and inspection of individual predictions |
| Model use | Examples of saving or exporting trained learners, reloading them and performing image inference |

The notebooks show the original exploratory process, including iterations and imperfect results, rather than presenting only a polished final model.

## Reproducibility and archival context

These are historical educational experiments, preserved primarily as a record of my technical development.

- The code uses fast.ai v1 conventions such as `ImageDataBunch`, `cnn_learner` and `fit_one_cycle`. Current fast.ai releases use different interfaces in some places.
- Some cells assume Google Drive paths, downloaded images or manually supplied CSV files. The repository contains notebooks, not a fully bundled dataset or execution environment.
- Image URLs and historical dependencies may no longer be available. Reproducing the experiments may require rebuilding datasets and adapting the original environment or code.
- The recorded validation results are exploratory; they are not independent test-set benchmarks or evidence of robust performance on new data.
- The three custom classifiers use web-sourced images, including fictional characters. Their inclusion in these educational notebooks does not confer rights to redistribute third-party imagery. Please respect original sources, dataset terms and rights holders.

For contemporary learning resources, visit [fast.ai](https://www.fast.ai/) and its [documentation](https://docs.fast.ai/).

## A little technical archaeology

I rather enjoy revisiting this chapter. The subjects may have been playful, but the questions were already familiar: How do we prepare data that a model can learn from? How do we know when it is confusing two concepts? What can its mistakes tell us about the dataset, the model and the problem we have chosen to formulate?

The work is part of my earlier technical journey, alongside the mobile applications, deep learning, reinforcement learning and autonomous vehicle projects documented in my broader GitHub portfolio.

---

<div align="center">

**Sabrina Palis**

[Portfolio](https://minervarose.github.io/) · [Knowledge Constellation](https://minervarose.github.io/knowledge-constellation/) · [GitHub](https://github.com/MinervaRose) · [LinkedIn](https://www.linkedin.com/in/sabrina-jp/)

*Technical curiosity and a little whimsy make rather excellent travelling companions.* ✨

</div>
