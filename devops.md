# Devops Notes

### Terminology
- Machine/Server/Node: a physical computer that provides a CPU and memory; a Kubernetes cluster can contain multiple machines
- Environment: an instance of SAS Viya (or your platform) being used for development or testing (e.g. ScenAdminTest, SS1); contains applications, services, databases, etc. and can run across multiple machines
- Deployment: a resource that manages application pods
- Clutser: a collection of machines running Kubernetes
- Pod: we can apply objects to Kubernetes (as YAML files); a pod is a workload we want to deploy to Kubernetes (an type of compute, script, code, or application)
- Container: a process in a pod is called a container, a pod can contain mutliple containers
- Image: a packaged application containing the code and dependencies needed to run
- Kubeconfig: a YAML file that contains which cluster to connect to and which credentials to use when connecting
- Kubecutl: the command line interface that allows us to talk to the Kubernetes API server to access pods, logs, see all kinds of configuration information
- K9s: a CLI stylization which uses kubecutl behind the scenes 
- DU: SAS's packaging pipeline creates a Deployable Unit that references the appropriate image and information for deployment


### How to view a kubeconfig for an environment
1. You must be added as a contact for the the environment in UDA Next which gives you information about the environment.
![](images/udanext.png)
2. Connect to a network drive. Make sure you are connected to the SAS VPN. On Mac, go to the **Finder**, click **Go**, and select **Connect to Server**. Input **smb://udadata** as the server. Use your SAS login (even though it autofills the computer user). Select the UDA-related fields.

<p align="center">
<img src="images/udalogin.png" width="250" />
<img src="images/udafields.png" width="250" />
</p>

3. Open up your terminal and navigate to the following directory: `/Volumes/UDANextStuff/DeployStuff/SCI/scatest-m1.ivst.hpos5.rnd.sas.com/1400_viya4cd/mtldam/VIALLVA/lax/ScenAdminTest/AutoFiles`. The `kubeconfig` lives inside this directory, note that this directory is specifically for the `ScenAdminTest` environment, but alter the path accordingly for different environments.
4. This command sets the environment variable for kubeconfig to the one in your current directory: `export KUBECONFIG="$PWD/kubeconfig"`. This, way, you can run kubecutl commands without the extra config specification (it will otherwise reference the one for `rancher-desktop`, not the one in your current dir by default).




