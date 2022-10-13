# Welcome to my demo application in Chalice Python

Problem:
Currently there is an application in Laravel that has an integration with Facebook, in which this social network sends the leads that are registered from its campaigns instantly, by default all the leads were sent to a personalized system by default.

Now several brands that belong to the Facebook account have begun to carry out advertising campaigns with any of the following objectives:

1. Customer leads
2. Staff Recruitment Leads
3. Partner leads for franchises of each brand.

Currently the development is very rigid and does not allow flexibility or scaling the sending of leads to different campaigns to achieve the objectives, therefore it is necessary to apply a solution for capturing leads.

## Information analysis:

Analyzing the information, I have detected that each registered lead has a data structure, based on the following order:

1. Lead: Customer, recruiting and franchise-type leads to sharing the same basic data (Names, Surnames, Email, Telephone and postal code)
2. Structure: each lead from Facebook is related to an ad, an ad is related to an adset, an adset is related to a campaign, and each campaign is related to a fan page.
3. Media Code: each lead has a code that allows assigning a value to identify the campaign from which it comes, this value is necessary for the endpoints.
4. Code: Franchise and recruitment leads have a unique code that allows them to identify themselves with their final endpoint.
5. An average of 100 leads per day is calculated.

## Proposed Solution:

To make the configuration more flexible for each brand, a configuration can be made for each:

-Ads.
-Adsets.
-campaigns.

Where you can specify the type of objective for each lead:

- Customer leads
- Staff recruitment leads
- Partner leads for franchises of each brand.

If an ad, adset or campaign is not registered, a configuration can be made per fan page where a single default objective can be established so that the registered lead is not lost.

## Technical Summary:

A serverless microservice will be used, since the volume of daily leads is small, saving costs compared to a server that would have to be on all day to be able to resolve any request.

Python will be used as a programming language and chalice as a serverless framework, all this deployed in a lambda application in AWS.

The development logic in Laravel should be modified, so that it connects to this new microservice and sends the lead ID to be able to do the entire routing process through the following url: https://demo.lead.com/start/<id_lead >

### Improvements that have not yet been implemented in this example:

1. Lead sending log and response from their respective endpoints.
2. CRUD for the registration of Ads, Adsets, Campaigns and Fanpages configurations.

