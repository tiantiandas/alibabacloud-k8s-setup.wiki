This series of WIKIs will show how to set up a self-hosted Kubernetes cluster on AlibabaCloud by kubeadm step by step. 

Firstly, when you created numbers of ECSs for setting up the cluster, you should Initialize the ECS for the mission.

Hold bunches of ECSs, we can start to set up a rusty cluster.

Rustic is not even. We need to integrate the cluster with the Cloud Provider so that our service could be more reliable and operation-friendly. Firstly we need to create a valid key and deploy it onto the cluster so that CSI ( Container Storage Interface) plugins and Cloud Controller Manager (CCM ) plugins can hold the key to request resources from AlibabaCloud.

After the credential is deployed onto the cluster, we can deploy CSI and CCM

So far, the story of Alibaba part is Over. For better use, we still need to put in the last necessary efforts: Setup Ingress Nginx Controller

Hooray!