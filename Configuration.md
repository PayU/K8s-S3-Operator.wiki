### S3Bucket CustomResourceDefinition
S3Bucket K8S resource fields:
* _**name**_  - the name of the resource will be the name of the s3 bucket in amazon therefor the name must be from the [format of AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html).
* _**serviceaccount**_ (string, required) - define the serviceaccount to create/update with permission to the bucket. 
* **_selector_** (map[string]string, required) - use selector to attach specific app to s3Bucket resource.
* _**tags**_ (map[string]string, optional) - tags that will add to the s3 bucket in addition to the default tag 
* **_encryption_** (bool, optional) - define if  to set default [server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-encryption.html).


### **Configuration example**
```YAML
apiVersion: s3operator.payu.com/v1
kind: S3Bucket
metadata:
  name: s3bucket-sample
  namespace: k8s-s3-operator-system
spec:
  encryption: false
  serviceaccount: service-account-test
  selector:
    app: test-app

```