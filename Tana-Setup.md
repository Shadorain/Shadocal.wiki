To use this Shadocal effectively in Tana we will make use of the `Make API Request` command that
is available on both the free and paid plans of Tana.

# My Setup

> All commands shown here are buttons on their respective supertags.

## Journaling Settings

The best setup I found is to first have these Journaling settings to have Weeks and Months as well being tracked with their own supertags:
![image](https://github.com/user-attachments/assets/94bfeace-d8ee-4d5f-be2f-9a5c14e5988c)

## Event Setup

I have multiple event types but they all stem from the root #event supertag.  
As long as you add this command to the root, it will add it to all event types.

### Supertag & Fields

My #event tag looks like this:
![image](https://github.com/user-attachments/assets/fba6a1f3-b255-4a56-99bd-d98eedf3a587)

Many of these fields are used by Shadocal, sadly this isn't configurable yet.  
The two required fields though are `Event ID` and `Calendar ID` which is how you will be able to sync this event with your Google Calendar again.

### Command

The command on my #event tag is:
![image](https://github.com/user-attachments/assets/572b4ff3-279b-4c01-85f1-167bdd673903)

This calls our Shadocal instance using the GET API URL sending the event and calendar IDs to replace this event with the updated Google calendar event.

## Day Setup

The #day tag is responsible for organizing the meetings for this day. The way I like it is to have 2 separate basic fields on my day tag that are for Google calendar events and just Tana events I add (this also is easier to process and not lose my own Tana events).

### Command

The command on my #day tag is:
![image](https://github.com/user-attachments/assets/2559fcfd-ce37-43aa-ba4b-bacae59522bd)

This requests out to Shadocal this time with the LIST API URL, sending a payload with the start date as whatever the day is this is being run on.  
The events are dumped in my `Calendar Events` replacing any previous contents there.

## Week Setup

Finally, my #week tag is responsible for ensuring every #day in the week is created and then for going through each #day and running the command shown above on it.

### Commands

How I ensure all #day's exist is a bit hacky but it works until a future solution is found or implemented by Tana:
![image](https://github.com/user-attachments/assets/54842fc4-c44b-418e-bb4d-f2cdd69c9444)

Be sure to put these in a `Run commands in parallel` command type.  
The first 3 in the list are expanded to give you the gist of how it should be done. The rest follow the same logic.

This is the main command that puts it all together. Be sure to copy the command you made on the #day tag and put it in here in the `Command to run` slot:
![image](https://github.com/user-attachments/assets/37d17359-2046-4d36-a378-3a1685c23b7d)

This loops over all day pages and invokes their command to get all events for the week.

## Closing

Hopefully this is a helpful example for how you can use Shadocal.  
Of course there are many more ways to do this, but this is the way that best suites me.