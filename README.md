# Ryan Lopez

Software architect. Been writing .NET since before it was called .NET Core.

I work mostly on the hard parts of enterprise systems — the ones that have been running for 15 years and need to keep running while you modernize them. My current obsession is the Strangler Fig pattern done properly: not as a rewrite dressed up in fancy language, but as a genuine incremental extraction where the legacy system and the new one coexist until they don't have to anymore.

Right now I'm mid-migration on a high-volume Australian eCommerce platform — pulling apart a legacy ASP.NET Web Forms + ConnectedBusiness ERP monolith into .NET 10 microservices, with a real-time CDC pipeline bridging the on-premise warehouse data to Azure. Also built an MCP server on top of the data warehouse so the ops team can query it in plain English instead of writing SQL.

### What I actually work with

**.NET ecosystem** — C#, ASP.NET Core, MediatR, Entity Framework, ServiceStack. I've been around long enough to have written production WCF services and I'm not proud of it.

**Frontend** — Next.js + TypeScript these days. React when it makes sense. I've lived through enough framework cycles to be skeptical of new ones until they've been in production for a few years.

**Cloud + data** — Azure (ADF, Data Factory, AI Studio), Docker, SQL Server, Redis. CDC-based sync for anything that needs to move data between on-prem and cloud without a big-bang cutover.

**AI integration** — Claude API, MCP servers, Python for the parts where Python makes more sense than C#.

### On the repos

Everything here is private — client work, employer systems, production code. If you're a recruiter or potential client looking for code samples, my [portfolio site](https://ryanlopez.dev) breaks down the actual projects in detail, including architecture decisions and what I'd do differently.

If you want to talk architecture, I'm at inquire@ryanlopez.dev.

---

[LinkedIn](https://www.linkedin.com/in/alvinryanlopez/) · Philippines
