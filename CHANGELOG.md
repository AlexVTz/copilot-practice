# Changelog

## [0.2.0] - 2026-03-09

### Added
- **React 19 Upgrade**: Updated from React 18.3.1 to React 19.2.4 (latest stable)
- **React DOM Upgrade**: Updated from 18.3.1 to 19.2.4
- **TypeScript Type Definitions**: Updated @types/react and @types/react-dom to 19.2.4
- **React 19 Features**:
  - Form actions support for seamless form submissions
  - useActionState hook for managing form state
  - Server Components ready (requires Next.js or similar)
  - React Compiler optimizations enabled
- **Migration Codemod**: Executed React 19 migration codemod for code modernization
- **GitHub Repository**: Created copilot-practice repository

### Changed
- Updated dependencies to latest compatible versions
- Maintained strict TypeScript configuration
- Vite build configuration optimized for React 19

### Breaking Changes
- React 19 requires Node.js 16.8 or higher
- ReactDOM.render() removed (already migrated to createRoot)
- react-test-renderer/shallow requires separate installation

## [0.1.0] - Initial Release

### Initial Setup
- React 18 application scaffold
- TypeScript configuration
- Vite build tool
- TailwindCSS styling
- React Hook Form + Zod validation
- React Query for state management
