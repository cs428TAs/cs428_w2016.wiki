# BYU Homework Notifier
{{^|hello}}
[[Project Deliverables]]

## Basic Idea 
###(actually make a difference for current and future students)

Have you ever forgotten a homework assignment was due, had no idea there was a homework assignment, or just didn't plan enough time for your homework?

The idea is to create an application that knows exactly when your homework assignments are due and can be configured to notify you when an assignment should be worked on or is due.

This should be very simple.

## Features

* Auto generated To-Do List
 * Daily
 * Weekly
 * Monthly
* Auto Generated Reminders
 * When you should start homework, maybe a week in advance.
 * Due Date reminder either the day of or day before
 * Customizable
 * Snoozable
* Plannable
 * Drag reminder calendar - Customize when you will be notified
* Homework Time Tracker
 * Allow user to track how long the assignment took
 * Using previous data estimate how long it will take to complete assignment
* Import/Export
 * Syc with, import from, or export to
  * Google Calendar
  * Outlook
  * ICalendar
* School Plugin (optional) - Make it so it works with other schools other than byu
 * BYU
 * UVU
 * USU
 * ...
 

## Target platforms

Android is the primary platform.  
If that is completed fast enough, additional platforms may be considered.
* IOS
* Windows Desktop
* MacOS
* Linux

## Technologies (open to better suggestions)

* Android Studio (java) - Back-end/Front-end
* FireBase - Data Sync (optional)

## Project Breakdown

* Homework Due Dates

 * The initial thought is to simply parse learning suites assignments/grades page and grab the assignments due dates.

 * We could possibly add support for external pages or manual entering/altering due dates

* Due Date Notifications

 * We could use libraries for integration with Google Calendar, Outlook, or some basic alarm library.

* Estimated Time to Complete Assignment

 * Simple data could be stored from each user by the course number and assignment name by key words. After completing an assignment we could survey how long that assignment took the student. Store the information of the course number, the assignment name and how long it took the student. As the semesters go on the data would become more and more accurate.

* Work done
 * We have already contacted the necessary parties to obtain access to learning suite authentication. So that won't be an issue.

## Future after CS428

The plan is to release this game to the Apple App Store and the Google Play Store, possibly as a paid app.  The team will decide from the beginning how project ownership will work after the class ends and how profits (if any) are distributed.

## To be determined
* Are there any additional features to add?

## Ideas (Feel free to add stuff here)
* Add a way to add todo list items that have a deadline.  Most todo list apps have deadlines but it only includes the day and not the time.
* (your idea here)

## Current Interested Individuals 2/5
1. [David Taylor](https://github.com/longlostbro)
* [Justin Liu](https://github.com/liukaichi)
* [Tanner Madsen]
* [Cache Staheli]
* [Amanda Fischer]
* [Nick Harrison]

{{^|
## Previously Interested Individuals
1. [David Taylor](https://github.com/longlostbro)
* Jacob Glad
* Zack Porter
* Chad Bacon
* Chao Wang
* Tanner Madsen
* Ethan Neal
* Steve Pulsipher
* Luke Dickinson
* [Tyson Decker](https://github.com/tdecker91)
* [Chris Prestwich](https://github.com/capchu)
* Michael Call
* Steven Carroll
* [Justin Liu](https://github.com/liukaichi)
* Adrian Foong
* Elizabeth Ottinger
* Dane Bartholomew
* Madison Brooks
* Nathan Tylka
* Sean Miller
* Jacob Knudsen
* [James Larsen](https://github.com/phobos2390)}}