## Hi, I'm Marcel Good

I'm a software architect and hands-on technical lead, and a partner at [IdeaBlade](https://www.ideablade.com). For the past 16 years I've been designing, building and modernizing business-critical applications for clients. Over 25 years in software overall, including leading a 20+ person technology organization.

- **What I work in:** C# and .NET (ASP.NET Core), TypeScript with Angular and React, SQL Server and PostgreSQL, Microsoft Azure, CI/CD with GitHub Actions and Azure DevOps.
- **Angular from the start:** I was part of the IdeaBlade team Google engaged during the Angular 2 beta for enterprise-development feedback; IdeaBlade wrote Angular's original documentation, and we validated it by building real applications on the beta.
- **Modernization:** moving established .NET Framework, desktop and client-server applications onto modern .NET and Angular, one step at a time, with automated tests in CI.
- **AI in business applications:** we're working with clients at IdeaBlade on early-stage AI projects, and I build in public to try ideas and measure what works. I use Claude Code every day: TempHire and its React version were built with it, with me directing the work and reviewing and testing every change before it's merged. I also used it to extract IdeaBlade Validation, which I wrote by hand in three projects over several years, into a standalone library.

### Modernization showcase: [TempHire](https://github.com/Breeze/temphire.angular)

I wrote IdeaBlade's [Punch](https://github.com/IdeaBlade/Punch) framework for data-driven XAML apps (Caliburn.Micro + DevForce + Entity Framework). Its TempHire reference app started out in Silverlight and WPF. I've rewritten it as a modern line-of-business web app: **Angular 22** (standalone, zoneless, signals) with Optimus UI (the open-source fork of PrimeNG), **Breeze 3**, **ASP.NET Core 10** and **EF Core 10**. Every ported file names the file it came from, and the conversion notes map the old architecture onto the new one, so it doubles as a guide for migrating legacy .NET desktop apps to the web.

It also goes beyond the original:

