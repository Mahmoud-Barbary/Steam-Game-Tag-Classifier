# Steam Game Tag Classifier using GMM and Neural Networks

This repository contains the project files for "Training Machine Learning Models to Predict the Steam Tags of Video Games," completed for the Applied Machine Learning course. The project explores and compares two distinct machine learning architectures—a Gaussian Mixture Model (GMM) and a multi-layer feed-forward Neural Network—for a complex multi-label classification task.

The goal was to predict a game's descriptive tags (e.g., "Action," "RPG," "Indie") based on the text from its title and store-page description.

---

### **Project Structure**

All project files are organized into the following directories:

-   **/code:** Contains the Jupyter Notebooks for each model.
    -   `videogame_genre_classifier_GMM.ipynb`
    -   `videogame_genre_classifier_NN.ipynb`
-   **/docs:** Includes the project proposal and the final report.
    -   `AML Final Project Proposal.pdf`
    -   `Final Report-2-1.pdf`
-   **/presentation:** Contains the poster used for the project presentation.
    -   `template_48x36.pptx`

---

### **Methodology**

1.  **Dataset:** The project uses the "Steam Games Dataset" from Kaggle, which contains information on over 97,000 games. After filtering for games with the necessary tags and descriptions, our working dataset consisted of 73,394 unique games.

2.  **Feature Engineering:** Game titles and descriptions were converted into numerical embeddings using the `all-MiniLM-L6-v2` sentence transformer model, a smaller and faster variant of Google's BERT.

3.  **Modeling:** We implemented two different models to tackle this multi-label classification problem:
    * **Gaussian Mixture Model (GMM):** A probabilistic clustering model where clusters were assigned tags based on the highest TF-IDF scores of the games within them.
    * **Neural Network (NN):** A multi-layer feed-forward neural network designed to learn the non-linear relationships between the text embeddings and the game tags.

---

### **Results**

The performance of the two models was compared using top-1 and top-3 accuracy metrics. The Neural Network significantly outperformed the GMM baseline.

| Model | Top-1 Accuracy | Top-3 Accuracy |
| :--- | :---: | :---: |
| **Neural Network** | **48.23%** | **75.14%** |
| **GMM** | 35.66% | 62.17% |

The NN model, while more accurate, showed a tendency to overpredict very common tags (like "Action" or "Singleplayer") and was less effective at predicting uncommon ones.

---

### **Conclusion**

This project successfully demonstrates that a Neural Network can achieve moderate success in a highly complex multi-label classification task for video game tags. The task's primary difficulty lies in the sheer number of unique tags and the broad range of attributes they describe (gameplay, theme, perspective, etc.).

For future work, the project's scope could be narrowed to focus on a specific subset of tags, or more complex models could be employed to better handle the data's complexity.

---

### **Team Members**
* Mahmoud Ahmed
* Charlie Chen
* Luc Forsans
