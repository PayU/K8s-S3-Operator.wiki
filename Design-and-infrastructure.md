The design is divided to 3 main flows, [creation](#creation-flow), [deletion](#deletion-flow) and [update](#update-flow).  
The operator manage only buckets that has specific tag that define in the operator.  
The Reconcile loop of the operator is trigged by events and then decide to which flow to go.
![image](https://user-images.githubusercontent.com/63297412/211186006-8eab3525-07eb-4b16-acd8-1d5ed1a6e49b.png)

## creation-flow
The creation flow start with validations and [authentication flow](#authentication-flow).
After the authentication flow finished without error the operator continue to bucket creation.  
Create S3 bucket in AWS account with the same name of the k8s resource, puts the tags that appear in the k8s resource and add to them the default tag `"createdBy":"s3Operator"`. Create iam-role with access to s3 bucket, add bucket policy with the iam-role, add buckut encrypt if specify encryption in the k8s resource. 
![image](https://user-images.githubusercontent.com/63297412/211195814-e4db3e54-87ef-464a-80b1-1dc756b96549.png)
 
## deletion-flow
The deletion flow support from safety reasons only deletion of buckets that the operator manage.   
![image](https://user-images.githubusercontent.com/63297412/211185445-754ecaed-c14a-46d1-a888-50f43dfd6ab0.png)

## update-flow
The update flow support from safety reasons only update of buckets that the operator manage.   
The update flow update the tags of bucket. Each tag that the operator add, the operator add to the tag key constant prefix.  
This prefix let us recognize which tags was added by the operator and to only edit or removes those.  
![image](https://user-images.githubusercontent.com/63297412/211191884-dbebec1f-0b89-4395-acc6-b0329423603e.png)


## authentication
One of the important things the operator dealing with is pass permissions to bucket by K8S service account.  
The authorization for bucket will pass by specific [AWS iam-role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html),the iam-role  will get access only to the specific bucket.  

The authorization will pass to the using app by K8S service account with [iam annotation](https://docs.aws.amazon.com/eks/latest/userguide/associate-service-account-role.html).  
example:
```YAML
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ServiceAccountName
  namespace: NameSpace
  annotations: eks.amazonaws.com/role-arn: arn:aws:iam::111122223111:role/role-name


```

### authentication-flow
One of the required fields of Kubernetes s3bucket custom resource is "serviceaccount", this field define the name of service account to create or to update.  

![image](https://user-images.githubusercontent.com/63297412/211198241-3ccd711f-bbef-4d28-b7a7-d257afe35753.png)
   

#### create-serviceaccount
Create service account flow starts with create service account with given name from the s3bucket resource.  
After it its looking for pod controller( deployment, statefulSet, job, daemonSet)that match the selector resource field and have the specific service account. If not found the flow will finish with error and the service account will be deleted.  
If found the operator will send post request to add the service account to the using [Auth-server](Auth-server).  
If succeeded finish the flow with success otherwise the operator delete the service account and finish the flow with error.  

![image](https://user-images.githubusercontent.com/63297412/211201511-c0eab466-3a2e-42d3-ad98-7172a3a3def9.png)

#### update-serviceaccount
Update service account flow add iam annotation to the service account that define in the s3bucket custom resource, if the annotation not exists, if the annotation is already exists with different role , The flow is finish  with error.

#### Auth-server
The auth server is the service you using for authenticate service account and validate that specific app and image can be deploy with the specific service account. You may use [admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/) as auth server.
Important : for the operator the auth server will have to have endpoint for adding new service account.
The authentication against the auth serve is by passing the operator [service account token](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#service-account-tokens) in the header of the request.  
  
The post request to the auth server:
The headers include the operator service account token
The body can be modified - as part of the operator the operator deploy config map that define map that the keys are the keys for the body request, and the values are path from where to take that values from the configuration of the deploying app.  
Example:  
``` YAML
kind: ConfigMap 
apiVersion: v1 
metadata:
  name: config-map-body
  namespace: k8s-s3-operator-system 
data:
  img: spec.template.spec.Containers[0].Image
  serviceaccount: spec.template.spec.ServiceAccountName
```
This example define for the body of the post request two keys (img, serviceaccount) and the values will be take for example from the deployment configuration.