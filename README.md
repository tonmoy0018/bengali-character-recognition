# Bengali Character Recognition

A vision transformer that recognises 119 Bengali compound characters.

The model is a ViT-Base/16 pretrained on ImageNet and fine-tuned on the RAS compound character dataset, with 6,318 training, 702 validation and 816 test images.

## Results

The best validation accuracy was 99.7%, at epoch 4. The saved run stops after 9 of 30 planned epochs, and the model has not been scored on the test set yet.

## Run it

Open `bengali_vit.ipynb` in Google Colab with a GPU and upload the dataset as `archive.zip`. The dataset is not included here.
