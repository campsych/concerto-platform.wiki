### Purpose of Node

Enables you to display customizable feedback for each trait depending on what score the participant obtained. The feedback node gets the traits from the questionnaire node (more specifically the 'Item Bank' part of the questionnaire node) and allows you to set several score boundaries (*'min value'* and *'max value'*) that will dictate what feedback the participant sees.

If the participant's score for a trait does not fall within any of the score boundaries specified, then they will **not** receive any feedback for that trait.

### Tips to Use Node

If you run into any errors while using the feedback node, then have a look at our [Bug Checking Guide](https://github.com/campsych/concerto-platform/wiki/Bug-checking).

If the raw scores created by the questionnaire node require any arithmetic conversion before feedback can be provided, then use the **'R Code' node** to convert the scores before passing them to the feedback node. For example, to create an extra trait that is the sum of all of the other traits, use the following R code:

```R
total_score = list()
total_score$total_score <- arg1$trait1+arg1$trait2+arg1$trait3
print(total_score)
return(total_score)
```

You can then use the newly created 'total_score' trait as part of your feedback node.

### Examples
