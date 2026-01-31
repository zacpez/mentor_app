<!--
Sync Impact Report:
Version: 1.0.0 (initial creation)
Date: 2026-01-24
Modified Principles: N/A (initial creation)
Added Sections: All sections (initial creation)
Removed Sections: N/A
Templates Requiring Updates:
  - .specify/templates/plan-template.md (pending - to be created)
  - .specify/templates/spec-template.md (pending - to be created)
  - .specify/templates/tasks-template.md (pending - to be created)
  - .specify/templates/commands/*.md (pending - to be created)
Follow-up TODOs: None
-->

# Project Constitution

**Project:** mentor_app  
**Type:** Flutter Application  
**Constitution Version:** 1.0.0  
**Ratification Date:** 2026-01-24  
**Last Amended:** 2026-01-24

## Preamble

This constitution establishes the foundational principles, architectural decisions, and development standards for the mentor_app Flutter project. All code, documentation, and development practices MUST align with these principles. This document serves as the single source of truth for project governance and technical decision-making.

## Core Principles

### Principle 1: Feature-First Architecture

**MUST:** Organize code by feature, not by technical layer. Each feature MUST be self-contained with its own presentation, domain, and data layers following the structure: `lib/features/{feature_name}/{layer}/`.

**Rationale:** Feature-first organization improves maintainability, enables parallel development, and makes the codebase more navigable. Features can be developed, tested, and refactored independently.

**Enforcement:** All new features MUST follow the feature-first structure. Code reviews MUST reject implementations that violate this principle.

### Principle 2: State Management with Riverpod

**MUST:** Use Riverpod for all state management. Providers MUST follow naming conventions: `{feature}NotifierProvider` for notifiers, `{feature}Provider` for simple values, and `{feature}Provider.family` for families.

**MUST:** Co-locate providers with the feature they serve in `features/{feature}/presentation/providers/`. Shared providers MUST be placed in `lib/core/providers/`.

**MUST:** Use `ref.read()` for one-time reads in callbacks/event handlers, `ref.watch()` in build methods, and `ref.listen()` for side effects. State MUST never be mutated directly—always create new instances.

**Rationale:** Riverpod provides compile-time safety, testability, and clear dependency management. Consistent patterns reduce cognitive load and prevent common state management errors.

**Enforcement:** All state management MUST use Riverpod. Direct state mutation MUST be rejected in code reviews.

### Principle 3: Routing with go_router

**MUST:** Define all routes in `lib/core/router/app_router.dart` using route constants. Routes MUST use named routes and pass parameters via `extra` or path parameters.

**MUST:** Implement authentication checks in route `redirect` callbacks using providers. Use `context.go()` for stack replacement, `context.push()` for stack addition.

**Rationale:** Centralized routing configuration improves maintainability and enables consistent navigation patterns. Route guards ensure proper authentication flow.

**Enforcement:** All navigation MUST use go_router. Direct Navigator usage MUST be rejected unless explicitly justified.

### Principle 4: Code Generation with Freezed

**MUST:** Use `@freezed` for all data models with JSON serialization. Models MUST include `part` files for generated code. Union types MUST be used for state that can be in multiple states.

**MUST:** Run `flutter pub run build_runner build --delete-conflicting-outputs` after modifying Freezed models or Riverpod providers.

**Rationale:** Freezed provides immutability, union types, and code generation that reduces boilerplate and prevents common errors. Generated code ensures consistency.

**Enforcement:** All data models MUST use Freezed. Manual model implementations MUST be rejected unless Freezed is unsuitable.

### Principle 5: Repository Pattern

**MUST:** Create repositories for each feature's data access. Repositories MUST be abstract in the domain layer and concrete in the data layer. Dependency injection MUST use Riverpod.

**MUST:** Map HTTP errors to domain exceptions. Use custom exception classes: `NetworkException`, `UnauthorizedException`, `NotFoundException`, `ServerException`.

**Rationale:** The repository pattern abstracts data sources, enables testing, and provides a consistent API for data access. Domain exceptions provide clear error semantics.

**Enforcement:** All data access MUST go through repositories. Direct API client usage in presentation/domain layers MUST be rejected.

### Principle 6: Code Style and Immutability

**MUST:** Use `const` constructors when possible. Use `final` for immutable variables. Prefer explicit types for public APIs. Avoid `var`—use explicit types.

**MUST:** Extract widgets into separate files when reusable or complex. Use `const` widgets to improve performance.

**Rationale:** Immutability and const usage improve performance, prevent bugs, and make code more predictable. Explicit types improve code readability and IDE support.

**Enforcement:** Code reviews MUST flag non-const constructors, `var` usage, and missing explicit types in public APIs.

### Principle 7: Error Handling

**MUST:** Use try-catch for async operations. Show user-friendly error messages. Log errors for debugging. Use Result/Either pattern or throw exceptions for operations that can fail.

**MUST:** Handle specific exception types (NetworkException, UnauthorizedException, etc.) appropriately in UI code.

**Rationale:** Comprehensive error handling improves user experience and debuggability. Specific exception types enable targeted error handling.

**Enforcement:** All async operations MUST have error handling. Generic catch blocks without specific handling MUST be justified.

### Principle 8: Testing Discipline

**MUST:** Write unit tests for business logic, widget tests for UI components, and integration tests for user flows. Use `mockito` or `mocktail` for mocking. Test providers with `ProviderContainer`.

**Rationale:** Testing ensures code quality, prevents regressions, and enables confident refactoring. Different test types cover different aspects of the application.

**Enforcement:** New features MUST include appropriate tests. Code reviews MUST verify test coverage for business logic.

### Principle 9: Documentation

**MUST:** Add documentation comments for public APIs using `///`. Document parameters, return values, and exceptions. Include usage examples for complex APIs.

**Rationale:** Documentation improves code maintainability and helps developers understand APIs without reading implementation details.

**Enforcement:** Public APIs without documentation MUST be flagged in code reviews.

### Principle 10: Platform-Specific Considerations

**MUST:** Use conditional imports for platform-specific code. Test on Android, iOS, and Web. Handle platform differences gracefully using `kIsWeb`, `Platform.isAndroid`, `Platform.isIOS`.

**Rationale:** Multi-platform support requires careful handling of platform differences. Conditional imports enable platform-specific optimizations.

**Enforcement:** Platform-specific code MUST use conditional imports. Hardcoded platform assumptions MUST be rejected.

## Governance

### Amendment Procedure

1. Propose amendments via pull request to this constitution file.
2. Amendments MUST be reviewed by at least one other team member.
3. Amendments that change core principles (Principles 1-5) require unanimous approval.
4. Amendments that add clarifications or non-breaking changes require majority approval.
5. After approval, update `LAST_AMENDED_DATE` and increment `CONSTITUTION_VERSION` according to semantic versioning:
   - **MAJOR:** Backward incompatible governance/principle removals or redefinitions
   - **MINOR:** New principle/section added or materially expanded guidance
   - **PATCH:** Clarifications, wording, typo fixes, non-semantic refinements

### Versioning Policy

The constitution version follows semantic versioning (MAJOR.MINOR.PATCH). Version changes MUST be documented in the Sync Impact Report at the top of this file.

### Compliance Review

- All code reviews MUST verify compliance with applicable principles.
- Quarterly reviews of constitution effectiveness and necessary updates.
- Violations MUST be addressed before merge approval.

### Template Synchronization

When principles are amended, the following templates MUST be updated to maintain consistency:

- `.specify/templates/plan-template.md` - Ensure planning process aligns with principles
- `.specify/templates/spec-template.md` - Ensure specification format reflects principle requirements
- `.specify/templates/tasks-template.md` - Ensure task categorization reflects principle-driven task types
- `.specify/templates/commands/*.md` - Ensure command documentation references current principles

## Adoption and Enforcement

This constitution is effective immediately upon ratification. All new code MUST comply with these principles. Existing code SHOULD be refactored to comply during regular maintenance cycles.

**Ratified:** 2026-01-24  
**Last Amended:** 2026-01-24  
**Next Review:** 2026-04-24
