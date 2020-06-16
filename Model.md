We used deep learning to build a predictor model for the paintings. This model has two main components: an autoencoder and a prediction algorithm. We will present them separately.

## Autoencoder

We used the pytorch library to implement a convolutional autoencoder. This architecture has two parts: an encoder and a decoder. The encoder uses subsampling to generate an embedding vector for an image. The decoder uses upsampling to try to recreate the original image from the embedding vector.

The encoder is built from 6 convolutional layers with kernel dimensions (size x out-channels): 3x16, 3x32, 3x64, 3x128, 3x256, 3x512. The decoder is built symmetrically using the same dimensions, in reverse order, for 6 inverse convolutional layers. We used inplace ReLU activation for every layer.

![Untitled Diagram(2)](https://user-images.githubusercontent.com/25281979/84833422-f185f780-b037-11ea-98aa-bcf164a05b84.png)

We split the dataset into training and validation sets. Normalization was applied on each image by resizing and cropping to 256x256 pixels and applying standardization technique on intensity values.

The dataset we used is the Best Artworks of All Time Dataset available online. We used Mean Squared Error for the loss function to determine the difference from the original image to the decoded one. For training we used Adam optimizer with learning rate = 1e-2 and weight decay = 1e-4; mini-batches of size 16. The total numbers of epochs was set to 12k, we selected the model which performed best on the validation set.

## Predictor

For prediction, for each painting in the database, the embedding vector is computed, L2-normalized and stored in a KD-Tree. The KD-Trees are based on Spotify's Annoy implementation. For a photo of a painting submitted by the user, we employ the next strategy: normalize the image, compute embedding vector, find top n closest images from the database using the KD-Tree.

For prediction accuracy we used a backup encoder based on the pretrained version of AlexNet. The embedding is computed by taking the values from the penultimate fully-connected layer of AlexNet, the intuition being that this layer better encapsulates general features of images, rather than task specific ones.

Also for better precision we retrain our own model when gathering more paintings from the museums. The training is done in background and the new model is hot-reloaded into the app with virtually no downtime.

The final prediction is made by merging the predictions from our model and the predictions from AlexNet.

# Bibliography
* Deep Clustering with Convolutional Autoencoders (https://www.researchgate.net/publication/320658590_Deep_Clustering_with_Convolutional_Autoencoders)
* Best Artworks of All Time (https://www.kaggle.com/ikarus777/best-artworks-of-all-time)
* ImageNet classification with deep convolutional neural networks (https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf)
* Spotify's Annoy (https://github.com/spotify/annoy)
