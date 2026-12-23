# Krisda Likidtaveesin

**Full Stack Developer** in Nonthaburi, Thailand

I build web apps with Python and Django, from system and screen design through deployment and support. Before that, I worked on the back end of an ERP system in C#/.NET and SQL Server. I have about 3 years of experience.

[LinkedIn](https://www.linkedin.com/in/krisda-likidtaveesin-507624256)

## Selected work

These are company projects, so the source code is private.

### Sales data import system (in production)

A web app that lets users load sales data from Excel and PDF files into a database themselves.

- Built the front end and back end, including a preview page that checks data against master data before saving
- Used the Gemini API to extract purchase order data from PDFs as JSON
- Traced a decimal mismatch between Excel and the web app to its cause by inspecting the XML inside the workbook
- Deployed with PM2 and Uvicorn, and support the system in production

`Python` `Django` `SQL Server` `pandas` `Gemini API` `Tailwind CSS`

### Planning data management system (in development)

A web app where planners group master data changes into scenarios and submit them for approval.

- Designed the system and its screens, and work on both the front end and back end
- Added LDAP login and role-based permissions

`Python` `Django` `SQL Server` `LDAP`

### AI assistant for CAD model review (proof of concept)

A desktop app in which AI checks CAD models against specifications before an engineer reviews them.

- Designed the architecture, database and screens
- Limited the AI to approved tools, replaced real data with tokens before sending it to the model, and required user approval before any action in the CAD software

`Python` `FastAPI` `Electron` `MCP` `PostgreSQL`

### ERP back end (2023–2024)

- Built a shared approval module with configurable rules, used by 5–6 other modules
- Developed invoice APIs with an executive approval step
- Moved work from application loops into database queries

`C#` `.NET Framework` `SQL Server`

## Skills

| Area | Tools |
| --- | --- |
| Back end | Python, Django, FastAPI, C#, .NET Framework, pandas |
| Front end | HTML, CSS, JavaScript, Tailwind CSS, DaisyUI, Electron |
| Databases | SQL Server, PostgreSQL, MySQL, Redis |
| Deployment and tools | PM2, Uvicorn, Git, GitLab, Postman, LDAP |
| AI | Gemini API, MCP, Claude Code |

## Education

B.Eng. in Computer Engineering, Kasetsart University, Kamphaeng Saen Campus (2018–2022)

Senior project: middleware for connecting and controlling IoT devices from a web interface.
