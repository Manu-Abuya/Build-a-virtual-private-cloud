# VPC Traffic Flow and Security

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-security)

**Author:** Manu Abuya Ochieng  
**Email:** abuyamanu0@gmail.com

---

## VPC Traffic Flow and Security

![Image](http://nextwork.ai/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-security_92b0b0b4)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is a service that allows you to create your own private, isolated network within AWS where you can securely deploy and manage cloud resources such as EC2 instances, databases, and load balancers. It gives you full control over your network configuration, including IP address ranges, subnets, routing, and security settings.

What makes Amazon VPC so useful is that it allows organizations to design their cloud infrastructure to match their business and security requirements. Instead of placing every resource on a shared network, engineers can separate workloads into public and private subnets, control how traffic flows using Route Tables, and protect resources with Security Groups and Network ACLs.

Throughout this project, I learned that a VPC is much more than just a network,it's the foundation of a secure AWS environment. 

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to build the networking foundation for a secure and internet-accessible AWS environment. I created a custom VPC (`enterprise-vpc`) and configured a public subnet, an Internet Gateway, a Route Table, a Security Group, and a Network ACL to control how resources communicate both within the VPC and with the public internet.

Rather than simply creating these resources, I focused on understanding the role each one plays in the overall network architecture. The Route Table directed internet-bound traffic through the Internet Gateway, the Security Group protected individual resources by controlling inbound and outbound traffic, and the Network ACL added an additional layer of subnet-level security.

I also extended the project by using the AWS CLI to deploy networking resources in a second AWS Region and explored EC2 Global View to manage resources across regions. 

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how many AWS networking components have to work together before a resource can access the internet. I initially thought attaching an Internet Gateway to a VPC was enough, but I learned that a Route Table must direct traffic to the gateway, a Security Group must allow the connection to the resource, and a Network ACL must also permit traffic at the subnet level.

The biggest takeaway was realizing that each service has a unique responsibility. Route Tables decide **where** traffic goes, while Security Groups and Network ACLs decide **whether** that traffic is allowed. Understanding how these components work together gave me a much deeper appreciation of how Cloud Engineers design secure, reliable, and production-ready AWS networks.

### This project took me...

This project took me approximately **2–3 hours** to complete, including the time I spent exploring AWS networking concepts beyond the hands-on tasks. Rather than rushing through the lab, I focused on understanding how each component—VPCs, subnets, Route Tables, Internet Gateways, Security Groups, and Network ACLs—works together to create a secure and functional network. I also completed the secret mission using the AWS CLI and EC2 Global View, which gave me valuable experience with automation and multi-region resource management. The extra time invested helped me build confidence in AWS networking and better understand how these services are used in real-world cloud environments.


---

## Route tables

Route tables are like the GPS of an AWS network. They contain a set of routing rules that tell traffic where to go based on its destination. Whether traffic is staying within the VPC, heading to another AWS service, or leaving for the internet through an Internet Gateway, the route table makes sure it takes the correct path.

I like to think of a VPC as a city. The subnets are different neighborhoods, the Internet Gateway is the city's main exit, and the route table is Google Maps. Even if the exit exists, no one knows how to get there until the route table provides directions. Without it, network traffic would simply have nowhere to go.

In real-world cloud environments, route tables play a critical role in controlling traffic flow, improving security, and ensuring applications can communicate with the right destinations. Learning how to configure them has helped me better understand one of the core building blocks of AWS networking.

A route table is what makes a subnet truly "public." While an Internet Gateway provides a connection between a VPC and the internet, it doesn't automatically know which resources should use it. The route table acts as the traffic controller by adding a default route (0.0.0.0/0) that tells internet-bound traffic to leave the VPC through the Internet Gateway.

I like to think of it like an airport. The Internet Gateway is the airport itself, but the route table is the departure board telling passengers which gate to use. Without those directions, everyone would be standing around with no idea where to go—even though the airport is ready to fly them out.

In other words, having an Internet Gateway without a route table is like having a highway with no exit signs. The road exists, but no one knows how to get onto it. By associating a route table with a subnet, AWS knows exactly how to route traffic, allowing resources in that subnet to communicate with the internet securely and efficiently

![Image](http://nextwork.ai/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-security_0a07b191)

---

## Route destination and target

Every route in a Route Table has two key parts: the destination and the target. The destination tells AWS where the traffic is trying to go, while the target tells AWS how to get there. Together, they act like a navigation system, ensuring data reaches the correct destination efficiently and securely.

Imagine you're taking a road trip. The destination is the city you want to visit, and the target is the road or highway you'll use to get there. If your destination is anywhere on the internet (0.0.0.0/0), the route table points you to the Internet Gateway—the highway that connects your private AWS network to the outside world.

For example, in this project I configured a route with a destination of 0.0.0.0/0 and a target of my Internet Gateway (enterprise-igw). This tells AWS, "If traffic is heading anywhere outside my VPC, send it through the Internet Gateway." Understanding how destinations and targets work together is fundamental to designing reliable and secure cloud networks.

The route I added to my Route Table has a destination of 0.0.0.0/0, which represents all IPv4 addresses outside my VPC. Its target is my Internet Gateway (enterprise-igw), which provides the connection between my VPC and the public internet. Together, these two settings ensure that any traffic leaving my private AWS network knows exactly where to go.

I like to think of this route as giving my subnet a passport and travel directions. The destination (0.0.0.0/0) says, "Anywhere outside the neighborhood," while the target (enterprise-igw) points to the gate that leads to the rest of the world. Without either one, my resources would know they need to travel but wouldn't know how to get there.

This configuration is what makes my public subnet capable of communicating with the internet, allowing future resources—such as EC2 instances—to send and receive internet traffic securely through the Internet Gateway.

![Image](http://nextwork.ai/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-security_0a07b191)

---

## Security groups

Security Groups act as virtual firewalls for AWS resources, such as EC2 instances. They control which inbound and outbound network traffic is allowed by evaluating rules based on IP addresses, protocols, and port numbers. Unlike Route Tables, which decide where traffic should go, Security Groups decide whether that traffic is allowed to reach the resource in the first place.

I like to think of a Security Group as the security guard stationed at the entrance of a building. The Route Table gives visitors directions to the building, but the Security Group is the one checking invitations at the door. If a visitor isn't on the approved list—or tries to enter through the wrong "door" (port)—they're politely turned away.

This layered approach is one of the reasons AWS networking is so secure. Even if someone knows the address of a resource, they still need permission to access it. 

### Inbound vs Outbound rules

Inbound rules define what incoming network traffic is allowed to reach a resource protected by a Security Group. Each rule specifies who can connect (source IP), how they can connect (protocol), and which service they can access (port number). If incoming traffic doesn't match one of these rules, AWS automatically blocks it, helping protect the resource from unauthorized access.

I like to think of inbound rules as the guest list for an office building. Just because someone arrives at the front door doesn't mean they can walk in. The security guard checks who they are, why they're visiting, and which entrance they're trying to use before deciding whether to let them in.

For this project, I configured an inbound rule that allows HTTP traffic (port 80) from 0.0.0.0/0. This means anyone on the internet can access the web application running on the resource, which is exactly what you'd expect for a public-facing website. 

Outbound rules define what traffic a resource is allowed to send out to other networks or services. While inbound rules protect who can enter, outbound rules control where the resource is allowed to communicate. Together, they help ensure that network traffic flows securely in both directions.

I like to think of outbound rules as employees leaving an office building. The security guard isn't just checking who comes in—they also know who's leaving and where they're going. In some organizations, employees can leave freely, while in highly secure environments they may only be allowed to visit approved locations. Outbound rules work in a similar way by controlling which external destinations a resource can communicate with.

By default, my Security Group's outbound rule allows all outbound IPv4 traffic (0.0.0.0/0). This means resources associated with the Security Group can initiate connections to any destination on the internet, such as downloading software updates, accessing AWS service

![Image](http://nextwork.ai/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-security_92b0b0b4)

---

## Network ACLs

Network Access Control Lists (Network ACLs or NACLs) act as an additional layer of security for an entire subnet. They evaluate inbound and outbound traffic using a set of numbered rules to determine whether traffic should be allowed or denied before it reaches the resources inside the subnet. Unlike Security Groups, which protect individual resources, Network ACLs protect every resource within the subnet they are associated with.

I like to think of a Network ACL as the security gate at the entrance of a neighborhood. Before anyone can visit a house, they first have to pass through the neighborhood gate. Once they reach the house, the Security Group acts as the security guard at the front door. This layered approach means AWS doesn't rely on just one security check—it verifies traffic at multiple points before granting access.

### Security groups vs. network ACLs

Although Security Groups and Network ACLs both help secure AWS networks, they protect different parts of the infrastructure and operate in different ways. A Security Group acts as a virtual firewall for an individual resource, such as an EC2 instance, while a Network ACL acts as a firewall for an entire subnet, protecting every resource within that subnet.

Another important difference is how they manage traffic. Security Groups are stateful, meaning they automatically allow response traffic for established connections, so I only need to define the initial rule. Network ACLs are stateless, meaning every inbound and outbound request is evaluated separately, requiring explicit rules in both directions. This gives engineers finer control over subnet-level traffic while Security Groups provide simpler, resource-level protection.

---

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

By default, every Network ACL that AWS creates allows all inbound and all outbound IPv4 and IPv6 traffic. This means resources within the associated subnet can freely send and receive traffic unless additional rules are added to restrict it. AWS also includes a final catch-all rule that denies any traffic that doesn't match an earlier allow rule, ensuring that every packet is evaluated before a decision is made.

Although the default configuration is useful for getting started, production environments typically replace these open rules with more restrictive ones that allow only the traffic required by the application. This follows the Principle of Least Privilege and helps reduce the attack surface by ensuring that only trusted traffic can enter or leave the subnet.

In contrast, a custom Network ACL's inbound and outbound rules are automatically set to deny all traffic until explicit allow rules are added. This means that no traffic can enter or leave the associated subnet unless I configure rules specifying what should be permitted. Unlike the default Network ACL, which starts by allowing all traffic, a custom Network ACL follows a "default deny" approach, giving Cloud Engineers complete control over network access.

This approach aligns with the Principle of Least Privilege, where access is granted only when it's required. In enterprise AWS environments, custom Network ACLs are commonly used to enforce strict subnet-level security policies, ensuring that only approved traffic can reach sensitive workloads while reducing the overall attack surface.

![Image](http://nextwork.ai/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-security_4faeb056)

---

## Tracking VPC Resources

I created an additional VPC, Internet Gateway, and Security Group using the AWS CLI instead of the AWS Management Console. Rather than deploying them in my primary AWS Region, I provisioned these resources in eu-north-1 (Europe - Stockholm) to gain hands-on experience managing infrastructure across multiple regions.

Using the AWS CLI gave me a better understanding of how Cloud Engineers automate infrastructure provisioning. Instead of manually clicking through the AWS Console, I was able to create resources using a few commands, demonstrating a faster and more scalable approach to infrastructure management.

In real-world cloud environments, organizations often deploy resources across multiple AWS Regions to improve application performance by serving users from locations closer to them, increase resilience through disaster recovery, and maintain business continuity if one Region experiences an outage.

EC2 Global View is a centralized dashboard that provides visibility into EC2 and VPC-related resources across all AWS Regions in a single place. Instead of switching between regions one by one, I can quickly view and locate resources such as VPCs, subnets, security groups, Internet Gateways, and EC2 instances from a unified interface.

One feature I found particularly useful is the ability to filter and narrow down results by AWS Region, resource type, or resource ID. This makes it much easier to locate specific resources, especially in larger cloud environments where hundreds or even thousands of resources may exist across multiple regions.

In a real-world organization, this saves engineers significant time during troubleshooting, auditing, or infrastructure management. Without EC2 Global View, I would have to manually change regions in the AWS Management Console and search each one individually, a process that becomes increasingly inefficient as cloud environments grow.

Now that I've learned about EC2 Global View, I'd use it whenever I need a centralized view of infrastructure deployed across multiple AWS Regions. Instead of manually checking each region, I can quickly locate resources, verify deployments, and gain a clear understanding of my AWS environment from a single dashboard.

In a production environment, this would be especially useful for troubleshooting, auditing cloud resources, validating multi-region deployments, or ensuring infrastructure has been created in the correct region. It also makes it easier to identify resources that may have been forgotten, reducing unnecessary costs and improving overall cloud governance.

This exercise showed me that as cloud environments grow, visibility becomes just as important as deployment. Tools like EC2 Global View help Cloud Engineers manage infrastructure more efficiently, maintain operational awareness, and spend less time searching for resources and more time solving problems.

![Image](http://nextwork.ai/lighthearted_rose_trusty_tiger_melon/uploads/aws-networks-security_b03ea6162)

---

---
