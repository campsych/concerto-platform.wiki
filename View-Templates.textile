View templates are pages that will be shown to users during the test execution. Everything what the user see in his browser during the test is view template. They are called templates because most pages will accept parameters from the test logic and change their look depending on their value.

h2. Base properties
* *Accessibility* - Describes who can view and edit object in administration panel. Can be one of:
** *private* - Can be only accessed by owner, or super admins.
** *group* - Can be only accessed by owner, users belonging to same group as object, or super admins.
** *public* - Can be accessed by anyone logged in to the panel.
* *Archived* - Archived objects won't be selectable from test wizard parameters.
* *Description* - Text describing purpose of the object. It can be visible as contextual information when using this object later on.
* *Groups* - Groups this object is belonging to. Used in conjunction with *Accessibility*.
* *Name* - Unique, human readable identifier, that will be used to reference view template in your test logic.
* *Owner* - Object owner. Used in conjunction with *Accessibility*.