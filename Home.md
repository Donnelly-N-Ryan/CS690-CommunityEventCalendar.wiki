# Table of Contents

## Assignment 1 Requirements
- [Assigned Scenario](#Assigned-Scenario)
- [Requirements](#Requirements)

## Assignment 2 Design
- [Project Structure and Flow](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/wiki/Project-Structure-and-Flow)

## Iteration 1
### Documentation
- [User Documentation](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/wiki/User-Documentation)
- [Development Documentation](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/wiki/Development-Documentation)
- [Deployment Documentation](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/wiki/Deployment-Documentation)

### Release
- [v1.0.0](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/releases/tag/V1.0.0)


## Iteration 2
### Release
- [v2.0.0](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/releases/tag/V2.0.0)


## Iteration 3

### Release
- [v3.0.0](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/releases/tag/V3.0.0)
***



# Assigned Scenario

_A Day in the Life of Sophia_

**Morning**

Sophia checks her phone and sees a post about a weekend farmers’ market. “That sounds fun! When is it happening?” she wonders. She scrolls through old messages but can’t find the details. “I wish there was one place to check for events in my area.”

**Late Morning**

On her way to work, Sophia notices a flyer about a charity run pinned to a café bulletin board. She takes a picture but later forgets about it. “There are so many events I want to attend, but I always lose track of them,” she sighs.

**Lunch**

During lunch, a coworker tells Sophia about an upcoming art workshop. “Where can I sign up?” she asks. “I think you have to email someone,” they reply. Sophia frowns, wishing local events were easier to find and register for.

**Afternoon**

Sophia checks social media for more event details but finds outdated information. “Was this canceled? Or is it still happening?” she wonders, frustrated by the lack of clear updates.

**Evening**

As Sophia winds down for the day, she realizes how much she loves community activities but struggles to stay informed. “If there were a tool to list all local events in one place, with details and updates, it would be so much easier to participate,” she resolves.

***

# Requirements
## Business Requirement
A digital "bulletin board” that allows community members to view, sign up for, and manage local events so they can easily discover and see what is happening in their community.
## Use Case and Functional/Non-functional Requirements
- **UC1**: Local events are managed on a digital "bulletin board”
    - [FR1: Community Managers can add events](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/1)
    - [FR2: Community Managers can delete events](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/2)
    - [NFR1: Events and their details are saved persistently across app restarts](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/3)
        - Sophia loses track of events she wants to attend. Saving the events persistently allows those events to survive across app restarts 
- **UC2**: Local event details are accurate
    - [FR3: Community Managers can update event details](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/4)
    - [FR4: Community Members can see updated details for the events they are signed up for](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/5)
- **UC3**: Community Members can discover and stay informed about local events
    - [FR5: Community Members can view upcoming events](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/6)
    - [FR6: Upcoming events display a message if the user is already signed up](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/7) 
        - for example: “Cookout (REGISTERED!)”
    - [FR7: Updated events will display a message stating they were updated](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/8)
        - for example: “Parade (UPDATED!)”
- **UC4**: Community Members can manage participation in local events
    - [FR8: A Community Member can sign up for an event](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/9)
    - [FR9: A Community Member can unregister from an event](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/10)
    - [NFR2: Events a member signs up for are saved across app restarts](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/11)
        - Sophia said she loses track of community events and likely loses track of events she signed up for weeks ago. Saving the events community members sign up for across app restarts will allow members to start, stop, restart the app and not lose track of the events they signed up for in the past
- **UC5**:  Community Managers control access to application
    - [FR10: Community Managers can create new members of the community](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/12)
    - [FR11: Community Managers can delete members of the community and unregister them from any event the deleted member signed up for](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/13)
    - [NFR3: A list of current community members is stored persistently](https://github.com/Donnelly-N-Ryan/CS690-CommunityEventCalendar/issues/14) 
        - This prevents app restarts from deleting all members of the community.

## Constraints
- The UI will be console-based.
- Using dotnet version 10

## Prioritization
**High priority** issues represent the core functionality of the app that must be implemented in order for the app to be useful to Sophia. These include the FR/NFR that support listing all community events in one, central location, allow Sophia to register for local events and view the events they registered for, and allow event details to be updated.

**Medium priority** issues are prioritized as a way to improve on the core functions of the app. Initially, the app would only support manually adding users to the “database”; however, these medium priority issues will include an interface for community managers to add users directly in the app. It will also include an update system so community members can quickly see if an event was updated.

**Low priority** issues are “nice to have” features that improve the quality and usefulness of the app but are not core to its basic functions. These include community member account deletion and improvements to the UI that quickly show community members if they have already registered for an event. 

## Prototype

<img width="512" height="295" alt="unnamed" src="https://github.com/user-attachments/assets/9d4488f4-e3ae-448c-9484-e83a39af44bd" />


<img width="524" height="293" alt="unnamed-2" src="https://github.com/user-attachments/assets/fb2e5acd-f496-425c-adf6-abcf11b13418" />


<img width="937" height="430" alt="unnamed-3" src="https://github.com/user-attachments/assets/37cb410e-fe8f-47ed-8db6-d9a6901263e4" />

