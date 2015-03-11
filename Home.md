#  Salesforce.com Analytics Cloud DatasetUtils

Salesforce.com Analytics Cloud DatasetUtils is a reference implementation of the Analytics cloud External data API. 

## Downloading DatasetUtils

Download the latest jar from [releases](https://github.com/forcedotcom/Analytics-Cloud-Dataset-Utils/releases) and follow the examples below:

## Running DatasetUtils

### Server mode with Web UI

To start the jar in server mode and use the web UI to upload open a console and enter the following command:
 
    java -jar datasetutil-<version>.jar --server true

### Console Mode

Best is to run in interactive mode. open a terminal and type in the following command and follow the prompts on the console: 

    java -jar datasetutil-<version>.jar

Or you can pass in all the param in the command line and let it run in uninterrupted.
 
    java -jar datasetutil-<version>.jar --action <action> --u <user@domain.com> --dataset <dataset> --app <app> --inputFile <inputFile> --endpoint <endPoint>

Input Parameter

--action  :"load" OR "defineExtractFlow" OR "defineAugmentFlow"  OR "downloadxmd"  OR "uploadxmd"  OR "detectEncoding" OR "downloadErrorFile"
 
**load**: for loading csv  

**defineAugmentFlow**: for augmenting existing datasets  

**downloadxmd**: to download existing xmd files  

**uploadxmd**: for uploading user.xmd.json  

**defineExtractFlow**: for extracting data from salesforce  

**detectEncoding**: To detect the encoding of the inputFile  

**downloadErrorFile**: To downloading the error file for csv upload jobs

--u       : Salesforce.com login

--p       : (Optional) Salesforce.com password,if omitted you will be prompted

--token   : (Optional) Salesforce.com token

--endpoint: (Optional) The salesforce soap api endpoint (test/prod) Default: https://login.salesforce.com/services/Soap/u/31.0

--dataset : (Optional) the dataset alias. required if action=load

--app     : (Optional) the app name for the dataset

--inputFile : (Optional) the input csv file. required if action=load

--rootObject: (Optional) the root SObject for the extract

--rowLimit: (Optional) the number of rows to extract, -1=all, default=1000

--sessionId : (Optional) the salesforce sessionId. if specified,specify endpoint

--fileEncoding : (Optional) the encoding of the inputFile default UTF-8

--CodingErrorAction:(optional) What to do in case input characters are not UTF8: IGNORE|REPORT|REPLACE. Default REPORT. If you change this option you risk importing garbage characters

--server  : set this to true if you want to run this in server mode and use the UI. **If you give this param all other params will be ignored**

## Usage Example 1: Only Generate the schema file from CSV
    java -jar datasetutils-32.0.0.jar --action load --inputFile Opportunity.csv

## Usage Example 2: Upload a local csv to a dataset
    java -jar datasetutils-32.0.0.jar --action load --u pgupta@force.com --p @#@#@# --inputFile Opportunity.csv --dataset puntest

## Usage Example 3: Download dataset xmd files
    java -jar datasetutils-32.0.0.jar --action downloadxmd --u pgupta@force.com --p @#@#@# --dataset puntest

## Usage Example 4: Upload user.xmd.json
    java -jar datasetutils-32.0.0.jar --action uploadxmd --u pgupta@force.com --p @#@#@# --inputFile user.xmd.json --dataset puntest

## Usage Example 5: Augment datasets
    java -jar datasetutils-32.0.0.jar --action defineAugmentFlow --u pgupta@force.com --p @#@#@#

## Usage Example 6: Extract salesforce data
    java -jar datasetutils-32.0.0.jar --action defineExtractFlow --u pgupta@force.com --p @#@#@# --rootObject OpportunityLineItem

## Usage Example 7: Detect inputFie encoding
    java -jar datasetutils-32.0.0.jar --action detectEncoding --inputFile Opportunity.csv

## Usage Example 8: download error logs file for csv uploads
    java -jar datasetutils-32.0.0.jar --action downloadErrorFile --u pgupta@force.com --p @#@#@# --dataset puntest

## Building DatasetUtils
    git clone git@github.com:forcedotcom/Analytics-Cloud-Dataset-Utils.git
    mvn clean install