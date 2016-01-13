This would be a continuation of a project started last semester in CS360. We started a Social Networking WebApp that works around Geolocation as a primary feature. We already created a barebones version of the app using a combination of React.js, Node.js, and Mongodb.

We didn't like React.js as a framework for this project (it was required in 360 last semester). We would be rebuilding the existing app from the ground up using either Angular or Angular2. We would like to consider a new database framework as well.

Monetization of the app will be attempted once a substantial product is ready. The team will decide from the beginning how project ownership will work after the class ends and how profits would be distributed in the event any are made.

A summation of the existing React.js app and our intended feature list is listed below. 


# Geolocation Profiler

GeoProfile is a social networking app designed specifically for information that is relevant to your physical location. Looking for some buddies to play soccer with? Go to the nearest park and drop a cache with tag "Soccer" and a short message "Looking for some buddies to play Saturday mornings 7~10am." You will be able to search other caches nearby that have the "Soccer" tag registered to their profile. In the future, we plan to implement a messaging system, so you could shoot each other anonymous messages to coordinate a game.

Our goal is to build a social networking app that helps people be more physically aware of the people in their close proximity. Independent employment, dating, special interest get-togethers, study buddies, etc. All of these could potentially benefit from a geolocation targeted networking app. 

<b>Dashboard:</b>
<img src="https://cloud.githubusercontent.com/assets/7663484/11719796/9bb0b4f0-9f19-11e5-8ce9-e80f18aa02c3.png" style="max-width: 800px" />
(The color scheme on this with the tons of white space and bright blue backgrounds needs to be reworked)

The dashboard gives you a collapsible tag summary for any tag that you have registered to your profile. It will start empty until you add tags to your profile. When a tag is expanded, it will find all matching tags that were posted by other users within a 5km radius. Tags are re-orderable and removable from the dashboard.

Before your tags will show up for other users on this page, you need to cache your profile at the location where you want the results to appear. If you add a cache, all of your tags will be discoverable in range of that cache. If you do not want to be discoverable at a location, do not cache yourself there. All cached information is anonymous using the username registered to your account.

<b>Profile:</b>
<img src="https://cloud.githubusercontent.com/assets/7663484/11719851/d5dcef22-9f19-11e5-8c5b-a34f91ec23db.png" style="max-width: 800px" />

The profile lets you view, add, and remove your tags and caches. All tags require a short message. Your message will display in other user's search results when they are within range of one of your cached profiles.

Profile nicknames can be assigned to your caches to help you remember which cache is for which location (placeholder until we could implement google maps in the profile page).

The tags registered in this screenshot were all cached in our CS360 classroom at BYU campus, so anyone who registers one of these tags would see these in their dashboard if they access the website within a 5km radius of the classroom.

## Future Features
<ul>
  <li>Customizable proximity radius (per tag)</li>
  <li>Anonymous private messaging + Inbox (to contact tagAuthors for detailed communication)</li>
  <li>Responsive design for mobile devices</li>
  <li>A companion smartphone app that queries the database as you move and will vibrate your phone as needed</li>
  <li>A "Sponsored" tag category for local advertisers</li>
  <li>Limitations on tag message length (keep things simple and quick)</li>
  <li>Tag suggestions (help user pick a similar tag with more hits)</li>
  <li>Mark search results as old, so they don't show up again in your feed</li>
  <li>Favorite search results</li>
  <li>Tag-combination searches (i.e. Only search people with multiple tags)</li>
  <li>Google maps showing cached locations in user profile</li>
  <li>Facebook/Twitter/Other social media logins + integration</li>
  <li>Means to filter out adult/inappropriate/spam content</li>
  <li>Report users for bad behavior</li>
</ul>


##Interested Persons

1. [Curt Merrell] (https://github.com/csmerrell)
2. Aaron Monson
3. Aaron Sheffield
* (Add your name here)