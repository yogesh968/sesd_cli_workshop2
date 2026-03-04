# Contributing to MyCommand

Thank you for your interest in contributing! 🎉

## Getting Started

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/yogesh968/sesd_cli_workshop.git
   cd sesd_cli_workshop
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

## Adding a New Command

1. Create a new class that extends `BaseCommand` in `cli.ts`
2. Implement `name`, `description`, and `register()` method
3. Add an instance of your class to the `CLI` constructor's `commands` array
4. Compile and test: `npx tsc cli.ts --outDir dist --module commonjs --target ES2019 --esModuleInterop`

## Code Style

- Use TypeScript strictly (no `any` types where possible)
- Name commands in camelCase or PascalCase matching the class name
- Add JSDoc comments for public methods

## Pull Request Guidelines

- Keep PRs focused — one feature/fix per PR
- Update the README command table if you add a new command
- Test your command locally before submitting

## Contact

Maintainer: **yogesh968** — [github.com/yogesh968](https://github.com/yogesh968)