- **One set of validation rules for client and server**, written once on the server and enforced in the browser as you type and again on save, with [IdeaBlade Validation](https://github.com/Breeze/ideablade-validation) (below).
- **Multi-tenant:** EF Core global query filters, with the tenant carried in the access token.
- **Modern security:** the original kept users in a table of its own; TempHire uses **ASP.NET Core Identity** with Editor and Reader roles, and the server is its own **OAuth 2.1** authorization server, built with OpenIddict. The app signs in with the Authorization Code flow and PKCE and never sees a password, and every endpoint declares who may call it.
- **Quinn, an AI assistant** that answers questions about the staffing data, built in .NET with Microsoft.Extensions.AI and an MCP server built with the MCP C# SDK, on a local Ollama model or Claude. The agent calls its tools as the signed-in user, so it only ever sees that user's company's data, and its answers stream as the model writes. The MCP server follows the MCP authorization spec, so an MCP client such as Claude Code needs nothing but the URL.
- **Quinn can also change data, with the user in control:** an editor can ask Quinn to change a person's address. The tools ask the user to pick the address and to confirm the change in the chat pane, through MCP elicitation, so the model can't pick or confirm on the user's behalf, and every answer is bound to the exact change it confirms. The tools check the role, the company and the data before asking, the change goes through the same save pipeline as the screens, and the screens showing it refresh.
- **Runs in Docker:** one image with the server and the client, and a Compose file that starts it next to SQL Server, in the Production environment over HTTPS. A script creates the passwords and certificates, and [the Docker README](https://github.com/Breeze/temphire.angular/blob/master/docker/README.md) lists what to change for a real deployment.
- **Address completion as you type,** from OpenStreetMap data through Photon, with no API key.
- **Quinn's budgets:** every answer from a paid model costs money, so usage is tracked in tokens and dollars, with daily, weekly and monthly budgets per user and per company. A usage page shows where everyone stands, and Quinn says which budget ran out and when it starts over. A typical question costs about $0.013 on Claude Sonnet 5.5. I wrote up how Quinn handles permissions, model choice and cost in [an IdeaBlade article](https://www.ideablade.com/insights/adding-an-ai-assistant-to-a-business-application/).

**The server now has a repository of its own: [temphire.server](https://github.com/Breeze/temphire.server).** It's shared by both clients as a git submodule, and its README documents the server, Quinn and the budgets.

**Now also in React: [temphire.react](https://github.com/Breeze/temphire.react).** For teams weighing a move from Angular to React, I've converted TempHire again: **React 19** with Mantine, React Router and Vite, on the same Breeze 3 and .NET server, with the same screens and behaviour. Every file names its Angular counterpart, and a guide to React for Angular developers maps the concepts side by side, from signals and dependency injection to hooks and context, with examples from both versions. It uses the React Compiler where it fits, and its README explains why the components that render Breeze entities, which change in place, are left out.

### Validation rules engine: [IdeaBlade Validation](https://github.com/Breeze/ideablade-validation)

A cross-platform rules engine for validation, in TypeScript and .NET. Most applications tie validation to their forms, so the rules for one entity end up spread across every screen that edits it, and they drift apart. IdeaBlade Validation puts the rules with the data: they live in one JSON metadata structure that the browser and the server share, and much of it comes from the server model for free (a `varchar(255)` column becomes a 255-character limit everywhere).

It isn't another Zod. Schema libraries like Zod describe the shape of a value in TypeScript code, parse untrusted input at an API boundary and infer types from it, and they're great at that. IdeaBlade Validation keeps a domain's business rules as data, shared by the browser and a .NET server, and validates live data with them continuously, up to whole entity stores and rules across entities. The two work side by side ([how they compare](https://github.com/Breeze/ideablade-validation#compared-with-zod-and-other-schema-libraries)).

- **TypeScript and .NET**, with matching implementations; a shared conformance suite runs in both the Vitest and xUnit test suites, so the two can't drift apart. The .NET library targets .NET Standard 2.0, .NET 8 and .NET 10.
- **Sync and async validators**, plugged in by name through dependency injection, and **continuous validation** of whole entity stores, so errors show wherever they matter, not only in forms.
- **No `eval`:** conditions run in a sandboxed expression interpreter that works under a strict Content Security Policy, with one grammar on both platforms.
- **Angular** (signals, reactive, template-driven and Signal Forms) and **React** (hooks) integrations, and a ready-made **Breeze 3** integration built only on public extension points, so any data layer can plug in.

TempHire uses it in both versions. It's on npm as [`ideablade-validation`](https://www.npmjs.com/package/ideablade-validation) and on NuGet as [`IdeaBlade.Validation`](https://www.nuget.org/packages/IdeaBlade.Validation), currently at version [0.4.1](https://github.com/Breeze/ideablade-validation/releases/tag/v0.4.1).

**Editing the rules: [IdeaBlade Validation Editor](https://github.com/Breeze/ideablade-validation-editor).** A desktop app, built with Electron and Angular, for writing the rules through forms instead of raw JSON, in JSON, TypeScript or C# files. It reads the application's real models from Breeze metadata and from TypeScript and C# source, explains and tests regular expressions (including where the browser and the .NET server read a pattern differently), offers code completion in conditions, and checks everything with the library itself. It also prints the rules in plain English, or exports them as PDF, one statement per rule ("Date of birth must be on or before today"), for the people who decide on the rules but don't read JSON or code. A GitHub Actions workflow tests it and builds the installers for Windows, macOS and Linux. It started as a prototype that I built in a day with Claude Code. I've since reviewed and restructured the code and kept extending it in regular releases, and it updates itself on Windows and Linux. Installers and release notes are in its [latest release](https://github.com/Breeze/ideablade-validation-editor/releases/latest).

### AI showcase: [rag-example](https://github.com/marcelgood/rag-example)

A step-by-step reference implementation in TypeScript/Node.js, where every change is measured by evals:

1. RAG over documents, with cited answers
2. Questions over a relational database (text-to-SQL)
3. Evals: graded test questions to compare each change
4. The database tools as an MCP server
5. The tool loop with the Vercel AI SDK
6. Sign-in and per-company data isolation
7. Hybrid search and re-ranking with LangChain retrievers

One result: re-ranking raised first-place retrieval accuracy from 60% to 88%, while hybrid search didn't beat plain keyword search. The measurements decided what stayed.

### AI agent at home: [Smart Thermostat agent](https://github.com/marcelgood/thermostat-agent)

20.5 °C feels colder on a windy, wet day than on a sunny one, because a thermostat measures the air but not the heat you lose to cold windows. I kept correcting mine by hand, so I built an agent that does it: every 20 minutes it checks the weather and, when needed, moves my Nest's setpoint by up to 1.5 °C. It runs in Docker on a Raspberry Pi and controls the heating in my house.

- **The model proposes, code decides:** Claude suggests an offset and explains why. Plain TypeScript limits, rounds and rate-limits it, and only that code sets the thermostat. The agent also backs off when somebody changes the temperature by hand.
- **A workflow around the agent:** a LangGraph graph handles the predictable steps, such as pausing while nobody is home, and asks Claude only when conditions have changed. An MCP server connects it to the thermostat, through Homebridge, and to the weather.
- **Evals for a question without one right answer:** 26 situations, each asked several times, show whether a prompt change keeps the answers in range and how much they vary from run to run.
- **Privacy:** the model and the weather service get a location rounded to about 1 km, never a street address.

Built in TypeScript with LangChain and Claude, and with Claude Code.

### AI for developers: [IdeaBlade docs](https://github.com/Breeze/ideablade-docs)

An MCP server that gives AI assistants such as Claude Code the current docs and code of Breeze 3, IdeaBlade Validation and TempHire. What a model remembers about Breeze mostly describes 1.x and 2.x, and IdeaBlade Validation is newer than its training, so it writes code that looks right and doesn't compile. Reading the docs pages instead fills its context: one Breeze API reference page runs to 60,000 characters. This server returns a few passages of at most 1,500 characters, each with its source and a link, and the assistant reads more only when it needs to.

- **Hybrid search** over PostgreSQL with pgvector, with embeddings made on your own machine by a local Ollama model, and optional reranking by Claude Haiku at about $0.001 a search. On 68 graded questions about Breeze 3, reranking raised the questions answered by the first passage from 43 to 56.
- **Sources kept current:** an Angular admin client adds docs sites and GitHub repositories, with or without their code, and schedules their updates, which re-embed only what changed.
- **OAuth 2.1 sign-in,** with the server as its own authorization server, so Claude Code needs nothing but the URL. A Claude Code plugin adds the skill that tells Claude to look things up before writing code.
- **One Docker container** runs it all: the server, PostgreSQL and Ollama with the model, on the CPU or an NVIDIA GPU.

Built with Claude Code, like TempHire.

### Open source

I'm part of the IdeaBlade team behind the [Breeze](https://github.com/Breeze) data management libraries, BreezeJS for JavaScript/TypeScript and BreezeSharp for .NET, used by companies around the world, including [Breeze 3](https://github.com/Breeze/breeze-client-v3), the ESM rewrite for modern TypeScript released in 2026, and the [Breeze .NET server](https://github.com/Breeze/breeze-server-v3) for ASP.NET Core and EF Core.

### Connect

[LinkedIn](https://www.linkedin.com/in/marcelgood)
