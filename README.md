# SunDevil Hobbies — Service-Oriented Sports Card Collection Application

SunDevil Hobbies is a collaborative web application developed
as an Arizona State University CSE 445 Distributed Software
Development project in Spring 2026.

The application was designed to help users manage and analyze
sports card collections through integrated web services,
collection management functionality, market price retrieval,
rarity classification, and administrative account management.

The project was completed by a three-person team across two
development phases, progressing from individually developed
services and reusable components to an integrated web
application deployed to a university-hosted environment.

My individual contributions focused on REST API development,
XML data management, reusable C# class libraries, password
hashing, application lifecycle management, administrative
account management, and component-level functional testing.

**Project Type:** Collaborative academic software engineering project

**Team Size:** 3 developers

**Technology Stack:** C#, .NET Framework, ASP.NET Web Forms,
ASP.NET Web API, REST, SOAP, WCF, XML, JSON

**Repository Type:** Technical portfolio case study. Original
academic source code and coursework deliverables are not included.

## Technical Highlights

My individual contributions included:

- Developed a RESTful collectible rarity classification service
  using C# and ASP.NET Web API.
- Implemented XML parsing, composite record identification,
  frequency aggregation, and classification logic.
- Developed a reusable .NET class library for salted SHA-256
  password hashing.
- Integrated the hashing library into administrative account
  creation and password-reset workflows.
- Designed and implemented the complete Staff Dashboard,
  including frontend controls and C# server-side logic.
- Implemented account CRUD operations and role changes across
  separate XML-based data stores.
- Developed application startup initialization and diagnostic
  reporting functionality.
- Created three interactive TryIt interfaces to independently
  exercise services and reusable components.
- Integrated individually developed components into a
  collaborative, deployed web application.

## Project Overview

SunDevil Hobbies allows users to manage personal sports card
collections and retrieve information about their collectibles.

The completed team application supports:

- User registration and login.
- Personal sports card collection management.
- Adding and removing collectible items.
- Individual and collection-wide market price retrieval.
- Collection summary statistics.
- Collectible rarity classification.
- Member and staff account functionality.
- Administrative account management.
- Password-reset workflows.

The application integrates independently developed services
and reusable components into a shared web interface.

### Application Homepage

The application homepage provides an overview of the integrated
web application, its services, reusable components, and available
functional testing interfaces.

The screenshot below highlights my individual contributions
within the completed team application:

- Reusable password hashing class library.
- Application startup and diagnostic functionality.
- Collectible uniqueness REST service.
- Staff Dashboard and administrative account management.

![SunDevil Hobbies homepage highlighting individual contributions](assets/Homepage-PersonalContributions-Only.webp)

The screenshot has been edited to display only my individual
contributions and remove account credentials and other team
members' identifying information.

## Technologies

### Technologies Used in My Individual Contributions

- C#
- .NET Framework
- ASP.NET Web Forms
- ASP.NET Web API
- REST APIs
- HTTP
- XML
- JSON
- Newtonsoft.Json
- HTML
- CSS
- .NET class libraries and DLLs
- SHA-256 hashing
- Cryptographic random number generation
- Visual Studio

### Additional Technologies Used in the Team Application

- Windows Communication Foundation (WCF)
- SOAP web services
- WSDL
- ASP.NET Forms Authentication
- HTTP cookies
- External API integration
- Bootstrap

### Software Engineering Concepts

- Service-oriented architecture.
- Client-server communication.
- Reusable software components.
- Server-side application development.
- XML-based persistent data storage.
- CRUD operations.
- Input validation and error handling.
- Application lifecycle event handling.
- Component-level functional testing.
- Collaborative software integration.

## System Architecture

The application uses a service-oriented architecture that
integrates a web application with independently developed
services, reusable components, and XML-based data storage.

The following diagram provides a conceptual overview of the
completed team application.

