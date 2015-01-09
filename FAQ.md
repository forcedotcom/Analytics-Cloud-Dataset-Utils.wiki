## How do I add computed field to the csv
* First run the upload action for your csv. This will generate the default json for your csv
* Then Edit the json (use http://www.jsoneditoronline.org/) and at the end of the last field add a new field.
* Make sure the type of the field is the return type of computation formula
* In the field set attribute 'isComputedField' to true
* In the field set attribute 'computedFieldExpression' to the formula you want to use to calculate your field, for example:

`"computedFieldExpression" : "if (prev.get('OpportunityId') != curr.get('OpportunityId')) {0} else {curr.get('Amount') - prev.get('Amount')}"`

The syntax for this Expression is Java Script. In theory you can do any calculations that you can do in standard java script engine
prev refers to the previous row
curr refers to the current row
OpportunityId and Amount are the name of the column. You cannot refer to columns that do not exist in your csv. But you can refer to computed fields before this field.

Complete Field from above example:

`{`
      `"name" : "AmountDelta",`
      `"fullyQualifiedName" : "AmountDelta",`
      `"label" : "AmountDelta",`
      `"description" : "AmountDelta",`
      `"type" : "Numeric",`
      `"precision" : 18,`
      `"scale" : 1,`
      `"defaultValue" : "0",`
      `"format" : null,`
      `"isSystemField" : false,`
      `"isUniqueId" : false,`
      `"isMultiValue" : false,`
      `"multiValueSeparator" : null,`
      `"fiscalMonthOffset" : 0,`
      `"firstDayOfWeek" : 1,`
      `"canTruncateValue" : true,`
      `"isSkipped" : false,`
      `"decimalSeparator" : ".",`
      `"sortIndex" : 0,`
      `"isSortAscending" : true,`
      `"isComputedField" : true,`
      `"computedFieldExpression" : "if (prev.get('OpportunityId') != curr.get('OpportunityId')) {0} else {curr.get('Amount') - prev.get('Amount')}"`
    `}`



