# Terraform by examples

## The story so far

At my current assignment I have been given a role they call Infrastructure Developer which fits me perfectly. The role comes with the responsibility of a devops engineer (build pipelines, tooling etc.), a system administrator for test environments and also jumping in as a developer if needed. As a former system administrator and developer with the fetish of devops this is pretty much a perfect fit for me.

My team got involved in a very interesting project, to make our system run in "the cloud". Sounds easy enough, but since we also needed to support more than just one cloud provider. We designed a Kubernets solution for the system and started working on it.

One of the first thing our testlead asked for was an environment for our automatic testing in the cloud. Knowing that we are on a somewhat limited budget we decided that the testers needed to be able to create environments and tear them down when done.

I've worked with both Puppet and Ansible and my first thought was to setup the environments using one of those. Then I stumbled upon Terraform when I was googling my ass off for tools and it seemed to fill all our requirements.

One of the main features of Terraform is the state. The state can give you a powerful setup where multiple people can manage the resources, but in our case that was not needed. What we needed was a way for our testers to setup and tear down an environment without any hassle.

Let's begin!

## Terraform AWS provider, first steps

Our first planned release needs to be running on a Kubernetes cluster in AWS. We didn't really have anything except for a Proof-of-concept environment that was setup manually and we didn't really want that as our starting point.

...to be continued