```mermaid
flowchart TD
    U["Members and Staff"] --> W["ASP.NET Web Forms Application"]

    subgraph Services["Web Services"]
        R["Collectible Rarity REST Service"]
        P["Pricing Web Service"]
        C["Collection Data Service"]
    end

    W <-->|HTTP / JSON| R
    W <-->|Web Service Requests| P
    W <-->|Web Service Requests| C

    W --> H["Password Hashing Class Library"]
    W --> A["Application Lifecycle Components"]

    W <--> X[("XML-Based Data Storage")]
    R --> X
    C <--> X

    P <-->|External API| E["Market Pricing Data"]
```

The collectible rarity service, password hashing library,
application startup diagnostics, and Staff Dashboard were
my individual contributions.

The pricing service, collection management functionality,
and other shared application components were developed
by my teammates.

## Individual Contributions

### 1. Collectible Uniqueness REST Service

I developed a RESTful web service that evaluates the
frequency of collectible items within the application's
stored user collections and returns a rarity classification.

The service was implemented using C# and ASP.NET Web API.

Its primary responsibilities include:

- Receiving collectible search requests through HTTP.
- Retrieving and parsing XML-based collection data.
- Identifying matching collectible records.
- Distinguishing different versions of collectibles that
  share the same name.
- Aggregating matching collection frequencies.
- Assigning rarity classifications.
- Returning structured JSON results.

The service uses composite identifiers to distinguish
different versions of the same collectible.

C# collections and dictionaries support identification
of matching records, aggregation of frequencies, and
mapping collectible records to their corresponding
rarity classifications.

The service also incorporates case-insensitive matching
and handling for searches that do not return matching
collectibles.

Rarity classifications are based on the application's
stored collection data rather than worldwide collectible
availability or official market rarity.

#### Technical Concepts Demonstrated

- REST API development.
- ASP.NET Web API controllers.
- HTTP GET requests and query parameters.
- XML document parsing and traversal.
- Composite record identification.
- C# collections and dictionaries.
- Frequency aggregation.
- Conditional classification logic.
- JSON-based service responses.
- Integration with independently developed data sources.

#### Service Testing Interface

I developed a dedicated TryIt interface to independently
exercise the service and display its returned classifications.

The interface accepts user input, submits an HTTP request,
deserializes the JSON response, and formats the resulting
rarity information for display.

![Collectible uniqueness service demonstration](assets/Uniqueness-Service-TryIt.webp)

#### Integration with the Member Dashboard

The service was integrated into the completed Member
Dashboard, allowing collectible rarity classifications
to be displayed alongside collection information and
market prices.

![Member Dashboard with integrated rarity classifications](assets/Member-Dashboard.webp)

The Member Dashboard and its collection management and
pricing functionality were developed by my teammates.

My individual contribution to this interface was the
backend REST service that supplies the displayed rarity
classifications.

This integration required my service to operate with
collection data maintained by another independently
developed component.

### 2. Reusable Password Hashing Class Library

I developed a reusable C# class library that provides
password hashing and salt-generation functionality.

The library was compiled into a DLL and integrated into
the shared application so that multiple components could
use consistent password hashing functionality.

The library implements:

- SHA-256 password hashing.
- Cryptographically generated random salts.
- 256-bit salt generation.
- Base64 salt representation.
- Hexadecimal hash representation.
- Reusable methods supporting password creation and
  verification.

Instead of storing original passwords, the application
stores password hashes and their associated salts.

The library supports password verification by allowing
application components to reproduce a hash using a
provided password and its stored salt.

#### Application Integration

The reusable library supports functionality across the
completed application, including:

- Account registration.
- Administrative account creation.
- Credential verification.
- Password-reset workflows.

I directly integrated the library into my Staff Dashboard
implementation for account creation and password resets.

Other team components also consume the shared library.

#### Technical Concepts Demonstrated

- Reusable .NET class library development.
- DLL compilation and integration.
- Cryptographic hashing.
- Random salt generation.
- Byte-array processing.
- String encoding and representation.
- Credential verification concepts.
- Shared component reuse.

#### Password Hashing Testing Interface

I developed an interactive TryIt interface to demonstrate
salt generation, password hashing, and verification.

The interface allows a user to generate a salted password
hash and subsequently verify either matching or
non-matching password input.

![Password hashing and verification demonstration](assets/Password-Hashing-TryIt.webp)

