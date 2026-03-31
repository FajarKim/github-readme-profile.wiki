## How to Contribute

We welcome all forms of contribution! Whether it’s fixing a bug, adding a new feature, improving documentation, or adding translations.

## Before You Start

1. **Check Issues** – See if there’s already an issue related to your contribution
2. **Read the Code of Conduct** – We expect all contributors to follow our [Code of Conduct](https://github.com/FajarKim/github-readme-profile/blob/main/CODE_OF_CONDUCT.md)
3. **Consider the Scope** – For large changes, open an issue first for discussion

## Contribution Workflow

### 1. Fork the Repository
Fork the repository to your GitHub account.

### 2. Clone the Repository
```bash
git clone https://github.com/username/github-readme-profile.git
cd github-readme-profile
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Create a New Branch
```bash
git checkout -b feature/your-feature-name
```

### 5. Make Changes
- Follow the existing code style
- Add comments if necessary
- Update documentation if needed

### 6. Run Tests
```bash
npm test
```

### 7. Commit and Push
```bash
git add .
git commit -m "feat: describe your change"
git push origin feature/your-feature-name
```

### 8. Create a Pull Request
Open a pull request from your branch to the `main` branch of the original repository.

## Adding a New Theme

1. Add the theme in `themes/index.ts`
2. Ensure the theme has a unique name
3. Include a preview of the theme in the documentation
4. Update `themes/README.md`

## Adding a New Translation

1. Create a new file in `i18n/` with the format `messages.[code].json`
2. Translate all strings from `messages.en.json`
3. Update `i18n/README.md`
4. Add the language code to the list of available locales

## Commit Message Guidelines

Use the following format for commit messages:

- `feat:` – New feature
- `fix:` – Bug fix
- `docs:` – Documentation changes
- `style:` – Formatting changes (no code change)
- `refactor:` – Code refactoring
- `test:` – Adding or updating tests
- `chore:` – Build process, tooling, etc.

Examples:
```
feat: add new theme 'ocean'
fix: resolve issue with gradient background
docs: update installation instructions
```

## Pull Request Guidelines

- **Clear Title** – Briefly describe the change
- **Detailed Description** – Explain what was changed and why
- **Reference Issues** – If related to an issue, reference it
- **Update Documentation** – If adding a feature, update documentation

## Questions?

If you have any questions, please open an issue with the `question` label or reach out via GitHub Discussions.