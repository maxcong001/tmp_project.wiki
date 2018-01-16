# This is for DIA project    
***
# Introduction
This is a sloution for low cost IoT end node and gateway. The end node can pulgin several sensors with different sensor protocol(like I2C, one wire, SPI....). Between the gateway and end node, there is a mesh stack which support different RF chips. 
# modules
## Mesh stack:     
  - [Click here to see the mesh stack definition. ](https://github.com/maxcong001/tmp_project/wiki/mesh-network-difinition)_**(important!)**_
  - This is a [driver interface](https://github.com/maxcong001/tmp_project/wiki/driver-interface) for different RF chip. Different RF chip just need its own dirver follow the Interface. 
  - The stack should be used on both the gateway and the end node.     
  - The following picture shows the architecture of the mesh stack.     

![driver](https://maxcong001.github.io/tmp_project/images/mesh_network_driver.PNG)    

## Gateway
For gateway, it is based on Raspberry with docker install on it. 
- For the North part, it provide different interface that can connect to the NOKIA IMPACT, AWS IoT, Azure IoT , Ali IoT(阿里云)…
- For the South part, it connet to the end node using the mesh stack.
- Gateway hold the whole logic of end node, it will tell the end node what to do.
- Different part use different container:
  - software mesh stack container
  - bussiness logic container
  - Database container
  - Http container(optional, for off-line usage)
  - ...
- every container shares the same Dirver container, it is easy development, just focus on the bussiness logic.
- just need deploy the Docker image you need, it is easy development. For example, if you want a HTTP server and do not want to connect to the internet, just deploy the HTTP container. Or if you want to store the data local. Just deploy Database container.
- Gateway [containers pitcure](https://maxcong001.github.io/tmp_project/images/containers.PNG). Conatiners connect to each other via TCP.    

![containers](https://maxcong001.github.io/tmp_project/images/containers.PNG)    
## End node
* low requirement for processor and use the mesh stack.
* Hot plugin(replace broken part or insert other functional part)
* multiple slot(support multi-prats with different function) 
* support different interface(one wire, analog, i2c, uart.....)
* A puppet (just do what gateway told it, no further development work is needed)
* Adaptable (just plugin legacy device and tell gateway your detail info)



