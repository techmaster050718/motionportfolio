# Abhay Ojha — Portfolio

Personal developer portfolio built with **React**, **Vite**, **Tailwind CSS**, and **Framer Motion**. Showcases experience, featured projects (with an interactive stacked card showcase on desktop), skills, and contact details.

## Sections

- **Hero** — Introduction and quick links
- **About** — Background and focus areas
- **Experience** — Work history and roles
- **Projects** — Interactive project deck and detail panel
- **Skills** — Core technologies and tools
- **Contact** — Social links and contact section

## Featured Projects

| Project | Category | Links |
| --- | --- | --- |
| **Agentic RAG Assistant** *(Primary)* | Featured · AI Application | [GitHub](https://github.com/techmaster050718/Rag-assistant.git) |
| **Exam Prep Platform** | EdTech · Exam Platform | [Live Demo](https://techmaster050718.github.io/exam/) · [GitHub](https://github.com/techmaster050718/exam) |
| **FluentMind** | AI Learning Platform | [Live Demo](https://techmaster050718.github.io/Fluent_Mind/) · [GitHub](https://github.com/techmaster050718/Fluent_Mind) |
| **TechVerse** | Job Discovery Platform | [Live Demo](https://techmaster050718.github.io/TechVerse-India/) · [GitHub](https://github.com/techmaster050718/TechVerse-India) |
| **HireNova** | Recruitment Web App | [GitHub](https://github.com/techmaster050718/HireNova) |

### Latest Addition: Exam Prep Platform

A government exam preparation platform featuring **20,000+ unique objective-based questions** across different competitive exams, paired with structured revision notes in a premium, user-friendly web interface.

- **Live:** https://techmaster050718.github.io/exam/
- **Repository:** https://github.com/techmaster050718/exam

## Tech Stack

- **Framework:** React 19 + Vite 8
- **Styling:** Tailwind CSS 3 + PostCSS + Autoprefixer
- **Animations:** Framer Motion
- **Icons:** Lucide React & React Icons
- **Linting:** Oxlint

## Project Structure

```text
src/
├── components/   # Navbar, Hero, About, Experience, Projects, Skills, Contact, Footer
├── data/         # projects.js, experience.js, skills.js
├── App.jsx       # Page layout and section order
├── index.css     # Global styles and Tailwind setup
└── main.jsx      # Entry point
```

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linter
npm run lint
```

## Updating Projects

Add or edit entries in [`src/data/projects.js`](src/data/projects.js). Each entry supports:

```js
{
  id: 'unique-id',
  title: 'Project Title',
  category: 'Category Label',
  description: 'Short description shown on the card and details panel.',
  tech: ['Tech 1', 'Tech 2'],
  live: 'https://...',   // Optional live demo URL (leave '' to hide)
  github: 'https://...', // Repository URL
  featured: false,       // Optional highlight badge
}
```
