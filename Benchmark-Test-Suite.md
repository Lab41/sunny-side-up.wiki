This project aims to compare the effectiveness of several Deep Learning architectures for sentiment classification.

| Frameworks | Datasets | Data Models | Architectures | Optimizers | Fixed Parameters | Optional Enhancements
| ---------- | -------- | ----------- | ------------- | ---------- | ---------------- | -------- |
| **Keras**| **IMDB**| One-hot Words| **LSTM**| **RMSProp**| Epochs=10| Autoencoder pre-training
| **Neon**| **Amazon**| **Embedded Words**| **CNN-generic**| **ADAM**| Batch Size=128	
| Theano| **Sentiment140**| **One-hot Chars**| **CNN-crepe**||  Training Size=20,000	
| | Sina Weibo| | | |  				Test Size=5,000	
| | Lab41140 | | | 