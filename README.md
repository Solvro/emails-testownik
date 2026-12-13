<!-- README template: Solvro/pm-testownik/docs/readme/template.md -->

<p align="center">
  <a href="https://testownik.solvro.pl">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Solvro/pm-testownik/main/docs/readme/logo-full-dark.svg">
      <img src="https://raw.githubusercontent.com/Solvro/pm-testownik/main/docs/readme/logo-full.svg" width="285" alt="Testownik">
    </picture>
  </a>
</p>

<h1 align="center">Email template</h1>

<p align="center">One HTML template for every email Testownik sends.</p>

<p align="center">
  <a href="https://testownik.solvro.pl">Open Testownik</a> ·
  <a href="https://www.figma.com/design/wqfYo0dTL9hqntF1QVLw02/Testownik-UI">Figma design</a> ·
  <a href="https://github.com/Solvro/emails-testownik/issues/new">Report a problem</a>
</p>

## <img src="https://raw.githubusercontent.com/Solvro/pm-testownik/main/docs/readme/terminal.svg" alt=""> Local preview

Use **Node.js 20** and npm, as in the [build workflow](./.github/workflows/build.yml).

```bash
git clone https://github.com/Solvro/emails-testownik.git
cd emails-testownik
npm ci
npm run dev
```

Open the address Maizzle prints in the terminal. The email's content and styling are in [`emails/template.html`](./emails/template.html), and the shared page layout is in [`layouts/main.html`](./layouts/main.html).

## <img src="https://raw.githubusercontent.com/Solvro/pm-testownik/main/docs/readme/list-checks.svg" alt=""> Build and release

1. Check formatting with `npm run format:check`. To fix it, run `npm run format`.
2. Run `npm run build` and check the result in `build/template.html`. Keep the Django template fields, which the backend fills in when sending an email.
3. When changes are pushed to `main`, GitHub Actions publishes the file as [`base.html` in the latest release](https://github.com/Solvro/emails-testownik/releases/latest).

To download the published template, run the command below in the [backend](https://github.com/Solvro/backend-testownik) directory. It overwrites the local `templates/emails/base.html`.

```bash
python manage.py update_email_template
```

---

<p align="center">
  <a href="https://github.com/Solvro/web-testownik">Web</a> ·
  <a href="https://github.com/Solvro/mobile-testownik">Mobile</a> ·
  <a href="https://github.com/Solvro/backend-testownik">Backend</a> ·
  <strong>Emails</strong> ·
  <a href="https://github.com/Solvro/pm-testownik">Project Management</a>
</p>

<p align="center">
  <a href="https://solvro.pwr.edu.pl/"><img src="https://raw.githubusercontent.com/Solvro/pm-testownik/main/docs/readme/powered-by-solvro.svg" alt="Powered by KN Solvro"></a><br>
  Wrocław University of Science and Technology · <a href="mailto:testownik@solvro.pl">testownik@solvro.pl</a>
</p>
