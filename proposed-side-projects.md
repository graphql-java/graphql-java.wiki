The idea is to provide more example projects under the graphql-java banner that are examples
of using graphql-java

The are intended as examples only however - they are not library code or templates upon which to start a project.

They will be in a separate repo to the main graphql-java repo and NOT a separate gradle module.

# Proposed Naming

graphql-java-xxxx-example


# Proposed Possible projects

graphql-java-general-example

- contains general examples of code like custom scalars

graphql-java-http-example

- takes the current HttpMain in tests and makes it a full HTTP example

graphql-java-subscriptions-example

- a websockets or SSE example of graphql-java






# Challenge :  relying on master code

We want the examples to be developed at the same time as the master code.  So we need daily builds of master to put a dep on.  Do we have that?