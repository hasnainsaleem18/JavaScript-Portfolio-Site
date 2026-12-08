# Personal Portfolio Website

A single-page portfolio built with React 18 and Parcel, based on Microsoft's [Codespaces JavaScript portfolio template](https://github.com/microsoft/codespaces-project-template-js).

![Template preview](__images__/js-portfolio-site.gif)

*The preview shows the original template with its sample content.*

## Sections
- **Header:** fixed navigation (Home, About, Portfolio, Contact)
- **Home:** background image, name and title
- **About:** short introduction, skills list and background story
- **Portfolio:** project cards for an Airport Management System, a Tic Tac Toe game, C programs and a blog
- **Footer:** email and social links (empty ones are hidden)

## Run
```bash
npm install
npm start          # http://localhost:1234
npm run build      # output in dist/
```
A dev container is included, so it also runs in GitHub Codespaces.

## Customise
| Change | File |
|---|---|
| Name, title, email, social handles | `src/App.jsx` |
| Introduction and skills | `src/Components/About.jsx` |
| Project cards | `src/Components/Portfolio.jsx` |
| Styles | `src/styles.css` |
| Images | `src/images/` |

## Deployment
- **Azure Static Web Apps:** workflow in `.github/workflows/` runs on pushes to `main`.
- **GitHub Pages:** set your username and repository in the `build-gh` script, then `npm run deploy`.

## Credits and licence
Template by Microsoft; see [LICENSE](LICENSE). The original setup guides are in `translations/`.
