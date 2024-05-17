# INTRODUCTION

Skin diseases are a major global health concern that impact millions of people globally and require prompt and precise diagnosis in order to effectively treat. However, the traditional methods of diagnosis, which depend on dermatologists' subjective visual evaluation, frequently result in contradictions and perhaps incorrect diagnoses. A rising number of people are interested in using cutting-edge technology, especially deep learning, to transform the field of dermatological diagnosis in response to these difficulties.

This project uses deep learning to automatically diagnose skin diseases, offering a innovative solution to the problems with conventional diagnostic techniques. Through the use of advanced convolutional neural networks (CNNs) and a variety of datasets, our project seeks to create a reliable system that can recognize a broad range of dermatological disorders from images.

Here, we highlight the pressing need for better dermatological diagnosis methods, highlighting the drawbacks of current approaches and the promise of deep learning to get past these challenges. Our goal is to improve patient care and healthcare delivery by advancing the efficiency and accuracy of dermatology diagnostics through this project.

# BACKGROUND AND MOTIVATION
Our project's motivation is to create a deep learning-based system that can correctly identify various skin diseases from images. Through the use of large-scale datasets and advanced CNN architectures, the system aims to increase dermatology diagnosis efficiency and accuracy. Through this project, we aim to build upon the existing literature and contribute to the advancement of automated skin disease diagnosis using deep learning methods. This project seeks to achieve the following objectives:

* Develop a robust deep-learning model capable of accurately identifying skin diseases from images.
* Explore and optimize state-of-the-art CNN architectures such as ResNet, VGG, Inception, and DenseNet to tailor them specifically for the task of skin disease classification, considering factors such as model complexity and computational efficiency.
* Gather a diverse dataset of high-quality skin images sourced from medical databases, ensuring representation of different skin conditions and demographics to enhance model generalization.
* Implement preprocessing techniques such as image augmentation and normalization to enhance the robustness and resilience of the deep learning model against variations in input data.
* Evaluate the performance of the developed model using rigorous metrics including accuracy, precision, recall, and F1 score.
* Develop a user-friendly interface for seamless interaction with the automated skin disease detection system, facilitating rapid analysis and diagnosis by healthcare professionals.


# LITERATURE REVIEW
The literature surrounding automated skin disease detection using deep learning methods underscores the transformative potential of this technology in dermatological diagnosis. Numerous studies have highlighted the limitations of traditional diagnostic approaches, which often rely on subjective visual assessment by dermatologists, leading to variability and potential diagnostic errors. Esteva et al. (2017) demonstrated the dermatologist-level classification of skin cancer using deep neural networks, showcasing the efficacy of deep learning models in accurately identifying malignant lesions from images. Similarly, Haenssle et al. (2018) compared the diagnostic performance of a deep learning CNN with that of dermatologists in melanoma recognition, revealing the competitive accuracy of the deep learning model against human experts. Moreover, Rajpurkar et al. (2017) showcased the potential of deep learning in chest radiograph diagnosis, indicating the broader applicability of these methods in medical image analysis. The ImageNet large-scale visual recognition challenge (Russakovsky et al., 2015) provided a foundational benchmark for deep learning research, fostering the development of advanced CNN architectures. In the specific domain of dermatology, Chollet (2017) introduced the Xception architecture, demonstrating the efficacy of depthwise separable convolutions in deep learning models. Additionally, Sandler et al. (2018) proposed MobileNetV2, which further optimized model efficiency and performance for resource-constrained environments. The utilization of deep learning frameworks such as TensorFlow (Abadi et al., 2016) and PyTorch (Paszke et al., 2017) has facilitated the development and deployment of skin disease detection models. OpenCV (Bradski, 2000) has been instrumental in image preprocessing and augmentation, enhancing the robustness of deep learning models. Furthermore, studies by Litjens et al. (2017) and Razzak et al. (2018) have provided comprehensive surveys on deep learning in medical image analysis, highlighting the rapid advancements and prospects in this field. The transformative impact of deep learning in automating skin disease detection, offering improved diagnostic accuracy and efficiency in dermatology. 

# APPLICATION OF PROJECT
The application of our project spans various contexts, offering innovative solutions to dermatological care challenges. Firstly, it facilitates remote consultation and diagnosis through telemedicine platforms, particularly benefiting underserved areas lacking access to dermatological specialists. Additionally, the development of user-friendly mobile applications enables convenient skin disease detection for individuals on the go, enhancing accessibility to healthcare services. Moreover, the system can be deployed in community health screenings and outreach programs, providing accessible dermatological assessments to vulnerable populations. It also serves as a valuable educational tool for medical students and the general public, fostering awareness and understanding of dermatological health. Furthermore, the project supports epidemiological studies and informs public health policies through the analysis of large-scale datasets. In occupational settings, it aids in monitoring and managing occupational dermatoses, contributing to workplace health and safety. Lastly, through these diverse applications, the project advances dermatological care and public health well-being.


