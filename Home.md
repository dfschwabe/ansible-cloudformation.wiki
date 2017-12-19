# Disclaimer

* Ansible can help you provision and manage servers. CloudFormation can not.
* Ansible is potentially useful in any environment, on any platform. CloudFormation is not.
* Ansible is an awkward tool for use in configuring AWS services. CloudFormation is not. <-- jokes?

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
* Reverse engineer from existing (maybe this works?)

# CF Drawbacks

* Can’t delete dependencies, not even if you really really want to
* Manually deleting a stack resource can have strange consequences
* Documentation is kind of meh
* Templating is weak compared to Jinja