🎬 IMDB Sentiment Analysis with SimpleRNN
This project implements a Sentiment Analysis model using a Simple Recurrent Neural Network (SimpleRNN). It classifies movie reviews from the IMDB dataset into two categories: Positive or Negative.

📌 Project Overview
The goal of this project is to process natural language text sequences and predict sentiment. By using a Recurrent Neural Network, the model can maintain a "memory" of previous words in a review to better understand context.

Dataset: 50,000 movie reviews from IMDB.

Vocabulary Size: Limited to the top 1,000 most frequent words.

Input Length: Each review is padded or truncated to exactly 200 words.

🏗️ Model Architecture
The model is built using the Keras Sequential API with the following structure:

Embedding Layer: Turns integer-encoded words into dense vectors of size 128.

SimpleRNN Layer: 128 units with tanh activation to process sequential data.

Dense Layer: A single output neuron with sigmoid activation to produce a probability score.

🛠️ Key Components
Early Stopping: The model monitors val_loss during training. If the performance doesn't improve for 5 consecutive epochs, training stops automatically to prevent overfitting.

Data Splitting: The dataset is manually shuffled and split (80% Training, 20% Testing) to ensure a robust evaluation.

Visualization: Integrated Matplotlib scripts generate plots for accuracy and loss to verify model convergence.

🚀 How to Run
Install Dependencies:

Bash

pip install numpy tensorflow matplotlib
Train the Model: Simply run the Python script. It will download the dataset, train the model, and save it as simple_rnn_imdb.h5.

Inference: The script includes a prediction block at the end to test the model on a single sample review.

📊 Results
The model's performance is evaluated on a dedicated test set. Typical results for this architecture include:

Test Accuracy: Displays the percentage of reviews correctly classified.

Training Plots: Visualizes the gap between training and validation metrics to detect potential overfitting.

Future Improvements
Upgrade to LSTM/GRU: To better handle long-term dependencies in text and reduce the "vanishing gradient" problem common in SimpleRNN.

Pre-trained Embeddings: Use Word2Vec or GloVe to improve word representation.

Transformers: Implement a Self-Attention mechanism for state-of-the-art performance.