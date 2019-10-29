 ### **Approach:**

In this sentiment Analysis part, User gives data to the chatbot, then chatbot saves data to a database which is then retrieved to model either data is in audio/text format. The model predicts the user data into 3 emotions like Positive, Negative and Neutral and results are sent back to the dashboard which is created to show the trends of all the users.

### **Introduction:**
  The dataset used for audio emotion detection is the RAVDESS dataset, here are the following details.



![](https://user-images.githubusercontent.com/15259752/67731660-faea2300-f9c6-11e9-9cfb-0823574026fc.png)

>This is the distribution of data.

<img width="1037" alt="Screen Shot 2019-10-28 at 9 16 02 PM" src="https://user-images.githubusercontent.com/15259752/67732161-7bf5ea00-f9c8-11e9-81c5-60b90ff3aa69.png">

Here for learning the dataset, First audio files are converted into spectrograms images(which is a visualizing the change of a nonstationary signal’s frequency content over time. And then converted images split into train, test, Val and applied VGG16 model, which is a pre-trained model to extract features and then created a neural network model for classification.
 
<img width="1037" alt="Screen Shot 2019-10-28 at 9 16 28 PM" src="https://user-images.githubusercontent.com/15259752/67732169-7f897100-f9c8-11e9-83e2-c35574f4b04c.png">

Here, this model which gives a test accuracy of around 76% with basic pre-processing of audio data.

![](https://user-images.githubusercontent.com/15259752/67731663-fd4c7d00-f9c6-11e9-89eb-5d46324b1509.png)

This is one of the test sample predction for the trained model.

<img width="1037" alt="Screen Shot 2019-10-28 at 9 17 41 PM" src="https://user-images.githubusercontent.com/15259752/67732176-82846180-f9c8-11e9-9c17-eddee7ff5d04.png">

Finally, This is another pre-preocessing technique for data-augmentation, which is masing the spectrogram image by either time masking or frequency masking.

<img width="1037" alt="Screen Shot 2019-10-28 at 9 17 55 PM" src="https://user-images.githubusercontent.com/15259752/67732182-84e6bb80-f9c8-11e9-8728-7f4cfc8e5b3a.png">

