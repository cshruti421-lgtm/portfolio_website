# 🚀 Portfolio Website

<p align="center"><img src="./assests/images/hero.gif" alt="Portfolio Website Hero" width="600"></p>

## Short Description
Presenting a cutting-edge, responsive, and dynamic personal portfolio website engineered to captivate and showcase a developer's expertise, projects, and professional journey. This fully static, performant site leverages modern web technologies to deliver an engaging user experience, complete with an automated CI/CD pipeline for seamless deployment.

## ✨ Key Features
*   **Dynamic Content Management:** Easily update skills and projects via `skills.json` and `projects.json`, ensuring your portfolio stays fresh without touching a line of HTML.
*   **Immersive User Interface:** Experience interactive elements and a captivating design, enhanced by libraries like Particles.js for visual flair.
*   **Dedicated Showcase Sections:** Navigate through well-structured sections for "Experience", "Projects", and a comprehensive "About" page, offering a clear narrative of your professional growth.
*   **Integrated Resume Download:** Provide instant access to your professional resume with a direct download link.
*   **Automated CI/CD:** Benefit from a robust GitHub Actions workflow (`ci-cd.yml`) that automates testing and deployment, guaranteeing continuous delivery and reliability.
*   **Custom 404 Page:** A branded and user-friendly custom 404 error page ensures a smooth experience, even if a link is broken.
*   **Fully Responsive Design:** Optimized for all devices, from desktops to smartphones, ensuring your portfolio looks stunning everywhere.

## Who is this for?
This project is ideal for:
*   **Software Developers** looking for a polished, ready-to-deploy template for their personal portfolio.
*   **Job Seekers** aiming to make a strong impression on recruiters and potential employers.
*   **Tech Enthusiasts** who want to showcase their projects and skills in a professional and engaging manner.
*   **Anyone** interested in a modern, static site architecture with CI/CD integration.

## Technology Stack & Architecture
This portfolio is built with a focus on simplicity, performance, and maintainability, utilizing a powerful combination of frontend technologies and modern DevOps practices:

*   **Frontend:** HTML5, CSS3, JavaScript (Vanilla JS, with Particles.js for visual effects).
*   **Content:** JSON files (`skills.json`, `projects.json`) for easily manageable and dynamic content.
*   **Tooling:** Developed with Visual Studio Code (`.vscode/settings.json`).
*   **CI/CD:** GitHub Actions for automated build, test, and deployment workflows (`.github/workflows/ci-cd.yml`).
*   **Deployment:** Designed for static site hosting (e.g., GitHub Pages, Netlify, Vercel).

## 📊 Architecture & Database Schema
This project follows a static site architecture, meaning there is no backend database. All dynamic content is served directly from JSON files, making it highly performant and scalable.

```mermaid
graph TD
    A["User Web Browser"] --> B["Request Portfolio Site"];
    B --> C{"Static Content Host (e.g., GitHub Pages)"};
    C --> D["Deliver HTML, CSS, JavaScript"];
    D --> E["JavaScript Loads Data (projects.json, skills.json)"];
    E --> F["Render Interactive Portfolio"];
    F --> A;
```

## ⚡ Quick Start Guide
Get your personalized portfolio up and running in no time!

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/cshruti421-lgtm/portfolio_website.git
    cd portfolio_website
    ```
2.  **Open Locally:**
    Simply open the `index.html` file in your preferred web browser to view the portfolio.
    Alternatively, for a local web server experience, you can use Python:
    ```bash
    python -m http.server 8000
    ```
    Then navigate to `http://localhost:8000` in your browser.
3.  **Customize Content:**
    *   Edit `skills.json` to update your technical skills.
    *   Modify `projects/projects.json` to showcase your latest work.
    *   Replace `assests/resume.pdf` with your own resume.
    *   Update image assets in `assests/images` as needed.

## 📜 License
This project is licensed under the terms found in the `LICENSE` file.