### 3. Application Lifecycle and Startup Diagnostics

I implemented application startup functionality using
the ASP.NET application lifecycle.

The startup component initializes application-level
information and checks whether expected XML data files
are available.

The implementation supports:

- Application-level state initialization.
- Application identification.
- Startup timestamp tracking.
- XML file existence checks.
- System status reporting.
- Diagnostic information retrieval.

The startup checks were extended within the integrated
application to account for both member and staff data
files.

This component provides a basic mechanism for examining
application initialization and data-file availability.

#### Technical Concepts Demonstrated

- ASP.NET application lifecycle events.
- Application-level state management.
- File-system operations.
- XML data-file validation.
- Startup diagnostics.
- Server-side event handling.

#### Application State Testing Interface

I created a TryIt interface that retrieves and displays
application-level diagnostic information.

![Application startup diagnostics demonstration](assets/Application-State-TryIt.webp)

### 4. Staff Dashboard and Account Administration

I independently designed and developed the complete
Staff Dashboard, including its user interface,
ASP.NET Web Forms controls, C# server-side event handlers,
input validation, and XML-based account management logic.

The dashboard provides five primary administrative
account-management workflows.

![Staff Dashboard](assets/Staff-Dashboard.webp)

#### Retrieve Existing Users

Staff can retrieve existing member and staff accounts
and select an account to view associated information.

The implementation retrieves and combines account
information from separate XML-based data stores.

#### Create User Accounts

Staff can create new member or staff accounts.

The account creation workflow incorporates:

- Required-field validation.
- Account-role validation.
- Duplicate username detection.
- Unique account identifier generation.
- Password salt generation and hashing.
- XML record creation.
- Persistent account storage.
- User-facing success and error messages.

Duplicate username checks examine both account data
stores to prevent conflicting account identifiers.

#### Update User Accounts

Staff can modify existing account information,
including usernames, email addresses, and account roles.

The implementation validates supplied information and
checks for username conflicts before applying updates.

It also supports updating account details without
requiring the username to be changed.

#### Account Role Changes

Member and staff accounts are maintained in separate
XML-based data stores.

Changing an account's role therefore requires moving
its account information between the corresponding
data stores.

I implemented the associated record retrieval,
modification, removal, and creation logic needed
to support these role-change workflows.

This required coordinating updates across multiple
persistent XML documents rather than modifying only
a displayed role attribute.

#### Delete User Accounts

Staff can locate and remove existing member or staff
accounts.

The implementation searches the appropriate data
stores, removes the matching account record, and
persists the updated XML document.

#### Reset Passwords

Staff can generate temporary replacement passwords
for existing accounts.

The password-reset workflow integrates the reusable
hashing library to generate a new salt and password
hash before updating the stored account information.

#### Technical Concepts Demonstrated

- ASP.NET Web Forms development.
- C# code-behind development.
- Server-side event handling.
- Administrative user-interface development.
- CRUD operations.
- XML document creation and modification.
- Persistent account management.
- Cross-file duplicate detection.
- Account-role management.
- Reusable class library integration.
- Input validation and error reporting.

## XML-Based Data Management

Unlike a relational database-backed application,
SunDevil Hobbies uses XML documents for persistent
application data.

The team application stores information related to:

- User accounts.
- Account roles.
- Password hashes and salts.
- Sports card collections.
- Collectible information.
- Collection values.

My individual contributions required reading, creating,
modifying, and saving XML documents.

The collectible uniqueness service reads existing
collection data to produce rarity classifications.

The Staff Dashboard performs account management
operations across separate member and staff records.

These implementations demonstrate working with
structured hierarchical data and maintaining
persistent application state without a traditional
relational database.

## Service-Oriented Development and Integration

The project was developed across two phases.

### Phase 1 — Individual Component Development

I developed and independently exercised:

- The collectible uniqueness REST service.
- The reusable password hashing class library.
- Application startup and diagnostic functionality.
- Interactive TryIt interfaces for each component.

This phase focused on developing individually functional
services and reusable software components before
integrating them into the shared application.

