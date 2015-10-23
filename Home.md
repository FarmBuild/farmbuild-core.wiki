<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Google Analytics](#google-analytics)
- [Collections](#collections)
- [Validations](#validations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction
The FarmBuild core component contains the shared functionality utilised throughout the FarmBuild project.


## Google Analytics
Google Analytics API is used to track the usage of FarmBuild components. 
Each FarmBuild component provides tracking APIs across .

The track API calls GA using its own tracking name so you can embedded in your application even though you already have GA implementation.

Below is the example of tracking API in Nutrient calculator component:
```
	//Calling the calculate API
	farmbuild.nutrientCalculator.calculate(farmData);
	var organisationName = 'your organisation name';
	//Calling the track API for the usage
	farmbuild.nutrientCalculator.ga.trackCalculate(organisationName);
```

## Collections
Coolection API is used for a common array operations including add,find,remove, size etc. 

The API is primarily for the FarmBuild internal components in order to reduce the dependent libraries such as under score js.

## Validations
Validation API is used for validating the API parameters and input validation in example pages.

The API is primarily for the FarmBuild internal components in order to reduce the dependent libraries such as validate.js.