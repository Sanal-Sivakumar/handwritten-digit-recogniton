1. Introduction
For this project, I built a system to recognize handwritten digits from 0 to 9. The main goal was to train a computer to look at an image of a handwritten number and tell me what digit it is.
2. My Setup (Where I Did It)
Here are the main tools (Python libraries) I used:
•	NumPy: For handling numbers and arrays.
•	Matplotlib: To show graphs and images.
•	OpenCV (cv2): This was key for working with images – loading them, making them black and white, resizing, and even "wiggling" them a bit for training.
•	Scikit-learn: This is where all the machine learning magic happened. It helped me split my data, prepare it, train my model, and check how good it was.
3. The Digit Data
I started with a collection of handwritten digit images. These images were in a .zip file. First, I had to get them from my Google Drive and then "unzip" them into a folder structure where each digit (0, 1, 2, etc.) had its own separate folder of images.
4. How I Built It (My Process)
Here’s a step-by-step look at how I put everything together:
4.1. Getting Images Ready
1.	Loading: I wrote code to go through all the digit folders and load each image.
2.	Making them Consistent: Every image needed to look the same before the computer could learn from it. So, I did a few things:
o	Grayscale: I turned all colored images into shades of gray.
o	Black and White (Thresholding): Then, I made them completely black and white using a technique called Otsu's thresholding. This makes the digit itself white and the background black, which helps the computer focus on the digit.
o	Resizing: All images were resized to a small, consistent size of 28x28 pixels. This makes sure all inputs to the model are uniform.
4.2. Making More Data (Augmentation)
To make my model smarter and better at recognizing different writing styles, I "augmented" my data. This means I created slightly altered versions of my existing images:
•	Rotation: I rotated each image slightly (by -8 and +8 degrees).
•	Shifting: I also shifted them a tiny bit up, down, left, and right (by -2 and +2 pixels).
This way, the model saw many variations of each digit, helping it learn to recognize them no matter how they're slightly turned or placed.
4.3. Preparing Data for Training
1.	Flattening: After all the images were processed, I "flattened" each 28x28 image into a single long list of 784 numbers. This is the format my chosen model needed.
2.	Splitting: I split my entire dataset into two parts: a "training" set (70% of the data) that the model learned from, and a "testing" set (30%) that I kept separate to check how well the model performed on new data it had never seen. I made sure each digit was represented fairly in both sets.
3.	Scaling: I scaled all the numbers in my images. This helps the machine learning model work better and faster by putting all the feature values in a similar range.
4.	Simplifying Data (PCA): My images, even flattened, had 784 "features" (pixels). That's a lot! I used something called Principal Component Analysis (PCA) to reduce the number of features while keeping most of the important information. I told PCA to keep enough detail to explain 90% of the variations in the images, which really helped simplify things.
4.4. The Brain of the System (My Model)
1.	Choosing a Model (SVM): I decided to use a Support Vector Machine (SVM) classifier, specifically one with an RBF kernel. SVMs are well-known for being good at classifying data, especially when the decision boundaries are complex.
2.	Fine-Tuning (GridSearchCV): Just picking an SVM isn't enough; it has some settings (called hyperparameters) that need to be just right. I used a technique called GridSearchCV to automatically try out different combinations of these settings (like C and gamma) and find the ones that made my SVM perform best. This way, I didn't have to guess.
5. What I Found (Results)
After training my model, I checked how well it did using the test data it hadn't seen before.
1.	Confusion Matrix: This table shows exactly where my model made mistakes. The numbers on the diagonal show correct predictions, and off-diagonal numbers show errors.
CM:

[[203   2   1   1   3  17   3   2   0   1]
 [  2  87   4   2   3  19   1   6   2   4]
 [  5   2 129   4   5  12   2   5   6   0]
 [  4   0   5 106   3  30   1   2  10   1]
 [  3   2   7   4 109  13  13   7   5   5]
 [  0   0   4   9   0 144  10   3   7   3]
 [  7   2   1   0   4  18 145   0   8   2]
 [  0   5   3   0   6  20   1 162   3   4]
 [  4   0   3   6   2  45  11   6 118   7]
 [  8   2   0   3   7  11   3  15   6 132]]
Scores for Each Digit: I also looked at specific scores (Recall, Precision, F1-Score) for each digit. These tell me how good the model was at finding all instances of a digit (Recall) and how often its prediction was correct (Precision).
D        | Recall          | Prec       | F1        
--------------------------------------------------
0        | 0.8712          | 0.8602     | 0.8657    
1        | 0.6692          | 0.8529     | 0.7500    
2        | 0.7588          | 0.8217     | 0.7890    
3        | 0.6543          | 0.7852     | 0.7138    
4        | 0.6488          | 0.7676     | 0.7032    
5        | 0.8000          | 0.4377     | 0.5658    
6        | 0.7754          | 0.7632     | 0.7692    
7        | 0.7941          | 0.7788     | 0.7864    
8        | 0.5842          | 0.7152     | 0.6431    
9        | 0.7059          | 0.8302     | 0.7630    
Overall Acc: 0.7323
