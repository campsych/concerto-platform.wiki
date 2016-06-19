In Concerto v5 we've separated the styling from the HTML elements. What does this mean?

Basically, the nodes that come with Concerto produce the HTML elements that are on the page. This includes things like "put a paragraph", "put a table", or "put a HTML form button." The template then defines how the element is styled, i.e. "make the paragraph font size 12," "make the table heading have a green background," or "make the form button bigger."

So each node produces HTML with classes, like this:

`<form type='submit' value='next' class='questionnaireButton' />`

Then if you go to the templates tab, edit the 'default_template', and switch to viewing the HTML code, you'll see that there is a lot of CSS code that determines how each element will appear. Code like:

`.questionnaireButton {
font-size: 12;
background-color: red;
}`

So if you want to change which elements are displayed on the page, you'll need to edit a node. If you want to change what the elements on the page look like, you'll need to edit a template.

The best way to change how a page looks is:

1. Go to the Templates tab, click to edit the default template, and Copy the default template into a new one (e.g. "My new template"
2. Switch to code mode, and change the CSS that you want to change
3. On the Tests tab, edit your test, and change the 'create_template_definition' node so that it's using your new template.