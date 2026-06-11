# The Project
Viral Impact is a serious game designed to help people with mild intellectual disabilities improve their social interaction skills with other people on the internet. The goal of this project was to build a complete backend infrastructure that could support the game on one end and give researchers and caretakers a way to monitor player progress on the other.

[Viral Impact Trailer](https://youtu.be/i22y__4RQJY?si=VN8d1h9FLeTmon8b)

This meant building two things: a REST API that the Unity game could talk to, and a web dashboard that staff could use to view the collected data. On top of that, the game needed multilingual support, meaning all in-game dialogue had to be managed and served from a central database.

## The Backend API
The API was built using ASP.NET Core Minimal APIs and serves as the central hub for everything. It handles two very different clients, the Unity game and the Blazor dashboard, each with their own rules around what they can access and from where.

To keep the two clients separated at the network level, separate CORS policies were set up. The Unity game has its own policy with specific allowed origins, while the dashboard uses a more open policy suited for a web client. Every endpoint group is explicitly assigned one of these policies.
<img width="1200" height="350" alt="diagram" src="https://github.com/user-attachments/assets/945353c4-f34e-4836-910f-79276ddfae12" />
<img width="1200" height="350" alt="image" src="https://github.com/user-attachments/assets/e38b528f-d66e-40de-8b8f-5ef136238f71" />
<img width="973" height="456" alt="image" src="https://github.com/user-attachments/assets/e38b528f-d66e-40de-8b8f-5ef136238f71" />


## Authentication & Authorization
One of the more interesting challenges was handling two completely different types of users in the same application, being game players and staff members (caretakers, scientists, admins).

Game players use full ASP.NET Core Identity, while staff use a separate, lighter Identity setup with their own database context and prefixed table names to avoid collisions. Getting both Identity pipelines to coexist in the same application without conflicting in the dependency injection system took some careful setup.

Once a staff member logs in, they receive a JWT token that encodes their role and group assignment. This token is then used throughout the dashboard to determine what data they're allowed to see, caretakers only see their own group's players, while admins and scientists have full visibility.

<img width="1200" height="163" alt="diagram_login" src="https://github.com/user-attachments/assets/3fbfc954-a509-4087-bff8-606703b359ac" />



## Database & Migrations
The project uses three separate database contexts, one for game players and game data, one for staff accounts, and one for localization entries. Each has its own migration history.

Most of the tricky moments in this project happened here. The localization table went through several redesigns, and at one point a migration EF Core generated automatically turned out to be invalid for SQL Server, it tried to add an identity annotation to an existing column using ALTER COLUMN, which SQL Server simply doesn't support. The fix was to manually rewrite the migration to drop and recreate the table entirely.

Another issue came from SQL Server's case-insensitive collation conflicting with .NET's case-sensitive string comparisons during the localization import, which caused duplicate key violations that weren't obvious at first. Once diagnosed, the fix was straightforward.

<img width="1100" height="458" alt="diagram_dbcontext" src="https://github.com/user-attachments/assets/1df84b2a-bc39-4f7c-a803-5f64a96458fe" />


## Localization Pipeline
The game's dialogue is stored in XLIFF 2.0 files, one per language. On every startup, the API parses these files, extracts all dialogue entries, and imports them into the database, clearing the previous entries for that language first to stay idempotent.

The dashboard can then request all entries for a given language in a single call, receiving a flat dictionary of groupId.unitId → text. This dictionary is used client-side to resolve all dialogue keys in a conversation into readable text, with a language switcher that reloads the dictionary live.

XLIFF Entry Example:

<group id="431e39289a352b442aca9c76a901fcf3" name="AC">

      <unit id="1721570562822145" name="AC-1-npc" xml:space="preserve">

        <segment>

          <source>Go away!</source>

          <target>Ga weg!</target>

        </segment>

      </unit>


## Blazor Dashboard
The dashboard is a Blazor WebAssembly application that runs entirely in the browser with no server component. It connects to the API using a stored JWT token and renders player data on the client side.

The authentication flow is handled manually with no third-party packages. The token is stored in the browser's localStorage, parsed client-side to extract claims, and used to drive both the auth state and the role-based routing. Admins and scientists land on a full user list with group filtering; caretakers are sent directly to a pre-filtered view of their own group.

The most involved page is the player detail view, which shows game statistics and a full conversation history. Conversations are displayed as a chat-style dialogue transcript, with all player choices visible and the selected one highlighted. The localization dictionary resolves every dialogue key into real text in the selected language.

[Dashboard Video](https://youtu.be/3fPyTy_vAwY?si=Ql2LVZ6BBzyazxTP)


## Deployment
Both the API and the dashboard are hosted on MonsterASP.net, a free ASP.NET hosting provider. The API deploys as a standard ASP.NET Core application with startup migrations running automatically on each deploy.

The dashboard, being a Blazor WASM app, required a specific deployment structure. The SDK generates a web.config that registers the correct MIME types for WebAssembly files and sets up URL rewrite rules for SPA routing. Getting this structure right on the host was the last hurdle before the dashboard was fully functional.

## Wrap-up
The project ended up covering a lot more ground than initially expected, from database schema design and migration issues to JWT auth, localization pipelines, and deploying a WebAssembly frontend. The biggest recurring theme was trying to add a functionality, then finding out there are much more steps and challenges than originally expected.

The end result is a fully deployed system: a Unity game client submitting telemetry, a live API processing and storing that data, and a web dashboard where staff can log in and review player activity with full dialogue transcripts in multiple languages.