### Phase 2 — Team Application Integration

The individually developed components were integrated
into the completed SunDevil Hobbies application.

During this phase, I also independently developed the
Staff Dashboard and administrative account-management
workflows.

Integration involved connecting my contributions with
the team's existing registration, login, collection
management, and service infrastructure.

My REST service was consumed by the Member Dashboard,
while the reusable hashing library supported account
functionality across multiple application components.

The completed application was deployed to the
university-hosted web application environment.

## Testing and Debugging

I developed three interactive TryIt interfaces to
independently evaluate my services and reusable
components.

These interfaces supported functional verification
before and after integration into the shared application.

Testing and debugging included examining:

- Valid and invalid service input.
- Collectible matching and rarity classification results.
- JSON service responses.
- Password hashing and verification behavior.
- Application startup status.
- Account creation and modification.
- Duplicate username handling.
- Account-role changes.
- Account deletion.
- Password-reset functionality.
- Integration between independently developed components.

The TryIt interfaces provide interactive functional
testing rather than an automated unit testing framework.

## Team Contributions

SunDevil Hobbies was developed by a three-person team.

| Application Area | Development Responsibility |
| --- | --- |
| Collectible uniqueness REST service | My individual contribution |
| Password hashing class library | My individual contribution |
| Application startup diagnostics | My individual contribution |
| Staff Dashboard and administrative account management | My individual contribution |
| TryIt interfaces for my components | My individual contribution |
| Market pricing service | Teammate contribution |
| Collection data service | Teammate contribution |
| Member Dashboard and collection management | Teammate contributions |
| Registration and CAPTCHA controls | Teammate contribution |
| Shared login and cookie functionality | Team application components |
| Application integration and deployment | Collaborative effort |

My role focused on developing independent services
and reusable components, implementing administrative
functionality, and integrating those contributions
into the shared application.

## Engineering Skills Demonstrated

### Backend and Service Development

- C# application development.
- ASP.NET Web API.
- REST API development.
- HTTP request and response handling.
- JSON serialization and deserialization.
- Service-oriented architecture.
- Client-server communication.
- Service consumption and integration.

### Application Development

- ASP.NET Web Forms.
- Server-side event handling.
- Code-behind implementation.
- Administrative interface development.
- Account management workflows.
- Input validation and user feedback.

### Data Management

- XML document parsing and traversal.
- Structured hierarchical data management.
- XML document creation and modification.
- CRUD operations.
- Composite record identification.
- Frequency aggregation.
- Cross-file data validation.

### Reusable Software Components

- .NET class library development.
- DLL integration.
- Password hashing.
- Cryptographic salt generation.
- Shared component reuse.
- Application lifecycle management.

### Software Engineering and Collaboration

- Collaborative software development.
- Independent component implementation.
- Component-level functional testing.
- Service integration testing.
- Debugging across application components.
- Integration of independently developed functionality.
- Deployment to a shared hosted environment.

## What I Learned

SunDevil Hobbies strengthened my understanding of
distributed software development and the integration
of independently developed services and components.

Unlike my individual full-stack projects, this project
required developing functionality that could operate
with data structures and application components
maintained by other developers.

Developing a reusable class library also reinforced
the value of separating common application logic into
components that can be consumed across multiple
application workflows.

The project provided practical experience with service
communication, XML-based data persistence, server-side
application development, account administration,
and collaborative software integration.

## Project Information

| Category | Details |
| --- | --- |
| University | Arizona State University |
| Course | CSE 445 — Distributed Software Development |
| Semester | Spring 2026 |
| Project Type | Collaborative Academic Software Engineering Project |
| Team Size | 3 Developers |
| Development Phases | Individual Component Development and Team Integration |
| Application Type | Service-Oriented Web Application |
| My Development Scope | REST Services, Reusable Components, Administrative Functionality, Testing, and Integration |

## Source Code Availability

The original source code and academic deliverables
remain private because this application was developed
as collaborative university coursework.

This public repository documents the completed
application's functionality, technologies, high-level
architecture, and my individual technical contributions
without publishing the original coursework solution
or my teammates' source code.
