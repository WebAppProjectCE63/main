# Event Management Web App

A web app where people can create events, join them and review each other afterwards. Hosts manage participant lists with a waiting list, and everyone receives in-app notifications. Built with **ASP.NET Core MVC (.NET 10)**, **Entity Framework Core** and **SQL Server**.

Final project for the **Web Application** course, Computer Engineering, KMITL (academic year 2025), built by a team of 5.

<!-- TODO: add screenshots, e.g. docs/images/home.png, docs/images/manage.png -->

## Features

- **Accounts:** sign up, log in, and a profile page with privacy settings (private account, show or hide email, joined events, hosted events). Profile pictures are uploaded to imgbb.
- **Events:** create and edit events with a cover image, tags, start and end times, a registration deadline, a maximum number of participants and a waiting-list size. The home page lets users search events and filter them by tag.
- **Joining:** join or cancel an event. When the event is full, new users go on the waiting list.
- **Host tools:** manage participants (remove them, or promote someone from the waiting list), open or close registration, view the participant list, and delete the event.
- **Reviews:** after an event ends, participants and the host can rate and review each other, optionally anonymously.
- **Notifications:** an in-app notification center with an unread badge that updates by polling, and event cards that refresh their status live without reloading the page.
- **Background job:** a hosted service (`EventCleanupService`) closes registration automatically just before each event starts.

## Tech stack

ASP.NET Core MVC · C# · Entity Framework Core · SQL Server (LocalDB) · Razor views · vanilla JavaScript (fetch polling)

## Project structure

```
WebApplicationProject/
├── Controllers/   Account, Event, Home, Notification, Profile, Review
├── Models/        User, Event, EventParticipation, Review, Notification, ...
├── Data/          ApplicationDbContext, MockDB (demo seed data)
├── Services/      NotificationService, EventCleanupService (background job)
├── Views/         Razor views per controller
└── wwwroot/       CSS and JavaScript per page
```

## Run locally

Requirements: Visual Studio 2026 (or the .NET 10 SDK) and SQL Server LocalDB.

1. Open `WebApplicationProject.slnx` in Visual Studio.
2. Create the database. In **Tools → NuGet Package Manager → Package Manager Console**, run:
   ```
   Add-Migration InitialDB
   Update-Database
   ```
3. *(Optional, for image upload)* Set an [imgbb](https://api.imgbb.com/) API key without committing it:
   ```sh
   cd WebApplicationProject
   dotnet user-secrets init
   dotnet user-secrets set "ImgBB:ApiKey" "<your-key>"
   ```
4. Run the project, then open `/Home/SeedMockData` once to load the demo users and events.
5. Log in as a demo user, for example `somchai@test.com` with password `123`.

## Team and my role

This was a team project with 5 members, using a branch-per-feature and pull-request workflow (120+ PRs).

**My contributions (66 commits):**
- **Notification system:** `NotificationService`, the notification center, and links from a notification to its event's participant view
- **Responsive design:** made every page work on mobile
- **Code clean-up:** removed inline CSS, cleaned up the controllers and comments, and reviewed and merged pull requests

## Known limitations

This is a course project, not production code:
- Passwords are stored in plain text. The fix is ASP.NET Core Identity or a password hasher.
- `/Home/SeedMockData` and `/Home/ClearDatabase` are open GET endpoints meant for demos. They should be removed or restricted to development.
- Live updates use polling. SignalR would be the production choice.
