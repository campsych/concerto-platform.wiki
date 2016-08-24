On the Files tab you can upload any files, including images, .css, .pdf files, etc.

To use those files in your Concerto test, it is good practice to use a special Concerto R function to refer to them. The R function gets the URL of the file, and it means that if you move your Concerto test to a new server, you can upload the files again and the test won't need to be updated.

The R function is:

`concerto.file.getUrl("filename.css")`

It will return a result like this:

http://www.yourdomain.com/bundles/concertopanel/files/filename.css