# TOOLS & RESOURCES
For this deep learning project, we will use various kinds of tools and resources such as:
### Python: we will be utilizing Python programming language for DL model development, data preprocessing, and evaluation.
### TensorFlow or PyTorch: This deep learning framework will be used by us for implementing CNN architectures, training, and fine-tuning models.
### Keras: We will be utilizing Keras, an open-source DL library, for building and prototyping CNN architectures with ease and flexibility.
### OpenCV: We will be employing the OpenCV library for image preprocessing tasks such as resizing, normalization, and augmentation.
### Jupyter Notebook: We will use this offline platform for deep learning model training.
### Google COLAB: This will be used to train the model online using the free resources of Google.
### Dataset: This one is the most important resource for this project. We will try to collect proper and good-quality image Datasets of skin diseases for this project. 

# PROJECT DATASET
We gathered a large diverse dataset consisting a variety of skin disease images for our deep learning project that uses skin disease diagnosis. The following are the characteristics of our dataset for skin diseases:
1. Dataset quality: We gathered a dataset of skin disease images with labelling that is collected from Kaggle.com
2. ISIC (International Skin Imaging Collaboration) Archive: A large collection of dermoscopic images annotated with detailed metadata and diagnosis labels. It is widely used for research in melanoma detection and other skin conditions.
3. Dataset size: The collected dataset was a 10GB file of total 27,331 different skin disease images.
4. Number of classes and size: The dataset consists of 8 classes or categorical data. Each class refers to a categorical information about a particular skin disease. The 8 classes of the dataset are followings:
* Actinic keratosis (Total images: 867; Class Size: 390 MB)
* Basal cell carcinoma (Total images: 3323; Class Size: 1.55 GB)
* Benign keratosis (Total images: 2624; Class Size: 973 MB)
* Dermatofibroma (Total images: 256; Class Size: 92 MB)
* Melanocytic nevus (Total images: 12875; Class Size: 4.09 GB)
* Melanoma (Total images: 4522; Class Size: 1.84 GB)
* Squamous cell carcinoma (Total images: 628; Class Size: 265 MB)
* Vascular lesion (Total images: 253; Class Size: 95.1 MB)
5. Image quality: High-resolution images with clear details are crucial for accurate analysis. Poor-quality images can lead to misdiagnosis and reduce the effectiveness of the model. The dimensions of the dataset’s skin disease images are 1024 x 680.
6. Balance: It is balanced dataset with an equal or proportionate representation of various skin conditions helps in preventing bias towards more prevalent conditions.


# SCHEMATIC DIAGRAM

![image](https://github.com/Mir-Fahad-Abdullah/EpidermVision/assets/154448101/2f0ff157-0152-4389-81cb-d07481240540)


# Model Architecture Diagram

![download](https://github.com/Mir-Fahad-Abdullah/EpidermVision/assets/154448101/1eccd565-0034-4e19-8e88-f9836824e299)


# Model evaluation 


![image](https://github.com/Mir-Fahad-Abdullah/EpidermVision/assets/154448101/672ed99c-662c-4d3b-8c29-6130b812c1a3)

# PROCESS OF WORK
1. Data Collection:
We will gather a diverse dataset of skin images for this project from reputable and trusted sources.
2. Data Preprocessing:
After dataset collection is done, we will resize, normalize, and augment images for model training. Also, we will split the dataset into training, validation, and test sets.
3. Model Development:
After doing data preprocessing, we will select and implement suitable CNN architectures using TensorFlow or PyTorch. Also, optimize model parameters for skin disease classification.
4. Model Training:
We will then train the model using Google COLAB and Jupyter Notebook. We will monitor training progress and adjust hyperparameters to prevent overfitting.
5. Testing and Validation:
We will conduct rigorous testing using unseen data. Address any identified issues to ensure reliability and effectiveness.
6. Model Evaluation:
We will Evaluate model performance using accuracy, precision, recall, and F1 score. Analyze predictions and error patterns for improvement.
7. Documentation:
Finally, we will be doing documentation for this whole project explaining its: dataset, data-preprocessing, model, training, testing, evaluation, performance, etc.  


# CONCLUSION

In conclusion, our suggested deep learning-based automated skin disease detection project provides a useful and significant way to enhance dermatological diagnosis. Through the use of advance tools and techniques like convolutional neural networks (CNNs), we hope to make the process of correctly diagnosing different skin problems more efficient. Accessibility and ease of use are guaranteed for both patients and healthcare professionals thanks to the user-friendly interface and interaction with current healthcare systems. We hope to improve the efficacy and efficiency of dermatological care by addressing the shortcomings of conventional diagnostic techniques.
To sum up, our project offers a real chance to improve dermatology, which will ultimately lead to better patient outcomes and higher-quality healthcare delivery.






