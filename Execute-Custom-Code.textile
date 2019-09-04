Each node in your test logic flowchart is a separate sub-test. To create a node, you can either:
* create a new *Test* and add it as a node to flowchart
* use *eval* node that will let you execute code without the need to create a dedicated test for it

h2. Goal

We want to execute custom code, without creating a dedicated test for it. The sole purpose of the node will be to print out "Hello world!" text string.

h2. Walkthrough

# Add *eval* node
Right click on your flow and select *eval* as the node you want to add.
!https://raw.githubusercontent.com/campsych/concerto-platform/master/wiki/executeCustomCode_1.png!