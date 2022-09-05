# AWS/K8S Cluster Setup

![Overview](https://github.com/Sendrato/aws-kubernetes/blob/main/media/Architecture%20Overview.png)

# Install Amazon CLI (AWS)

_goto_: [[AWS-Command Line Interface|AWS-Command-Line-Interface]]

# KOPS setup

KOPS can be installed on a machine external to the cluster, e.g. a Digital Ocean Droplet, or on a local system. For new users KOPS first has to be downloaded and installed. The very first user also needs to add a user and associated policies. The steps for the configuration are described in 

_goto_: [[KOPS Manual|KOPS-Manual]]

Once KOPS has been installed and configured the Kubernetes cluster can be installed on AWS. The details on how to do this are described in the document from the link below. As stated there the preferred way is to use the scripts provided in the _kops_-subdirectory of the aws-kubernetes repository.

_goto_: [[KOPS Kubernetes install on AWS|KOPS-Kubernetes-AWS-installation]]

(reference: https://kops.sigs.k8s.io/getting_started/aws/)

# Kubernetes setup

[[Install Kubernetes|KOPS-Kubernetes-AWS-installation]]

The created nodes can now also be found in the AWS UI (NOTE: make sure that the correct region is set, otherwise you won't see the nodes):

https://eu-central-1.console.aws.amazon.com/ec2/v2/home?region=eu-central-1#Instances:


# Install MongoDB

[[Install MongoDB|Kubernetes-AWS-mongoDB-installation]]

# Install Navajo

[[Setup Navajo Pods|Setup-Navajo]]

# Accessing Logging Information

[[The Logging System in Production]]

# FAQ

[Amazon Elastic Kubernetes Service (EKS)](https://aws.amazon.com/eks/)

https://www.itonaut.com/2018/11/21/authenticate-via-additional-iam-users-or-roles-in-aws-eks-kubernetes-cluster/

[Difference between EBS and S3](http://www.differencebetween.net/technology/internet/difference-between-amazon-s3-and-amazon-ebs/)

[Setting up Mongo on K8S/AWS](https://github.com/1CloudHub/k8s-mongodb)

https://medium.com/geekculture/installing-mongodb-on-kubernetes-with-replica-sets-and-no-mongodb-operator-ed8d7f3bb2d1

[Converting EBS/ext4 into XFS filesystem](https://serverfault.com/questions/340021/converting-amazon-ec2-ext4-ebs-volume-into-xfs-filesystem)

[XFS in AWS](https://www.kolkataonweb.com/code-bank/miscellaneous/xfs-in-aws-ec2-for-mongodb-the-easy-way/)

[Terraform](https://aymen-segni.com/index.php/2020/04/19/deploy-kubernetes-aws-k8s-cluster-with-terraform-and-kops/)

[Helm](https://helm.sh/docs/intro/quickstart/)

