# Badí Events Backend wiki
This seems to be a good place to put in writing the different ideas on the Badí Events Backend The requirements and things to consider in achieving them. This space should help us gain a collective concept of the how to solve these tasks.
## Requirements
The backend has several tasks to fulfill. Polling a calendar for upcoming events. It doesn’t care about the calendar. You call for the public cal, it responds with the events in a block of time asked.  So the calls are; which calendar, start time,  end time. 

Another function is to create an event. If it’s public the backend invites events@Badí.com as a guest in the calendar owned by the person creating the event. If it’s not public, backend invites the group or individuals to the event. Here the user would benefit from creating groups (another possible page that the backend should support, creating and managing groups). My issue here is do we push the user to create a calendar to have BadíCal manage or do we just leave that open to the user? All we car about is to display a calendar with public and private events relevant to a user.

What I’m calling backend or gsync is the communications with Google calendar.