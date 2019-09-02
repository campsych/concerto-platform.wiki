Test Wizards are a layer that can be put on top of any test with input parameters defined, allowing us to define more complex input method for each parameter value. They are purely cosmetic in nature.

h2. Base properties
* *Accessibility* - Describes who can view and edit object in administration panel. Can be one of:
** *private* - Can be only accessed by owner, or super admins.
** *group* - Can be only accessed by owner, users belonging to same group as object, or super admins.
** *public* - Can be accessed by anyone logged in to the panel.
* *Archived* - Archived objects won't be selectable from test wizard parameters.
* *Description* - Text describing purpose of the object. It can be visible as contextual information when using this object later on.
* *Groups* - Groups this object is belonging to. Used in conjunction with *Accessibility*.
* *Name* - Unique, human readable identifier, that will be used to reference the test in your test logic.
* *Test* - Source test that we want to make wizard for.
* *Owner* - Object owner. Used in conjunction with *Accessibility*.