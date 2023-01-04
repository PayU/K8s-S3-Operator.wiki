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