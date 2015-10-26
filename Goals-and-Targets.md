# Stat Tracker

## Description

Build an application people can use to track any stats they want about themselves on a daily basis.
Your application will be made up of an API and a JavaScript single-page app.

You are going to build an application to allow users to track personal statistics about their activities. A personal statistic is a numerical record for a person in a time series by day. For example, let's say I wanted to track how many flights of stairs I walked up in a day. My last week might look like:

Date       | Flights
---------- | -------
10/19/2015 | 8
10/20/2015 | 6
10/21/2015 | 7
10/22/2015 | 6

* [ ] Users of your application can create as many different activities to track as they want. 
* [ ] They should have an easy-to-use interface to track their activities, allowing them to enter the number for the current day or any previous day.

### Deliverables
* [ ] An **AngularJS app** served from Firebase Hosting

## Normal Mode
You should allow for:
* [ ] User registration
* [ ] User login
* [ ] Creating a new activity to track
* [ ] Recording a stat for an activity for a day
* [ ] Editing a stat
* [ ] Showing a chart for an activity for any series of dates, defined by a start and stop date. The default should be the last 30 days.

### Front-End Specification

* [ ] The front-end will be a single-page app using AngularJS. The app will be served separately from the Python webserver.

* [ ] Registration and login can be on different pages than the main page (even outside of the AngularJS app) if need be.

## Hard Mode

In addition to the requirements from **Normal Mode**:

* Users should be able to record different types of stats. You can choose the types, but here are some suggestions:
  * Clicker-style stats. The UI on these should change so you have a way to increase them by one via a button click. Good for tracking things as you're doing them.
  * Time-goal stats. The stat has a beginning value, ending value, and ending date. Track as normal, but you should be able to see if you're on track to meet your goal. Examples: weight loss, building up for a long run.
  * Yes-no stats. Did I do this today? This is often called the "Seinfeld calendar" or [chain calendar](http://chaincalendar.com/about).
  * Stats on a scale instead of unbounded. Example: On a scale of 1 to 5, what's my happiness level today?

* Make sure your interface [is responsive](https://developers.google.com/web/fundamentals/layouts/rwd-fundamentals/) and works well via mobile.
