**This tutorial is OUTDATED. It applies to Concerto releases up to v5.0.beta.7.**

# Description of Node
[Aurei](http://www.aurei7.com) is an app that lets users track their emotions. The emotion reporting UX has been copied onto Concerto so that test creators can administer tests where users report their emotional state.

Users first choose the emotion they're feeling, and then describe why they're feeling that way with text and using tags. Test creators can set a list of pre-defined tags from the user to choose from and/or allow the user to enter their own.

# Screenshots

![](http://www.davidstillwell.co.uk/images/concerto/aurei_emotions.png)

![](http://www.davidstillwell.co.uk/images/concerto/aurei_describe_why.png)

# Minimum Concerto version
Requires v5.0.beta.2.126 (older versions do not include required functions).

# How to use node
* [Import the Aurei node](https://github.com/campsych/concerto-platform/wiki/Importing-and-exporting)
* Upload the 14 png image files to your Concerto Files tab.
* Add the Aurei node into your test's flow (make sure you add aurei, not source_aurei).
* Set the parameters you want
* Once you run the Aurei node in a test, it will automatically create a table called aurei_data_table to store the results.

# Download
[Aurei_Download.zip](http://www.davidstillwell.co.uk/images/concerto/aurei/Aurei_Download.zip) (57Kb)

Contains Test_aurei.concerto as well as 14 png images.

# Developed by
[David Stillwell](http://www.davidstillwell.co.uk)