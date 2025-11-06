# Repository Guidelines

## Project Structure & Module Organization

Source lives under `src/`, with `main.ts` exporting the library API and `cli.ts` exposing the CLI entrypoint defined in `package.json#bin`. Bundled output is emitted to `dist/` via `tsup`; never edit files there manually. Shared build configuration sits in `tsup.config.ts`, so add new entry files there when introducing modules. Keep test doubles or fixtures close to their consumers under `src/__fixtures__` or a dedicated `tests/` folder to avoid polluting the root.

## Build, Test, and Development Commands

Install dependencies with `pnpm install`. Run `pnpm run build` to produce production bundles and type declarations in `dist/`. Use `pnpm run build:dev` for a watch build with sourcemaps while developing the CLI. When debugging a single file, `pnpm exec ts-node src/main.ts` mirrors the runtime environment without generating artifacts.

## Coding Style & Naming Conventions

TypeScript files use two-space indentation and semicolons. Prefer `camelCase` for functions and variables, `PascalCase` for exported types, and `kebab-case` for file names. Keep CLI output strings concise and user-facing. Run `pnpm run build` before pushing; the tsup step performs a quick structural check that catches type errors. Commit any script edits with the executable bit intact (`chmod +x`) so the shebang in `src/cli.ts` remains effective.

## Testing Guidelines

No automated tests ship yet; add new suites under `tests/` or `src/__tests__` using Vitest or the Node test runner. Mirror module names in the test file names (e.g. `main.test.ts`) and stub CLI invocations via `execa` or `node:test`. Target meaningful coverage for CLI argument parsing and template selection. Plug tests into `package.json` as `pnpm test` and ensure the command reports non-zero on failure.

## Commit & Pull Request Guidelines

Adopt Conventional Commit prefixes (`feat:`, `fix:`, `docs:`, etc.) to keep the history readable for release automation. Limit subject lines to 72 characters and explain the motivation in the body when behavior changes. Each pull request should link the relevant issue, outline the user-facing impact, list verification steps (`pnpm run build`, upcoming `pnpm test`), and attach screenshots or terminal captures when adjusting CLI output.

# Code Quality Standards

**Authoritative Source**: All code generation and modification MUST follow the comprehensive standards defined in `.clinerules/base_rules.md`. This section provides a quick reference to the most important patterns.

### Three-Phase Processing Pattern

Apply this pattern to functions exceeding 10 lines with clear, distinct phases:

**Valid Example - Correct Three-Phase Pattern**:

```typescript
/**
 * Processes user registration and validates input.
 * @param userData - User registration data
 * @returns Registration result with user ID
 * @throws {ValidationError} When required fields are missing
 */
async function registerUser(userData: UserData): Promise<RegistrationResult> {
    // 1. Input validation
    if (!userData.email || !userData.password) {
        throw new ValidationError("Email and password required");
    }

    // 2. Core processing
    const hashedPassword = await hashPassword(userData.password);
    const user = await userRepository.create({
        email: userData.email,
        password: hashedPassword,
    });

    // 3. Output
    return {
        id: user.id,
        email: user.email,
    };
}
```

**Valid Example - Nested Sub-Steps**:

```typescript
function calculateOrderTotal(order: Order): number {
    // 1. Input validation
    // 1.1 Check for required order data
    if (!order || !order.items) {
        throw new Error("Order and items required");
    }

    // 1.2 Validate items array is not empty
    if (order.items.length === 0) {
        throw new Error("Order must contain at least one item");
    }

    // 2. Core processing
    // 2.1 Calculate subtotal
    const subtotal = order.items.reduce((sum, item) => sum + item.price, 0);

    // 2.2 Apply discount if available
    const discount = order.discountCode
        ? calculateDiscount(subtotal, order.discountCode)
        : 0;

    // 2.3 Calculate tax
    const taxAmount = (subtotal - discount) * TAX_RATE;

    // 3. Output
    return subtotal - discount + taxAmount;
}
```

### Numeric Comment Placement Rules

**VALID Usage (inside function bodies only)**:

```typescript
function processData(input: string): Result {
    // 1. Input validation - ✓ CORRECT
    if (!input) throw new Error("Input required");

    // 2. Core processing - ✓ CORRECT
    const processed = transform(input);

    // 3. Output - ✓ CORRECT
    return { data: processed };
}
```

**INVALID Usage Examples**:

```typescript
// ❌ WRONG - Numeric comment at file scope
// 1. This is at file level, NOT allowed

class MyClass {
    // ❌ WRONG - Numeric comment on property declaration
    // 1. This is on a property, NOT allowed
    private data: string;

    constructor() {
        // ✓ CORRECT - Inside constructor (function body)
        // 1. Input validation
        this.data = "";
    }
}

// ❌ WRONG - Using phase 4
function badExample() {
    // 1. Input - OK
    // 2. Processing - OK
    // 3. Output - OK
    // 4. Extra phase - ❌ NOT ALLOWED (only 1, 2, 3 permitted)
}
```

### Key Constraints Quick Reference

| Rule                  | Constraint       | Action When Exceeded  |
| --------------------- | ---------------- | --------------------- |
| Function size         | 20-30 lines max  | Extract sub-functions |
| Parameters            | Max 4 parameters | Use options object    |
| Cyclomatic complexity | ≤ 8              | Extract sub-functions |
| Nesting depth         | ≤ 3 levels       | Extract sub-functions |
| Line length           | 120 characters   | Break across lines    |

### Documentation Examples

**JSDoc for Public APIs**:

```typescript
/**
 * Fetches user profile data from the database.
 * @param userId - Unique identifier for the user
 * @param includePrivate - Whether to include private fields (default: false)
 * @returns User profile object with public (and optionally private) fields
 * @throws {NotFoundError} When user ID does not exist
 * @throws {DatabaseError} When database connection fails
 */
async function getUserProfile(
    userId: string,
    includePrivate: boolean = false
): Promise<UserProfile> {
    // Implementation...
}
```

### Logging Best Practices

**Use Project Logger When Available**:

```typescript
// ✓ CORRECT - Using project logger with structured context
logger.error("User registration failed", {
    email: userData.email,
    reason: "Duplicate email",
    timestamp: new Date(),
});

// ❌ WRONG - Using console.log when logger exists
console.log("User registered"); // Don't do this!
```

### Common Violations and Fixes

| Violation                        | Problem                       | Fix                                                       |
| -------------------------------- | ----------------------------- | --------------------------------------------------------- |
| `function doEverything()`        | Function too long (50+ lines) | Split into smaller functions with single responsibilities |
| `function calc(a,b,c,d,e,f)`     | Too many parameters (6)       | Use options object: `function calc(options: CalcOptions)` |
| Numeric comments at file scope   | Violates placement rules      | Move comments inside function bodies only                 |
| No JSDoc on public API           | Missing documentation         | Add full JSDoc with @param, @returns, @throws             |
| `console.log` when logger exists | Inconsistent logging          | Use project logger: `logger.info()`                       |
| Add standard js doc              | Missing js doc                | Add appropriate JSDoc comments                            |

### functional programming

If a function can be implemented in a functional way, then implement it using functional programming.
