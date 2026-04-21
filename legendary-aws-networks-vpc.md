<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** Manu Abuya Ochieng  
**Email:** abuyamanu0@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

Today, we are setting up a Virtual Private Cloud (VPC) in AWS to understand the basics of cloud networking. We will create a VPC, configure a public subnet, and connect it to the internet using an internet gateway. This project helps us learn how to build and manage a secure network environment in the cloud.


### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is a service that allows you to create a private and isolated network within AWS where you can launch and manage your resources. It is useful because it gives you full control over your network environment, including IP address ranges, subnets, routing, and security settings. This enables you to securely organize resources, control traffic, and build scalable cloud architectures.


In today’s project, I used Amazon VPC to create a private network where I could organize and manage cloud resources. I set up a VPC, created a public subnet, and connected it to the internet using an internet gateway. This allowed me to understand how resources communicate within a network and how to enable internet access for them.


### Personal reflection

This project took me a few hours to complete because I took time to understand each step and how the networking components work together in AWS.

One thing I didn’t expect in this project was how many components are required just to enable internet access. I learned that creating a VPC and subnet is not enough on its own—you also need an internet gateway and proper routing to make a subnet public. This showed me how important each networking component is in AWS.


---

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, we are creating a Virtual Private Cloud (VPC) in AWS. This gives us our own private network where we can launch and manage cloud resources securely. It is the foundation for setting up subnets, routing, and internet access later in the project.


### How VPCs work

A Virtual Private Cloud (VPC) is a private network within AWS where you can securely launch and manage your resources. It allows you to control IP address ranges, create subnets, and set rules for how resources communicate with each other and the internet. Essentially, a VPC gives you full control over your cloud networking environment.


### Why there is a default VPC in AWS accounts

A default VPC is automatically created in an AWS account to make it easier for beginners to start using AWS services without needing to set up a network from scratch. It comes pre-configured with subnets, routing, and internet access, allowing users to quickly launch resources like EC2 instances. This helps simplify the learning process and enables faster deployment of applications.


![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-vpc_2facf927)

### Defining IPv4 CIDR blocks

An IPv4 CIDR block is a range of IP addresses used within a network. It is written in a format like 10.0.0.0/16, where the number after the slash shows how many IP addresses are available. In a VPC, the CIDR block defines the size of the network and determines how many resources can be created within it.


---

## Subnets

### What I did in this step

In this step, we are creating subnets within our VPC to divide the network into smaller, manageable sections. This allows us to organize where different resources will be placed and control how they communicate within the network and with the internet.


### Creating and configuring subnets

Subnets are smaller sections of a VPC that divide the network into manageable parts. They allow you to organize resources, control traffic flow, and define whether resources are public or private. Each subnet operates within a specific range of IP addresses from the VPC.


### Public vs private subnets

The subnet is not considered a public subnet yet because it is not connected to the internet. Even though the subnet exists inside the VPC, it does not have a route to an internet gateway.

The difference between a public and a private subnet is based on internet accessibility. A public subnet allows resources inside it to communicate directly with the internet, while a private subnet does not allow direct internet access and is typically used for more secure, internal resources.

For a subnet to be considered public, it must be associated with a route table that has a route to an internet gateway. Without this connection, the subnet remains private because its resources cannot reach or be reached from the internet.


![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-vpc_157c4219)

### Auto-assigning public IPv4 addresses

You would enable auto-assign public IPv4 addresses so that resources launched in the subnet can automatically receive a public IP address and communicate with the internet. This is useful for resources like web servers that need to be accessible from outside the VPC without requiring manual configuration.


---

## Internet gateways

### What I did in this step

In this step, we are creating and attaching an internet gateway to our VPC. This allows resources inside the VPC to communicate with the internet. It is an essential step in making our subnet public and enabling external access to resources within the network.


### Setting up internet gateways

An internet gateway is a component in AWS that connects a VPC to the internet. It allows resources within the VPC to send and receive traffic from outside the network. Internet gateways are highly available and enable communication between instances in a public subnet and the wider internet.


Attaching an internet gateway to a VPC enables communication between the VPC and the internet. It allows resources within the VPC to send and receive traffic from outside the network. This is a key step in making subnets public, as it provides the pathway for internet access when combined with proper routing.

If I missed this step, resources in the VPC would not be able to access the internet, even if they are placed in a public subnet. This would prevent external communication and limit the functionality of applications that rely on internet access.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-vpc_4ae90410)

---

## Using the AWS CLI

### What I'm doing in this extension

In this project extension, I will use AWS CloudShell and the AWS CLI to create a VPC, subnet, and internet gateway instead of using the AWS Management Console, because it is a faster and more efficient way to automate infrastructure setup. This approach also helps me learn how to manage cloud resources using commands, which is an important skill for real-world cloud and DevOps workflows.


### Exploring CloudShell and CLI

AWS CloudShell is a browser-based terminal that allows you to run commands directly in the AWS environment without needing to install anything on your local machine. The AWS CLI (Command Line Interface) is a tool that lets you interact with AWS services using commands instead of the graphical interface. Together, they allow you to quickly create, manage, and automate cloud resources more efficiently.


### Debugging my setup

I ran into an error because I did not include all the required parameters when running the AWS CLI command. Specifically, I missed the --cidr-block option, which is necessary to define the IP address range for the subnet. Without this information, AWS cannot create the subnet because it does not know how to allocate IP addresses within the VPC.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-vpc_9b2465411)

### Comparing CloudShell vs AWS Console

Setting up VPC resources in CloudShell using the AWS CLI is faster and more efficient compared to using the AWS Management Console, especially for repetitive tasks. It allows you to automate the creation of resources with simple commands and reduces the need for manual clicking. However, it can be more challenging for beginners since it requires knowing the correct commands and parameters, while the console is more visual and easier to navigate.


---

---
