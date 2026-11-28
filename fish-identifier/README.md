# Fish Identifier

A 2020 learning project: a TensorFlow / Keras model that identifies 12 fish species from photographs. It uses a frozen [Inception-ResNet-v2](https://tfhub.dev/google/imagenet/inception_resnet_v2/feature_vector/4) convolutional network as a feature extractor, with a small classification head I trained on a 12-class fish image dataset I collected myself (fish_filtered_12.1).

**Matt Harmer** · Lake Macquarie, NSW · [LinkedIn](https://www.linkedin.com/in/matt-harmer-me/) · [GitHub](https://github.com/mattharmer)

Source notebook: [`pAIrate_gpu_12.1.ipynb`](https://github.com/mattharmer/Fish-Identifier-Model/blob/master/pAIrate_gpu_12.1.ipynb) in [mattharmer/Fish-Identifier-Model](https://github.com/mattharmer/Fish-Identifier-Model) (default branch `master`). This is a research snapshot from 2020, trained in Anaconda with TensorFlow, not a production model. The source repo is MIT licensed (the licence is being added in [Fish-Identifier-Model PR #3](https://github.com/mattharmer/Fish-Identifier-Model/pull/3)).

---

## Problem

I wanted to see whether a convolutional neural network could tell similar-looking reef fish apart from ordinary photographs, using a 12-class fish image dataset I collected myself (fish_filtered_12.1). The practical test was: given a photo, which of 12 species is it?

## Approach

The working notebook is transfer learning, not a network built from scratch.

1. Download a zip of labelled photos and split each class 80/20 into training and validation folders.
2. Resize every image to 299×299 (the native input size for Inception-ResNet-v2) and scale pixel values to 0–1.
3. Augment the training images so the model sees more variety than the raw files.
4. Take a pre-trained Inception-ResNet-v2 model from TensorFlow Hub, freeze its weights, and use it as a feature extractor.
5. Train a two-layer classification head on those features for 12 species.
6. Plot training and validation accuracy and loss, then save the model in TensorFlow SavedModel format.

Conv2D, pooling and dropout layers are imported in the notebook, but they are not used in the trained model. The convolutional work is done by the Inception-ResNet-v2 backbone.

## Dataset

The notebook downloads `fish_filtered_12.1.zip` from `https://mattharmer.me/fish_filtered_12.1.zip` and reads 12 class folders. After the split, `ImageDataGenerator.flow_from_directory` reported:

- **1,920** training images
- **480** validation images
- **12** classes
- **2,400** images in total

The split is 80% train / 20% validation, taken in glob order for each class (the notebook does not shuffle before splitting, and there is no separate test set). A leftover cell evaluated 80% of one class as 160 images, which is consistent with 200 images in that class. The cell that printed a count for every class has no saved output, so I have not listed a per-class count for all 12.

Class folder names follow class, order, family, genus and species. One folder name has a typo (`NEMIPTERIDAES_COLOPSIS_BILINEATA`); that is almost certainly *Scolopsis bilineata*.

| Folder name in the notebook | Species | Common name |
| --- | --- | --- |
| `…_MYRIPRISTIS_KUNTEE` | *Myripristis kuntee* | Shoulderbar soldierfish |
| `…_NEONIPHON_SAMMARA` | *Neoniphon sammara* | Sammara squirrelfish |
| `…_CHAETODON_LUNULATUS` | *Chaetodon lunulatus* | Oval butterflyfish |
| `…_CORYPHAENA_HIPPURUS` | *Coryphaena hippurus* | Mahi-mahi |
| `…_HEMIGYMNUS_FASCIATUS` | *Hemigymnus fasciatus* | Barred thicklip |
| `…_LUTJANUS_FULVUS` | *Lutjanus fulvus* | Blacktail snapper |
| `…_NEMIPTERIDAES_COLOPSIS_BILINEATA` | *Scolopsis bilineata* | Bridled monocle bream |
| `…_ABUDEFDUF_VAIGIENSIS` | *Abudefduf vaigiensis* | Indo-Pacific sergeant |
| `…_AMPHIPRION_CLARKII` | *Amphiprion clarkii* | Clark's anemonefish |
| `…_CHROMIS_CHRYSURA` | *Chromis chrysura* | Stout chromis |
| `…_DASCYLLUS_RETICULATUS` | *Dascyllus reticulatus* | Reticulated dascyllus |
| `…_PLECTROGLYPHIDODON_DICKII` | *Plectroglyphidodon dickii* | Dick's damselfish |

## Preprocessing and augmentation

Training images, via `ImageDataGenerator`:

- Rescale `1/255`
- Rotation up to 45°
- Width and height shift of 0.15
- Horizontal flip
- Zoom range 0.5

Validation images are only rescaled. Batch size is 24. Class mode is `sparse` (integer labels).

The notebook plots five random augmentations of one training image, and the first validation image (shown five times, because the validation generator does not augment):

![Five augmented views of one training image](images/augmented-training-samples.png)

![A validation image from the notebook](images/validation-sample.png)

## Architecture

```mermaid
flowchart TD
  A["Input photo<br/>299×299×3, scaled 0–1"] --> B["Inception-ResNet-v2 feature vector<br/>TensorFlow Hub, ImageNet weights<br/>frozen, 54,336,736 parameters"]
  B --> C["Dense 512, ReLU<br/>786,944 parameters"]
  C --> D["Dense 12, logits<br/>6,156 parameters"]
```

`model.summary()` from the notebook:

| Layer | Output shape | Parameters |
| --- | --- | ---: |
| `keras_layer` (Inception-ResNet-v2 feature vector) | (None, 1536) | 54,336,736 |
| `dense` (ReLU) | (None, 512) | 786,944 |
| `dense_1` (logits) | (None, 12) | 6,156 |
| **Total** | | **55,129,836** |
| Trainable | | 793,100 |
| Non-trainable | | 54,336,736 |

The backbone is frozen (`feature_extractor.trainable = False`), so only the classification head is trained.

## Training setup

Recorded in the notebook:

- **Framework:** TensorFlow 2.1.0, TensorFlow Hub 0.7.0, Python 3.7.7, Keras `Sequential` API
- **Hardware:** one GPU available in that session
- **Optimizer:** Adam (learning rate not set in the notebook, so the library default was used)
- **Loss:** `SparseCategoricalCrossentropy(from_logits=True)`
- **Metric:** accuracy
- **Epochs:** 100
- **Batch size:** 24
- **Export:** `tf.saved_model.save` to `exp_saved_model`

The saved model itself is not in the GitHub repository.

## Results

The `model.fit` cell has no saved epoch logs, so exact final accuracy and loss figures are not recorded as text. The training plot from that run is saved in the notebook and is shown below.

Over 100 epochs, training and validation accuracy both rise and then flatten. Training accuracy finishes above validation accuracy, in the high 0.90s on the plot, and validation accuracy sits a little lower, in the low-to-mid 0.90s, with more fluctuation. Training loss keeps falling; validation loss falls too, but stays higher and noisier. That gap is a sign the head was starting to fit the training set more closely than the held-out images.

There is no confusion matrix, no per-class precision or recall, and no separate test set in the notebook.

![Training and validation accuracy and loss over 100 epochs](images/training-and-validation-curves.png)

## How to run it

This is a 2020 notebook. It expects a Python 3.7 environment with TensorFlow 2.1 and TensorFlow Hub, as originally used in Anaconda, plus the other imports in the first cells (`matplotlib`, and so on).

1. Clone [mattharmer/Fish-Identifier-Model](https://github.com/mattharmer/Fish-Identifier-Model) (default branch `master`).
2. Open [`pAIrate_gpu_12.1.ipynb`](https://github.com/mattharmer/Fish-Identifier-Model/blob/master/pAIrate_gpu_12.1.ipynb) in Jupyter or another notebook viewer.
3. Run the cells in order. The data cell downloads `fish_filtered_12.1.zip` from `https://mattharmer.me/fish_filtered_12.1.zip`.

Two caveats: there is no `requirements.txt` in the source repository, and the dataset is not stored in GitHub. A later audit of mattharmer.me returned an error, so that download may no longer work. If the zip is not reachable, the notebook will stop at the data cell. The trained `exp_saved_model` folder was never committed, so a saved model is only produced if you train it again.

## What I would improve next

If I picked this up again, I would:

- Keep a proper held-out test set, and shuffle the train/validation split instead of taking glob order
- Record exact metrics, a confusion matrix, and per-class results, not only a plot
- Add dropout or light regularisation, and try unfreezing the later backbone layers, to close the gap between training and validation
- Fix the class-folder typo, pin the environment in a `requirements.txt`, and keep the training plot and a few sample images in the repository
- Export a TensorFlow Lite model so it could run on a device, in the same spirit as the on-device detection in [MAFIL](https://github.com/mattharmer/mafil)

## What this shows

- TensorFlow and Keras, including transfer learning with a convolutional network (Inception-ResNet-v2) rather than only a toy dense model
- Practical data work: a 12-class fish image dataset I collected myself (fish_filtered_12.1), an 80/20 split, resizing, augmentation and a training loop on a GPU
- Python, Jupyter, and saving a TensorFlow SavedModel
- An honest 2020 learning snapshot: the architecture and the training setup are in the notebook, the exact final scores were not written out as numbers, and the project was not taken to a production app
