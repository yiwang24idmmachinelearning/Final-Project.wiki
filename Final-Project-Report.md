The project at hand explores the recognition of American Sign Language (ASL) gestures using deep learning techniques. This topic intrigued me due to the potential real-world impact, especially for individuals who rely on sign language as their primary mode of communication. The application of computer vision in sign language recognition has the potential to bridge communication gaps, enabling smoother interactions between the deaf and hearing communities. I was particularly interested in this project because of the opportunity to apply deep learning models to an image classification problem, leveraging modern neural networks like ResNet18 to recognize gestures. In this report, I will discuss the data, the models I experimented with, and the insights derived from my findings.

# Dataset

The dataset used in this project consists of images representing various sign language gestures. The images are labeled according to the sign language they represent, with categories such as "hello," "family," "please," "thank you," and others. Each image file follows a consistent naming pattern, where the sign gesture is followed by an identifier (e.g., "family-00.jpg"). The dataset was split into training and testing sets to evaluate the model's performance on unseen data.
I initially planned to experiment with different machine learning techniques for the classification of sign language gestures. My first approach was to try traditional machine learning models using the scikit-learn library, such as Support Vector Machines (SVM) and Random Forest. However, after finding the low accuracy of the train results, and learning models for image classification tasks, I shifted towards using a deep learning-based approach with PyTorch.

The deep learning model selected for the task was ResNet18, a convolutional neural network (CNN) pre-trained on ImageNet. ResNet18 was chosen because of its ability to handle complex image recognition tasks effectively. The final fully connected layer of ResNet18 was modified to match the number of sign language categories in the dataset. I also incorporated data augmentation techniques (e.g., random horizontal flips, color jitter) to improve model robustness and help it generalize better to unseen images. Additionally, dropout layers were added to mitigate overfitting, and L2 regularization (through weight decay) was used in the optimizer to reduce model complexity and prevent overfitting.

# Documentation of Results

### Training and Evaluation
The model was trained for 20 epochs using the Adam optimizer and a learning rate of 0.001. The training and testing loss, along with the accuracy, were monitored during the training process. Initially, the model showed signs of underfitting with an accuracy of around 50%, indicating that the model was not generalizing well to the test data. In subsequent experiments, I tried adjusting the model by introducing dropout layers and using weight decay in the optimizer. The goal was to improve generalization and reduce overfitting, but the results remained relatively low in accuracy.

A key observation was the high training loss (around 2.0-2.25) during most epochs, which indicated that the model was not learning efficiently. This could be due to several factors, such as the dataset size, class imbalance, or insufficient fine-tuning of hyperparameters. The inclusion of data augmentation helped to some extent by providing more variability in the training data, but more advanced techniques like learning rate scheduling and model ensembling could further improve performance.

# Visualizing Results
To better understand the model's performance, I plotted the confusion matrix to visualize where the model was making incorrect predictions. The matrix revealed certain categories, like "hello" and "thank you," where the model performed reasonably well, but others, like "family" and "loveyou," were often misclassified. These misclassifications are likely due to the similarities between some gestures or insufficient representation of those gestures in the dataset.

Here’s a sample of the confusion matrix from the model:
![WechatIMG974](https://github.com/user-attachments/assets/8fb684ed-4f31-4e17-8f88-09374dff4200)

This matrix helped identify the areas where the model was strong and where it needed further improvement. The misclassifications seemed to occur more frequently between gestures with similar hand shapes, indicating a need for more diverse training samples for certain classes.

# Model Improvements and Limitations
After experimenting with multiple configurations, I realized that the model’s performance might be improved by addressing several issues:

Class Imbalance:Some gestures were underrepresented in the dataset, which could have affected the model’s ability to learn from those classes. Balancing the dataset or using techniques like oversampling/undersampling could improve results.

Hyperparameter Tuning: Further tuning of hyperparameters, including learning rate, batch size, and the number of epochs, could help to optimize the model’s learning rate and convergence.

Model Architecture: Using a deeper ResNet model (e.g., ResNet50) or combining multiple models in an ensemble could lead to better performance.

Transfer Learning: Fine-tuning the entire ResNet model, not just the final layers, might help improve feature extraction and generalization.