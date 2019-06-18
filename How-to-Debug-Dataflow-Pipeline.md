Run the below maven command to debug the dataflow using [DirectRunner](https://beam.apache.org/documentation/runners/direct/)

```
 cd /target/generated/beam 

 mvn install exec:java -Pdirect-runner -DenvironmentName=${environment}  

```

# Setting Optional parameters

```
 cd /target/generated/beam 

 mvn install exec:java -Pdirect-runner -DenvironmentName=${environment}  
                                       -DgcpNetwork=${network} 
                                       -DgcpSubNetwork=${subnetwork} 
                                       -DgcpWorkerMachineType=${workerMachineType} 
                                       -Dregion=${region}

```
# Configuration Details

You can find the maven configuration in `/target/generated/beam/{project-name}-beam/pom.xml` and the maven profile is `direct-runner`