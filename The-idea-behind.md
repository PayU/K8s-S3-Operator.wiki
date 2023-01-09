### The idea behind
The idea behind K8s-S3-Operator is to enable Kubernetes users to describe the desired state of s3 AWS resources using the Kubernetes API and configuration language and in more general, give the ability to users to deploy app, create s3  AWS resource that connected to the app and all the things behind  
with only `kubectl apply -f config.yaml` .

### Before the operator
* Creating the S3 Bucket via the AWS web console
* Creating iam role via the AWS web console
* Creating bucket policy via the AWS web console
* Creating service account with the annotation of the iam-role via k8s api server
* Add the service account to the auth server( or different way for authentication the service account)
*  Deploy app via k8s api server
In total many steps that done handily or as code.

### After the operator
All the things above is done by the operator.  
The only thing need to be done is to apply the configuration yaml file to the k8s api server.

### How it works
![image](https://user-images.githubusercontent.com/63297412/211285788-f3bddc1c-d1e5-4f31-8ac6-d46b61835331.png) 

The user use kubectl apply, passing a yaml file that describes a Kubernetes custom resource describing the S3Bucket resource. kubectl apply passes this file to the Kubernetes API server running in the Kubernetes cluster.

The Kubernetes API server receives the file describing the S3Bucket resource and determines if the user has permissions to create S3Bucket resource.

If the user is authorized and the S3Bucket resource is valid, the Kubernetes API server writes S3Bucket resource to its etcd data store and then responds back to the user that the S3Bucket resource has been created.

At this point, the s3Operator, which is running on a Kubernetes worker node within the context of a normal Kubernetes Pod, is notified (5) that a new S3Bucket resource has been created.

The s3Operator  start flow of creation that part of it is  communicates with the AWS account, creates s3 bucket, iam role and bucket policy. After communicating with the AWS account, the s3Operator then calls the Kubernetes API server to update the S3Bucket resource Status with the status of the bucket (ready/failed).

After it the user app can use automatically the s3 bucket. 


