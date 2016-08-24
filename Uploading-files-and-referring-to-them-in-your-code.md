On the Files tab you can upload any files, including images, .css, .pdf files, etc.

To use those files in your Concerto test, it is good practice to use a special Concerto R function to refer to them. The R function gets the URL of the file based on where the Concerto server is hosted. The advantage is that if you move your Concerto test to a new server, you can upload the files again and the test won't need to be updated with a new domain name. This is critical if you want to export your test and then have other people import it to their own Concerto panel.

The R function is:

`concerto.file.getUrl("filename.css")`

It will return a result like this:

http://www.yourdomain.com/bundles/concertopanel/files/filename.css