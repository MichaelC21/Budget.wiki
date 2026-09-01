# ADR 01: Use ASP.NET Core MVC on .NET 10 (LTS)

Status: **Accepted**

Date: **2026-08-31**

Deciders: **Michael Carey**

## Summary

### Issue

- This Budget app needs a language/framework chosen up front, as changing this later will require an entire rewrite of the project.
- This app/site should be made using a framework that will be supported for as long as possible.
- I want an easy way for the frontend, back nd, and API to all talk with one another.
- The framework should have a large amount of support from the community (tools, libraries, etc...).
- I would like a staticly typed language that also supports OOP.
 
### Decision
- .NET 10 with MVC using typescript and NPM for frontend packages.

## Details
1. Support window. .Net will be supported until November 14, 2028
2. Existing skill. Already confident in using .NET MVC and javascript/typescript.
3. Single deployable. Super simple to publish and deploy.
4. Server-side rendering. SEO visible pages and full HTML without having the issues with SPA.
5. Hosting flexibility. Run on IIS/Windows and containerize onto Linux later.
6. Ecosystem depth. First-party Identity, DI, configuration, logging, health checks, and OpenAPI, plus a mature NuGet and NPM ecosystem.

## Other Options
- ASP.NET Core MVC on .NET 10 (chosen)
- ASP.NET Core MVC on .NET 8
- Razor Pages on .NET 10
- Minimal APIs on .NET 10 + a React/Vite SPA
- A non-.NET stack (Next.js)