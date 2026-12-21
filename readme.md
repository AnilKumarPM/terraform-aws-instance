EC2 Instance Creation

### Resources
* EC2 Instance -> aws_instance.main


### Inputs
* Insatnce_type(optional)- By default it takes "t3.micro".
* sg_ids (mandatory) - A list of Security group Ids to attach to the instance.
* Project (Mandatory) - Name you can give to the project
* Environment (mandatory) - which environment this resource is getting created.
* Component (mandatory) - which component this resource is getting created for.
* EC2 Tags (Optional) - A map of tags to attach to the instance.


### Output
* public_ip - Public IP of the instance created.
* private_ip - private IP of the instance created.
* instance_id - Instance ID of the instance created.