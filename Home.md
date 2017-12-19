>_"AWS CloudFormation enables you to create and provision AWS infrastructure deployments predictably and repeatedly. It helps you leverage AWS products such as Amazon EC2, Amazon Elastic Block Store, Amazon SNS, Elastic Load Balancing, and Auto Scaling to build highly reliable, highly scalable, cost-effective applications in the cloud without worrying about creating and configuring the underlying AWS infrastructure. AWS CloudFormation enables you to use a template file to create and delete a collection of resources together as a single unit (a stack)."_

# Disclaimer

* Ansible can help you provision and manage servers. CloudFormation can not.
* Ansible is potentially useful in any environment, on any platform. CloudFormation is not.
* Ansible is an awkward tool for use in configuring AWS services. CloudFormation is not.

# Ansible/AWS Pain

### AWS Modules:
* You were just wrapping up the story and discover an unsupported field you need
* You end up needing to manually enforce idempotence all over the place

### God repo:
* As it grows, finding things becomes more difficult/forgetting things becomes easier
* The context switch is annoying at best. At worst, it increases the probability of things not “lining up"

### Execution
* Failure results in a half deployed thing
* Deletion isn’t free

# CF Advantages

* Complete auto-rollback on failure
* Sharing of deployed configuration => no god repo necessary => no context switch
* Delete a stack and you delete everything
* Can’t accidentally delete dependencies
* Always Idempotent
* Super up to date with AWS APIs
* Free diagrams
* [Reverse engineer from existing](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-using-cloudformer.html) (beta)

# CF Drawbacks

* Can’t delete dependencies, not even if you really really want to
* Manually deleting a stack resource can have strange consequences
* [Documentation](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html) is kind of meh
* Templating is weak compared to Jinja