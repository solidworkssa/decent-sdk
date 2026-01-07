# Contributing to Decent SDK

Thank you for your interest in contributing to the Decent SDK! We welcome contributions from the community to help us build a better tool for the Decentralized Web.

## Getting Started

1.  **Fork the repository** on GitHub.
2.  **Clone your fork** locally:
    ```bash
    git clone https://github.com/YOUR_USERNAME/decent-sdk.git
    cd decent-sdk
    ```
3.  **Install dependencies** using Bun:
    ```bash
    bun install
    ```

## Development Workflow

1.  **Create a new branch** for your feature or bugfix:
    ```bash
    git checkout -b feature/my-new-feature
    ```
2.  **Make your changes**. Ensure your code follows the existing style and conventions.
3.  **Run tests** to ensure no regressions:
    ```bash
    bun test
    ```
    *Note: Tests currently require a local instance of the Decent API running on port 3005.*

4.  **Lint your code**:
    ```bash
    bun run lint
    ```

## Submission Guidelines

1.  **Commit your changes** with clear, descriptive messages.
2.  **Push to your fork**:
    ```bash
    git push origin feature/my-new-feature
    ```
3.  **Open a Pull Request** against the `main` branch of the `decent-sdk` repository.
4.  Provide a clear title and description for your PR, referencing any related issues.

## Code Style

- We use **TypeScript** for type safety.
- We use **ESLint** for linting.
- **No emojis** in code comments, commit messages, or documentation.

Thank you for contributing!
