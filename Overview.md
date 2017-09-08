# Project Description

***

## Prerequisites 
### Tools
Visual Studio 2017 - Possibly Enterprise Edition

ReSharper [Ultimate] is optionnal

### Branching
Normally, the Dev Branch must be the development branch.

### Naming Convention
Standard .NET Convention, most of the projects will use the namespace Workstation

## Global Structures
### Explanation
Workstation project is an open-source collaborative tool - developped first on educationnal and training purposes - oriented towards a .NET structure - extended to mobile devices. 

As very briefly explained in the readme.md, two major structures.

Clients:
* ASP.NET [MVC] mainly Razor engine, and SignalR
* UWP project for Windows 10 Development
* Android / iOS clients

Servers:
* ASP.NET Core 1.0 for the authentication system
* ASP.NET MVC Razor for the administration side (unlimited access unlike the Administrations on the client side)
* WCF for the main service(s)
* Windows Services for database maintenance

### (Planned) Features
* Information, document, project sharing via multiple platforms - Mobile / Browser / Application
* Communications between users (real-time // mailing)
* One-time connected user, meaning the accounts should be connected once at the time (no duplicata).
* Collaboration through versioning and so on.
* Many others...