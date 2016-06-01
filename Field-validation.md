In the Forms Node, you can set validation for the form. If the user submits the form and does not pass validation, then the validation alert will be displayed.

The below screenshot shows validation for a form field named 'email_address'

![](http://www.davidstillwell.co.uk/images/concerto/field_validation.png)

The critical point is that the 'validation' column needs to be an **R code conditional**, and the conditional needs to validate as TRUE in order for the form to be successfully validated. Note that in the conditional you can use the name of any form fields you have created in the form. In the case above we're using the "email_address" form field and we're validating whether it's empty or not.

If the form is not successfully validated then the 'validation alert' will be displayed in an error box. Multiple validation alerts could be displayed if the user has failed validation on multiple fields.