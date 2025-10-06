# Monorepo Tutorial: Consolidating Multiple Front-End Applications

A comprehensive guide for experienced front-end developers transitioning from multiple repositories to a unified monorepo structure.

## Table of Contents

- [Introduction](#introduction)
- [What is a Monorepo?](#what-is-a-monorepo)
- [Why Monorepo for Front-End Applications?](#why-monorepo-for-front-end-applications)
- [Project Structure](#project-structure)
- [Setting Up Your Monorepo](#setting-up-your-monorepo)
- [Working with Multiple React Applications](#working-with-multiple-react-applications)
- [Shared Components and Storybook](#shared-components-and-storybook)
- [Package Management](#package-management)
- [Turborepo Integration](#turborepo-integration)
- [Azure DevOps Pipeline Setup](#azure-devops-pipeline-setup)
- [Best Practices](#best-practices)
- [Migration Strategy](#migration-strategy)
- [Troubleshooting](#troubleshooting)

## Introduction

As front-end applications grow in complexity and number, managing multiple repositories becomes increasingly challenging. This tutorial will guide you through creating and managing a monorepo that consolidates multiple static front-end applications, making your development workflow more efficient and maintainable.

**Target Audience**: Experienced front-end developers familiar with React, npm/yarn, and CI/CD concepts who are new to monorepo architecture.

## What is a Monorepo?

A monorepo (monolithic repository) is a single repository containing multiple distinct projects, with well-defined relationships between them. Unlike a multi-repo approach where each project lives in its own repository, a monorepo houses all related projects in one place.

### Key Characteristics:
- **Single Source of Truth**: All code lives in one repository
- **Shared Dependencies**: Common packages and utilities are centralized
- **Atomic Changes**: Cross-project changes happen in single commits
- **Unified Tooling**: Consistent build, test, and deployment processes

## Why Monorepo for Front-End Applications?

### Benefits for Front-End Development:

1. **Component Sharing**: Easily share UI components across applications
2. **Consistent Tooling**: Unified ESLint, Prettier, TypeScript configurations
3. **Simplified Dependency Management**: No version mismatches between projects
4. **Easier Refactoring**: Change APIs and update all consumers simultaneously
5. **Streamlined CI/CD**: Single pipeline for all applications
6. **Developer Experience**: One clone, one setup for all projects

### Trade-offs to Consider:

- **Repository Size**: Larger clone and checkout times
- **Tool Complexity**: More sophisticated build tooling required
- **Access Control**: Harder to restrict access to specific projects
- **Learning Curve**: Team needs to adapt to new workflows

## Project Structure

Here's a recommended structure for a front-end monorepo:

```
my-monorepo/
├── apps/                          # Applications
│   ├── admin-dashboard/           # React admin app
│   │   ├── public/
│   │   ├── src/
│   │   ├── package.json
│   │   └── vite.config.js
│   ├── customer-portal/           # React customer app
│   │   ├── public/
│   │   ├── src/
│   │   ├── package.json
│   │   └── vite.config.js
│   └── marketing-site/            # Static marketing site
│       ├── public/
│       ├── src/
│       ├── package.json
│       └── vite.config.js
├── packages/                      # Shared packages
│   ├── ui-components/             # Shared React components
│   │   ├── src/
│   │   ├── package.json
│   │   └── rollup.config.js
│   ├── utils/                     # Shared utilities
│   │   ├── src/
│   │   └── package.json
│   └── config/                    # Shared configurations
│       ├── eslint-config/
│       ├── typescript-config/
│       └── vite-config/
├── tools/                         # Build and development tools
│   ├── scripts/
│   └── build-utils/
├── docs/                          # Documentation
│   └── storybook/                 # Storybook configuration
├── package.json                   # Root package.json
├── turbo.json                     # Turborepo configuration (optional)
├── azure-pipelines.yml            # Azure DevOps pipeline
└── README.md
```

## Setting Up Your Monorepo

### Step 1: Initialize the Repository

```bash
# Create the monorepo directory
mkdir my-frontend-monorepo
cd my-frontend-monorepo

# Initialize git and npm
git init
npm init -y

# Create the basic structure
mkdir -p apps packages tools docs
```

### Step 2: Configure Root Package.json

```json
{
  "name": "my-frontend-monorepo",
  "version": "1.0.0",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "build": "npm run build --workspaces",
    "dev": "npm run dev --workspaces",
    "test": "npm run test --workspaces",
    "lint": "eslint . --ext .js,.jsx,.ts,.tsx",
    "type-check": "tsc --noEmit",
    "clean": "npm run clean --workspaces && rm -rf node_modules"
  },
  "devDependencies": {
    "@typescript-eslint/eslint-plugin": "^6.0.0",
    "@typescript-eslint/parser": "^6.0.0",
    "eslint": "^8.0.0",
    "eslint-plugin-react": "^7.0.0",
    "eslint-plugin-react-hooks": "^4.0.0",
    "prettier": "^3.0.0",
    "typescript": "^5.0.0"
  }
}
```

### Step 3: Configure Workspaces

NPM workspaces automatically handle dependencies between packages. Each app and package should have its own `package.json`:

**Example: apps/admin-dashboard/package.json**
```json
{
  "name": "@myorg/admin-dashboard",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest"
  },
  "dependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "@myorg/ui-components": "*",
    "@myorg/utils": "*"
  },
  "devDependencies": {
    "@types/react": "^18.0.0",
    "@types/react-dom": "^18.0.0",
    "@vitejs/plugin-react": "^4.0.0",
    "vite": "^4.0.0"
  }
}
```

## Working with Multiple React Applications

### Creating a New React App

When adding a new React application to your monorepo:

```bash
# Navigate to apps directory
cd apps

# Create new React app (using Vite for better performance)
npm create vite@latest new-app -- --template react-ts
cd new-app

# Update package.json name to follow monorepo convention
# Change "name": "new-app" to "name": "@myorg/new-app"
```

### Shared Vite Configuration

Create a shared Vite configuration in `packages/config/vite-config/`:

**packages/config/vite-config/package.json**
```json
{
  "name": "@myorg/vite-config",
  "version": "1.0.0",
  "main": "index.js",
  "dependencies": {
    "@vitejs/plugin-react": "^4.0.0"
  }
}
```

**packages/config/vite-config/index.js**
```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export const createViteConfig = (options = {}) => {
  return defineConfig({
    plugins: [react()],
    build: {
      outDir: 'dist',
      sourcemap: true,
      ...options.build
    },
    server: {
      port: options.port || 3000,
      open: true
    },
    ...options
  });
};
```

**Usage in apps/admin-dashboard/vite.config.js**
```javascript
import { createViteConfig } from '@myorg/vite-config';

export default createViteConfig({
  server: {
    port: 3001
  }
});
```

## Shared Components and Storybook

### Setting Up a Shared UI Package

**packages/ui-components/package.json**
```json
{
  "name": "@myorg/ui-components",
  "version": "1.0.0",
  "main": "dist/index.js",
  "module": "dist/index.esm.js",
  "types": "dist/index.d.ts",
  "files": ["dist"],
  "scripts": {
    "build": "rollup -c",
    "dev": "rollup -c -w",
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build"
  },
  "dependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  },
  "devDependencies": {
    "@rollup/plugin-commonjs": "^25.0.0",
    "@rollup/plugin-node-resolve": "^15.0.0",
    "@rollup/plugin-typescript": "^11.0.0",
    "@storybook/addon-essentials": "^7.0.0",
    "@storybook/react": "^7.0.0",
    "@storybook/react-vite": "^7.0.0",
    "rollup": "^3.0.0",
    "rollup-plugin-peer-deps-external": "^2.2.4",
    "storybook": "^7.0.0"
  },
  "peerDependencies": {
    "react": ">=16.8.0",
    "react-dom": ">=16.8.0"
  }
}
```

### Example Shared Component

**packages/ui-components/src/Button/Button.tsx**
```tsx
import React from 'react';
import './Button.css';

interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'small' | 'medium' | 'large';
  children: React.ReactNode;
  onClick?: () => void;
  disabled?: boolean;
}

export const Button: React.FC<ButtonProps> = ({
  variant = 'primary',
  size = 'medium',
  children,
  onClick,
  disabled = false,
}) => {
  const className = `btn btn--${variant} btn--${size}`;
  
  return (
    <button
      className={className}
      onClick={onClick}
      disabled={disabled}
    >
      {children}
    </button>
  );
};
```

**packages/ui-components/src/Button/Button.stories.tsx**
```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  parameters: {
    layout: 'centered',
  },
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: { type: 'select' },
      options: ['primary', 'secondary', 'danger'],
    },
    size: {
      control: { type: 'select' },
      options: ['small', 'medium', 'large'],
    },
  },
};

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: {
    variant: 'primary',
    children: 'Button',
  },
};

export const Secondary: Story = {
  args: {
    variant: 'secondary',
    children: 'Button',
  },
};

export const Large: Story = {
  args: {
    size: 'large',
    children: 'Button',
  },
};
```

### Storybook Configuration

**docs/storybook/.storybook/main.ts**
```typescript
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  stories: [
    '../../../packages/ui-components/src/**/*.stories.@(js|jsx|ts|tsx|mdx)',
    '../../../apps/*/src/**/*.stories.@(js|jsx|ts|tsx|mdx)',
  ],
  addons: [
    '@storybook/addon-essentials',
    '@storybook/addon-interactions',
  ],
  framework: {
    name: '@storybook/react-vite',
    options: {},
  },
  typescript: {
    check: false,
    reactDocgen: 'react-docgen-typescript',
    reactDocgenTypescriptOptions: {
      shouldExtractLiteralValuesFromEnum: true,
      propFilter: (prop) => (prop.parent ? !/node_modules/.test(prop.parent.fileName) : true),
    },
  },
};

export default config;
```

## Package Management

### Installing Dependencies

```bash
# Install a dependency for the entire monorepo
npm install lodash --workspace root

# Install a dependency for a specific app
npm install axios --workspace @myorg/admin-dashboard

# Install a dev dependency for a specific package
npm install --save-dev jest --workspace @myorg/ui-components

# Install all dependencies for all workspaces
npm install
```

### Linking Local Packages

When using npm workspaces, local packages are automatically linked. In your app's `package.json`:

```json
{
  "dependencies": {
    "@myorg/ui-components": "*",
    "@myorg/utils": "*"
  }
}
```

The `*` version automatically resolves to the local workspace version.

## Turborepo Integration

Turborepo provides intelligent build caching and task orchestration for monorepos.

### Installation and Setup

```bash
# Install Turborepo
npm install --save-dev turbo

# Initialize Turborepo
npx turbo gen workspace
```

### Turborepo Configuration

**turbo.json**
```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**", "storybook-static/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": ["coverage/**"]
    },
    "lint": {
      "dependsOn": ["^lint"]
    },
    "type-check": {
      "dependsOn": ["^type-check"]
    },
    "storybook": {
      "cache": false,
      "persistent": true
    },
    "build-storybook": {
      "dependsOn": ["build"],
      "outputs": ["storybook-static/**"]
    }
  }
}
```

### Updated Package.json Scripts

```json
{
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "test": "turbo run test",
    "lint": "turbo run lint",
    "type-check": "turbo run type-check",
    "clean": "turbo run clean && rm -rf node_modules"
  }
}
```

### Turborepo Benefits

1. **Intelligent Caching**: Only rebuilds changed packages
2. **Parallel Execution**: Runs tasks across packages simultaneously
3. **Dependency-Aware**: Builds dependencies before dependents
4. **Remote Caching**: Share cache across team and CI

## Azure DevOps Pipeline Setup

### Azure Pipeline Configuration

**azure-pipelines.yml**
```yaml
trigger:
  branches:
    include:
      - main
      - develop
  paths:
    exclude:
      - README.md
      - docs/**

pool:
  vmImage: 'ubuntu-latest'

variables:
  nodeVersion: '18.x'
  
stages:
  - stage: Build
    displayName: 'Build and Test'
    jobs:
      - job: BuildAndTest
        displayName: 'Build and Test Applications'
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: '$(nodeVersion)'
            displayName: 'Install Node.js'

          - task: Cache@2
            inputs:
              key: 'npm | "$(Agent.OS)" | package-lock.json'
              restoreKeys: |
                npm | "$(Agent.OS)"
              path: ~/.npm
            displayName: 'Cache npm'

          - script: |
              npm ci
            displayName: 'Install dependencies'

          - script: |
              npm run lint
            displayName: 'Run ESLint'

          - script: |
              npm run type-check
            displayName: 'TypeScript type checking'

          - script: |
              npm run test
            displayName: 'Run tests'

          - script: |
              npm run build
            displayName: 'Build applications'

          - script: |
              npm run build-storybook --workspace @myorg/ui-components
            displayName: 'Build Storybook'

          # Publish build artifacts
          - task: PublishBuildArtifacts@1
            inputs:
              pathtoPublish: 'apps/admin-dashboard/dist'
              artifactName: 'admin-dashboard'
            displayName: 'Publish Admin Dashboard'

          - task: PublishBuildArtifacts@1
            inputs:
              pathtoPublish: 'apps/customer-portal/dist'
              artifactName: 'customer-portal'
            displayName: 'Publish Customer Portal'

          - task: PublishBuildArtifacts@1
            inputs:
              pathtoPublish: 'packages/ui-components/storybook-static'
              artifactName: 'storybook'
            displayName: 'Publish Storybook'

  - stage: Deploy
    displayName: 'Deploy Applications'
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployApps
        displayName: 'Deploy to Azure Static Web Apps'
        environment: 'production'
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureStaticWebApp@0
                  inputs:
                    app_location: 'apps/admin-dashboard/dist'
                    api_location: ''
                    output_location: ''
                    azure_static_web_apps_api_token: '$(AZURE_STATIC_WEB_APPS_API_TOKEN_ADMIN)'
                  displayName: 'Deploy Admin Dashboard'

                - task: AzureStaticWebApp@0
                  inputs:
                    app_location: 'apps/customer-portal/dist'
                    api_location: ''
                    output_location: ''
                    azure_static_web_apps_api_token: '$(AZURE_STATIC_WEB_APPS_API_TOKEN_CUSTOMER)'
                  displayName: 'Deploy Customer Portal'
```

### Pipeline with Turborepo

If using Turborepo, update the build steps:

```yaml
          - script: |
              npm install -g turbo
              turbo run lint
            displayName: 'Run ESLint with Turbo'

          - script: |
              turbo run type-check
            displayName: 'TypeScript type checking with Turbo'

          - script: |
              turbo run test
            displayName: 'Run tests with Turbo'

          - script: |
              turbo run build
            displayName: 'Build applications with Turbo'
```

### Environment-Specific Deployments

```yaml
  - stage: DeployStaging
    displayName: 'Deploy to Staging'
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    jobs:
      - deployment: DeployStaging
        displayName: 'Deploy to Staging Environment'
        environment: 'staging'
        # ... deployment steps for staging

  - stage: DeployProduction
    displayName: 'Deploy to Production'
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployProduction
        displayName: 'Deploy to Production Environment'
        environment: 'production'
        # ... deployment steps for production
```

## Best Practices

### 1. Consistent Tooling

Maintain consistent configurations across all packages:

**packages/config/eslint-config/index.js**
```javascript
module.exports = {
  extends: [
    'eslint:recommended',
    '@typescript-eslint/recommended',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
  ],
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint', 'react'],
  rules: {
    'react/react-in-jsx-scope': 'off',
    '@typescript-eslint/no-unused-vars': 'error',
    'prefer-const': 'error',
  },
  settings: {
    react: {
      version: 'detect',
    },
  },
};
```

### 2. Dependency Management

- **Pin versions**: Use exact versions for critical dependencies
- **Separate concerns**: Keep app dependencies separate from shared package dependencies
- **Regular updates**: Schedule regular dependency update cycles

### 3. Build Optimization

```javascript
// Use dynamic imports for code splitting
const LazyComponent = React.lazy(() => import('./LazyComponent'));

// Optimize bundle size with proper tree shaking
export { Button } from './Button';
export { Input } from './Input';
// Don't use export * from './index';
```

### 4. Testing Strategy

**Root-level test configuration (jest.config.js)**
```javascript
module.exports = {
  projects: [
    '<rootDir>/apps/*/jest.config.js',
    '<rootDir>/packages/*/jest.config.js',
  ],
  collectCoverageFrom: [
    'apps/*/src/**/*.{ts,tsx}',
    'packages/*/src/**/*.{ts,tsx}',
    '!**/*.d.ts',
    '!**/*.stories.tsx',
  ],
};
```

### 5. Version Management

Use conventional commits and semantic versioning:

```bash
# Install commitizen for consistent commit messages
npm install --save-dev commitizen cz-conventional-changelog

# Add to package.json
{
  "config": {
    "commitizen": {
      "path": "cz-conventional-changelog"
    }
  }
}
```

## Migration Strategy

### Phase 1: Repository Setup

1. **Create monorepo structure**
2. **Set up basic tooling** (ESLint, Prettier, TypeScript)
3. **Configure package manager workspaces**

### Phase 2: Move First Application

1. **Choose the simplest application** to migrate first
2. **Copy source code** to `apps/` directory
3. **Update package.json** to follow monorepo conventions
4. **Test build and deployment** pipeline

### Phase 3: Extract Shared Code

1. **Identify common components** across applications
2. **Create shared packages** in `packages/` directory
3. **Update applications** to use shared packages
4. **Set up Storybook** for component documentation

### Phase 4: Migrate Remaining Applications

1. **Move applications one by one**
2. **Refactor to use shared components**
3. **Update CI/CD pipeline** for each application

### Phase 5: Optimization

1. **Add Turborepo** for build optimization
2. **Implement caching strategies**
3. **Optimize bundle sizes**
4. **Add performance monitoring**

### Migration Checklist

- [ ] Repository structure created
- [ ] Package manager workspaces configured
- [ ] Shared tooling configuration
- [ ] First application migrated and building
- [ ] Shared UI components package created
- [ ] Storybook documentation setup
- [ ] CI/CD pipeline configured
- [ ] All applications migrated
- [ ] Turborepo configured (optional)
- [ ] Performance optimizations applied

## Troubleshooting

### Common Issues

#### 1. Module Resolution Problems

**Problem**: Apps can't find shared packages
**Solution**: Ensure proper workspace configuration and package naming

```json
// In app's package.json
{
  "dependencies": {
    "@myorg/ui-components": "*"  // Use * for local packages
  }
}
```

#### 2. Build Failures

**Problem**: Builds fail due to missing dependencies
**Solution**: Check peer dependencies and ensure all required packages are installed

```bash
# Check workspace dependencies
npm ls --workspaces

# Install missing dependencies
npm install missing-package --workspace @myorg/specific-app
```

#### 3. TypeScript Configuration

**Problem**: TypeScript can't resolve paths
**Solution**: Configure path mapping in `tsconfig.json`

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@myorg/*": ["packages/*/src"]
    }
  }
}
```

#### 4. Hot Reloading Issues

**Problem**: Changes in shared packages don't trigger rebuilds
**Solution**: Configure proper watch mode or use Turborepo's dev mode

```bash
# Use Turborepo for proper dev mode
turbo run dev --parallel
```

### Performance Tips

1. **Use build caching**: Implement Turborepo or similar caching solutions
2. **Optimize bundle sizes**: Use dynamic imports and tree shaking
3. **Parallelize builds**: Run independent builds simultaneously
4. **Cache node_modules**: Use CI/CD caching for faster builds

### Getting Help

- **Turborepo Documentation**: [https://turbo.build/](https://turbo.build/)
- **NPM Workspaces**: [https://docs.npmjs.com/cli/v7/using-npm/workspaces](https://docs.npmjs.com/cli/v7/using-npm/workspaces)
- **Azure DevOps Pipelines**: [https://docs.microsoft.com/en-us/azure/devops/pipelines/](https://docs.microsoft.com/en-us/azure/devops/pipelines/)

---

## Conclusion

Monorepos provide significant benefits for managing multiple front-end applications, especially when combined with modern tooling like Turborepo and proper CI/CD pipelines. The key to success is gradual migration, consistent tooling, and proper dependency management.

Start small, migrate incrementally, and gradually adopt advanced features like Turborepo as your team becomes comfortable with the monorepo workflow. The investment in setup and learning will pay dividends in developer productivity and code quality.