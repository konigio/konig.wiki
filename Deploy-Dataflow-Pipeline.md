
# How to Deploy

Once you installed the project please follow the below instruction to deploy the google cloud resources and dataflow pipeline template

```
 cd /target/deploy 

 mvn install exec:exec -Pdeploy-all -DenvironmentName=${environment} 
```
  environment - The name of the environment; typically one of (dev, test, stage, prod)

# Setting Optional parameters

If you are not setting this optional parameters the Cloud Dataflow service determines the default value 

```
 cd /target/deploy 

 mvn install exec:exec -Pdeploy-all -DenvironmentName=${environment} 
                                    -DgcpNetwork=${network} 
                                    -DgcpSubNetwork=${subnetwork} 
                                    -DgcpWorkerMachineType=${workerMachineType} 
                                    -Dregion=${region}

```
 network -  The Compute Engine network for launching Compute Engine instances to run your pipeline

 subnetwork - The Compute Engine subnetwork for launching Compute Engine instances to run your pipeline

 workerMachineType - The Compute Engine machine type

 region - Region for deploying your Cloud Dataflow template

# How to undeploy

This will tear-down the deployed resources and also delete all the objects from the storage bucket

```
 cd /target/deploy 

 mvn install exec:exec -Pundeploy-all -DenvironmentName=${environment}

```
environment - The name of the environment; typically one of (dev, test, stage, prod)

# Configuration Details

You can find the maven configuration in `/target/deploy/pom.xml` and the maven profile is `deploy-all`. it has the configuration to execute the below : 

`execution@first-execution` - To the create the deployment using gcloud deployment manager  

 The generated config file is the `/target/generated/gcp/deployment/config.yaml`

`execution@default-cli` - To deploy the dataflow pipeline template

The generated dataflow pipeline code is the `/target/generated/beam`


