# PortfolioVSCode

A version of my portfolio styled like the VS Code editor. Each section of the site is a "file" in an explorer sidebar, sections open as editor tabs, the intro is written as a TypeScript file with line numbers, and a status bar runs along the bottom. It is aimed at developers and technical recruiters who will enjoy reading a CV laid out as a codebase.

Its meta tags point at https://abdullahioriola.vercel.app, the domain my current portfolio uses ([repo](https://github.com/Astronomox/abdullahioriola)).

## Layout

```
ABDULLAHI-PORTFOLIO
├── index.tsx          intro and call to action
├── src/
│   ├── about.ts       about me
│   ├── skills.json    skills and tools
│   ├── experience.ts  where I have built
│   ├── education.ts   education and credentials
│   └── contact.sh     contact links
├── projects/
│   ├── dermaflow.tsx
│   ├── slideiq.tsx
│   ├── dataflix.tsx
│   ├── spendwise.tsx
│   └── bizpadi.tsx
└── public/
```

## Sections

- **About me**: who I am, how I got into building, and what drives the work
- **Products, shipped and live**: featured projects with stack and links
- **Skills and tools**: languages, frameworks, databases and tooling
- **Where I have built**: roles and experience
- **Education and credentials**: Data Science at the University of Lagos, plus certifications
- **Let us build**: contact links and availability

## Features

- Explorer sidebar, tab bar and status bar in the editor style
- Syntax highlighted code blocks for the intro and section headers
- Theme toggle for the editor colours
- Open Graph and Twitter card tags with a custom `og-image.png`
- One HTML file with inline CSS and JavaScript, so it deploys anywhere

## Run it

```bash
git clone https://github.com/Astronomox/PortfolioVSCode.git
cd PortfolioVSCode
npx serve .
```

## Stack

HTML, CSS and vanilla JavaScript. Fonts are Geist, Geist Mono and Fraunces.

Built by [Abdullahi Oriola](https://github.com/Astronomox).
