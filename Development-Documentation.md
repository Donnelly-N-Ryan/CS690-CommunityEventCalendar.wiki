# Developer Documentation

## Tech info
- Language: C#
- Framework: .NET 10
- Data Storage: Text files (.txt)

## Project Structure
- `Program.cs`: Main entry point for the application, launches the consule UI
- `ConsuleUI.cs`: Handles all console UI interactions
- `Domain.cs`: Contains domain classes: Event, CommunityManager, CommunityMember
- `DataManager.cs`: Manages saving, updating, and deleting data from the text files

## Data Storage
All data is stored in text files. These files are ignored in the `.gitignore`

- `events.txt`: Stores all events, one event per line, with fields separated by pipe character ` | `

## Current Limitations
- Community Members are unable to register or unregister for events. They are only able to view events
- Community Managers are unable to create new members or delete members. They are only able to add, update, and delete events

## Roadmap
v1.0.0 RELEASED

v2.0.0 - Add ability to register and unregister for events

v3.0.0 - Add ability to create and delete community members