# Administration

The Administration tab in the Concerto panel contains several sections that can be helpful in monitoring aspects of your Concerto environment. These are explained below.

## Settings
* API enabled: set whether or not to allow API clients to make requests to this instance of Concerto
* Session limit: set a hard upper limit for the number of simultaneous sessions permitted on this instance of Concerto. If you have a single instance or otherwise non-redundant server set up, this setting can be useful to avoid out-of-memory situations. When the limit is reached, it will prevent further sessions and show a message to new users that there is too much traffic and they should try again later. What value to set this limit at depends on the specifications of the server on which you are running this instance of Concerto. Refer to the [deployment guide](https://github.com/campsych/concerto-platform/wiki/deployment-guide) for more info.
* Session runner service: set whether to use serialised session (default) or persistent session handling for this instance of Concerto. Serialised session is recommended because it has significantly lower RAM usage, which normally means you'll be able to handle a higher number of simultaneous users on an instance with fixed memory capacity. Certain users may want to use persistent sessions in order to bypass the flowchart builder and write tests with pure R code without reliance on the nodes, whereby the user session is kept open in R (which is less efficient than serialisation).

## Content
This tab gives you access to manage how you import and export content to and from your Concerto instance. Here you can enable Git integration, allowing you to connect your instance to external repositories and run continuous integration and deployment processes for your projects. You can also import content from a URL, pointing to a single file export (only HTTP/HTTPS protocols allowed) or to a file path. Or you can upload a file from which to import content.

## Messages
Here you can see error messages from your instance. You can also see these errors, when they occur, in your browser console while running your Concerto test in debug mode. See [here](https://github.com/campsych/concerto-platform/wiki/Bug-checking) for more info on how to check for bugs.