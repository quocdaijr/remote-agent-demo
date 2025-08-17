# .gitignore Guide for Next.js Portfolio Project

This document explains the comprehensive .gitignore patterns implemented for this Next.js portfolio project.

## Pattern Categories

### 🔗 Dependencies & Package Managers
- `node_modules/` - Node.js dependencies
- `.npm`, `.yarn/`, `.pnpm-store/` - Package manager caches
- `*-debug.log*` - Package manager debug logs

### ⚡ Next.js & React Specific
- `.next/` - Next.js build output and cache
- `.swc/` - Speedy Web Compiler cache
- `.vercel/` - Vercel deployment artifacts
- `out/` - Static export directory

### 🏗️ Build Outputs & Artifacts
- `dist/`, `build/` - General build directories
- `*.tsbuildinfo` - TypeScript build information
- `bundle-analyzer-report.html` - Webpack bundle analysis

### 🔐 Environment & Configuration
- `.env*` - Environment variable files
- `config.local.*` - Local configuration overrides

### 🛠️ Development Tools & Caches
- `.eslintcache` - ESLint cache
- `.prettiercache` - Prettier cache
- `.tailwindcss-cache` - Tailwind CSS cache
- `.turbo/` - Turbo build system cache

### 🧪 Testing & Coverage
- `coverage/` - Jest/testing coverage reports
- `test-results/` - Test output files
- `playwright-report/` - Playwright test reports

### 📝 Logs & Temporary Files
- `*.log` - All log files
- `tmp/`, `temp/` - Temporary directories
- `*.pid`, `*.seed` - Runtime data files

### 💻 Operating System Files
- `.DS_Store` - macOS Finder metadata
- `Thumbs.db` - Windows thumbnail cache
- `.Trash-*` - Linux trash files

### 🎨 IDE & Editor Files
- `.vscode/` - VS Code settings (with exceptions for shared settings)
- `.idea/` - JetBrains IDE files
- `*.swp`, `*.swo` - Vim swap files
- `*.sublime-*` - Sublime Text files

### 🚀 Deployment & Platform Files
- `.vercel/` - Vercel deployment
- `.netlify/` - Netlify deployment
- `.firebase/` - Firebase deployment
- `.aws-sam/` - AWS SAM deployment

### 🔒 Security & Sensitive Files
- `*.pem`, `*.key` - SSL certificates and keys
- `id_rsa*` - SSH keys
- `*.gpg` - GPG keys

### 📦 Miscellaneous
- `*.bak`, `*.backup` - Backup files
- `*.zip`, `*.tar.gz` - Archive files
- `.cache/` - General cache directories

## Best Practices

### ✅ What Should Be Tracked
- Source code files (`.js`, `.jsx`, `.ts`, `.tsx`)
- Configuration files (`package.json`, `next.config.js`, `tailwind.config.js`)
- Documentation (`.md` files)
- Static assets in `public/`
- Test files
- Shared VS Code settings (`.vscode/settings.json`)

### ❌ What Should NOT Be Tracked
- Dependencies (`node_modules/`)
- Build outputs (`.next/`, `dist/`, `out/`)
- Environment files (`.env*`)
- Cache files (`.eslintcache`, `.swc/`)
- OS-specific files (`.DS_Store`, `Thumbs.db`)
- IDE-specific files (`.idea/`, `.vscode/` except shared settings)
- Log files (`*.log`)
- Temporary files (`tmp/`, `*.tmp`)

## Maintenance

### Adding New Patterns
When adding new tools or dependencies:
1. Research what cache/temporary files they create
2. Add appropriate patterns to the relevant category
3. Test with `git check-ignore -v <filename>`
4. Document the new patterns

### Testing Ignore Patterns
```bash
# Test if a file would be ignored
git check-ignore -v filename

# See what files are currently tracked
git ls-files

# Check for untracked files
git status --porcelain
```

### Common Issues
- **Essential files ignored**: Use `git check-ignore -v` to debug
- **Files still tracked**: Use `git rm --cached <file>` to untrack
- **Pattern too broad**: Make patterns more specific

## Project-Specific Notes

This .gitignore is optimized for:
- **Next.js 14+** with App Router
- **React 18+** 
- **Tailwind CSS** for styling
- **Jest** for testing
- **ESLint** for linting
- **MDX** for content
- **Vercel** for deployment

The patterns ensure a clean repository while supporting modern development workflows.
