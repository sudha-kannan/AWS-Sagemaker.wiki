
**Integrating your own ML model in AWS**

1. Getting started
2. Requirements
3. Third party requirements (optional)
4. Integration
5. Training
6. Deploying
7. Testing/Evaluating
8. Errors and decoding
  
**1. Getting started:**
 
Things that you need to know:
i) Jupyter lab availability in sagemaker: You can make use of the jupyter notebook to run your python scripts/programs in sagemaker.
ii) To make use of this feature, you need to choose the instance type that is required to run the notebook. There are multiple sagemaker instances available for use along with the pricing which you can find via this link: https://aws.amazon.com/sagemaker/pricing/. The default I use is the 'ml.t2.medium'. Pick your region and accordingly the options and pricing will be listed. In our case the region is Europe (Frankfurt) or eu-central-1.
iii) Once the instance is chosen, the next step is to create the instance. Click on the 'Create Notebook instance' button in your AWS page. Fill in the details regarding name of the notebook, type of the notebook instance and further. Once, it's created you can now use the notebook in the jupyterlab setup.
iv) Now, you can either upload a notebook or create one of your own in the jupyter lab.
 
**2. Requirements:**
There are no particular requirements for creating or setting up the notebook instances and for the sagemaker integration.
3. Third party requirements (optional):
Depends on what third party you would want to involve again. E.g., there is also an option to integrate with federated learning 
 
**4. Integration:**
Once, you have created the notebook you need to define certain steps before hand to make the training, deployment of your model easier. There are two routes you can take to integrate your model with AWS:
i) Upload your pre-trained model and deploy it
ii) Train your model in Amazon sagemker
  
**5. Training:**
For training depending on your choice of approach do the following:
i)	When you already have a pre-trained model ready for deployment then, you need not worry about training your ML model in sagemaker again. Upload your ML model in the extension (…) in the s3 bucket of AWS. This stored model can later be used for deployment.
ii)	                  
iii)	When you have developed a script for creating an ML model in sagemaker then you need to train your model also in sagemaker. For this you need training data, test data uploaded in the s3 bucket and depending on the type of ML model you need to fit (train) the model with the data stored in s3.   

**6. Deploying:**
This is the very important step of the entire integration process. You might run into several errors and what not! Before you begin to deploy your fitted ML model check for several things such as the instance on which you would want your model to run/ be deployed. AWS offers many instances for running this with different sizes. It ranges from medium to large. You can also run your model on ‘local’ instance. The difference between running your ML model on local instance versus other instances from sagemker is the place where the image your model is stored. So, to begin with this we need to understand that when we want to deploy the ML model an image of the model is created by sagemaker and that image is run in the instance and this image gets deployed and then used in the application.
The following steps might help in deploying the image properly:
1.	After the model is fit, use the function create_model() for deployment
2.	Once the model is created now is the time to deploy
3.	Choose the type of serializer check this for more info: https://sagemaker.readthedocs.io/en/stable/api/inference/serializers.html
4.	Choose an endpoint which is basically the name used for calling your deployed model and instance_count is 1 since we use only one instance.

**7. Prediction:**
After the model is deployed, we can test the model by performing the prediction. 
Scripts details for training and deploying:
There are 3 important functions that are mandatory for the training and deploying the model:
1. input_fn
2. model_fn
3. predict_fn

Input_fn: 
The input_fn function is the first function that is called when invoking the script during deployment. This function is responsible for providing the input data required for the deployment process such as the input data that is provided by the user. The type of the data is also provided as the parameter along with the input data.

Model_fn:
This function is invoked following the input_fn, here we have the function that is responsible for returning the ML model that we are using in deployment.  The model is returned when loaded using the load function.
Predict_fn:
This is the final function that is called out of the three. The predict_fn is responsible for providing the values predicted by our ML model once deployed. The predict_fn basically does the evaluation part and returns the predicted value as output when we use Predictor in our jupyter notebook.

**8. Errors and Decoding:**
During this entire process of integrating my ML model into AWS I encountered a lot of errors that were pretty hard to get around since there are not many answers available out there. 
Tips to get around some of the common errors
1.	Always look into the cloud watch logs: trust me most of the errors can be solved if you go through the log properly.
2.	Always check for the dependencies and also the version compatibility of the packages that you use/install.
3.	Make sure you have data type of the input is in the right format as specified by you in the script/notebook. E.g., when you specify JSON make sure your input is also in JSON.
4.	Sometimes you might also face kernel incompatibility. That is the kernel you are using in the juypter notebook. E.g., conda_pytorch_p38, conday_python3
5.	Make sure that when you specify the script path during the fit() process in source_dir parameter that is the script is in the home location, I.e., it always starts with ‘/home/ec2-user/SageMaker/........’  


