##Overview
Many profitable business activities involve building relationships with potential clients. Often, that client has a highly specialized need, and it can be intimidating to gain expertise in his/her field. Finding relevant and interesting content to share with the client can help build a rapport and maintain contact without seeming pushy or unexciting.

The Content Recommendation Engine (arbitrarily nicknamed Apollo) seeks to build a method for finding relevant content, specifically content that the requesting user could share with others. 

##Proposed Solution
The idea for the Content Recommendation Engine comprises three parts:
* A webscraper that pulls in new content from existing sources (blogs, news sites, official twitter accounts, etc.) and stores the content in a database
* Some algorithm that ranks the most relevant information according to a user request and can quickly scan the database to return the most useful content
* A web client that can display the output of the algorithm

##Existing Design
Proof-of-concept work was coded in December 2015, and a very minimal server and client are available [here](https://thyer.github.io/Apollo/)

An EC2 instance is currently running the server code. An endpoint is available [here](http://ec2-54-213-75-18.us-west-2.compute.amazonaws.com/)

##Who might be interested?
* Frontend Web Developers
* Database Architects
* Data Scientists/Machine Learning Experts
* Anybody who liked the server part of CS240/CS340
* Anyone who likes scraping webpages

##Interested Individuals
1. Trent Hyer
* Jordan Taylor
* Jacob Knudsen