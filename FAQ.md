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

## How do I Sort a CSV before computing a new field
First, sorting a CSV is only required if you are adding a computedField to your CSV. Otherwise no sorting is required. Assuming you want to calculate a new field. lets say in the above example you want to calculate the change in opportunity Amount after each update to an opportunity. To do this kind of computation the data must be sorted by 1. OpportunityID 2. SystemModstamp

To achieve this simply set the attribute "sortIndex" : 1 for field OpportunityID  and set "sortIndex" : 2 for field SystemModstamp. This would sort the file by OpportunityID and SystemModstamp

## How do I configure a proxy

1. Go to the folder in which you saved the datatset util jar
1. Open the file settings.json under config sub folder
1. Specify the proxy settings
### ### Proxy host	The host name of the proxy server, if applicable.
### Proxy port	The proxy server port.
### Proxy username	The username for proxy server authentication.
### Proxy password	The password for proxy server authentication.
### Proxy NTLM domain	The name of the Windows domain used for NTLM authentication (only when using NTLM proxy).
