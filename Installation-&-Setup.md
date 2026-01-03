# Installation & Setup

**Complete Installation Guide for The Vault**

---

## 📦 Current Release

**Latest Version**: [v1.0.0-prerelease.4](https://github.com/BridgewareDynamics/Vault/releases/tag/Vault-1.0.0-Prerelease-.4)

**Release Date**: December 31, 2024

> **Note**: This is a prerelease version. Features and APIs may change before the stable 1.0.0 release.

### What's New in v1.0.0-prerelease.4

- ✅ **Bookmark System**: Comprehensive bookmark management for PDF pages
- ✅ **Word Editor**: Full-featured rich text editor built on Lexical framework
- 🔧 **Critical Fixes**: JSON consistency (atomic writes) and window management improvements

For complete release notes, see the [GitHub Release Page](https://github.com/BridgewareDynamics/Vault/releases/tag/Vault-1.0.0-Prerelease-.4).

---

## 📋 Prerequisites

### System Requirements

> **⚠️ Platform Support Notice**: 
> - **Windows**: ✅ Fully supported (Windows 10/11)
> - **macOS**: 🚧 Work in progress - Coming soon
> - **Linux**: 🚧 Work in progress - Coming soon
> 
> Currently, The Vault is only officially supported on **Windows**. macOS and Linux support are actively being developed and will be available in future releases.

### Required Software

- **Operating System**: 
  - **Windows 10/11** (✅ Currently Supported)
  - **macOS 10.15+** (🚧 Work in Progress)
  - **Linux (Ubuntu 20.04+)** (🚧 Work in Progress)
- **Node.js**: Version 20.x or higher (required for development builds)
- **npm**: Version 9.x or higher (comes with Node.js)
- **Git**: For cloning the repository (required for development)

### Hardware Recommendations

- **RAM**: 4GB minimum, 8GB+ recommended for large PDF processing
- **Storage**: 500MB for application, plus space for your vault directory
- **Display**: 1280x720 minimum resolution, 1920x1080+ recommended
- **CPU**: Modern multi-core processor recommended for PDF extraction

---

## 🚀 Installation Methods

### Method 1: Pre-built Installer (Recommended for End Users)

> **Note**: Currently, pre-built installers are only available for **Windows**. macOS and Linux installers will be available in future releases.

#### Windows Installation

1. **Download the Installer**
   - Visit the [GitHub Releases](https://github.com/BridgewareDynamics/Vault/releases) page
   - Download the latest Windows installer: `Vault Setup 1.0.0.exe`
   - The installer is an NSIS (Nullsoft Scriptable Install System) package

2. **Run the Installer**
   - Locate the downloaded `.exe` file
   - Right-click and select "Run as administrator" (recommended)
   - If Windows Defender SmartScreen appears, click "More info" then "Run anyway" (for unsigned builds, the windows defender message will 
     always appear. This is normal and not unusual, we are attempting to secure funds for a windows license. )

3. **Installation Wizard**
   - **Welcome Screen**: Click "Next" to begin
   - **License Agreement**: Review and accept the license terms
   - **Installation Location**: 
     - Default: `C:\Program Files\Vault\`
     - Recommended: `C:\Users\[YourUsername]\AppData\Local\Vault\` (avoids admin permissions)
     - Click "Browse" to choose a custom location
   - **Shortcuts**: 
     - ✅ Create desktop shortcut (recommended)
     - ✅ Create start menu shortcut (recommended)
   - **Ready to Install**: Review settings and click "Install"
   - **Installation Complete**: Click "Finish" to launch The Vault

4. **First Launch**
   - The Vault will launch automatically after installation
   - You may see a Windows Defender warning for unsigned builds (expected)
   - Follow the [Getting Started Guide](Getting-Started) for initial setup

#### Installation Locations

**Default Installation Path**:
```
C:\Program Files\Vault\
```

**User Data Directory** (where vault and settings are stored):
```
%USERPROFILE%\AppData\Roaming\pdftract\
```

**Log Files**:
```
%USERPROFILE%\AppData\Roaming\pdftract\logs\
```

### Method 2: Development Build (For Developers)

If you want to build from source, contribute to the project, or customize The Vault:

#### Step 1: Clone the Repository

```bash
git clone https://github.com/BridgewareDynamics/Vault.git
cd Vault
```

**Note**: Repository access is subject to license terms. See [LICENSE](../LICENSE) for details.

#### Step 2: Install Dependencies

```bash
npm ci
```

This command:
- Installs all dependencies using exact versions from `package-lock.json`
- Ensures reproducible builds across different environments
- Takes a few minutes on first run

**Troubleshooting**:
- If `npm ci` fails, try deleting `node_modules` and `package-lock.json`, then run `npm install`
- Ensure Node.js version is 20.x or higher: `node --version`
- Ensure npm version is 9.x or higher: `npm --version`

#### Step 3: Verify Installation

```bash
# Check Node.js version (must be 20.x+)
node --version

# Check npm version (must be 9.x+)
npm --version

# Run linting to verify setup
npm run lint
```

#### Step 4: Run in Development Mode

```bash
npm run electron:dev
```

This command will:
1. Build the Electron main process (`dist-electron/`)
2. Start the Vite dev server on port 5173
3. Launch the Electron application window
4. Enable hot module replacement (HMR) for React components

**Development Server Details**:
- Frontend dev server: `http://localhost:5173`
- Hot reload: Enabled for React components
- DevTools: Enabled in development mode
- Logging: Console output for debugging

**First Run**:
- The first build may take 1-2 minutes
- Subsequent runs are faster due to caching
- The Electron window will open automatically

---

## 🛠️ Development Scripts

### Build Commands

```bash
# Build Electron main process only
npm run build:electron

# Build React frontend only
npm run build

# Build both frontend and Electron main process
npm run build:all

# Preview production build (test built app)
npm run preview
```

### Development Commands

```bash
# Run only the frontend dev server (useful for UI-only development)
npm run dev

# Run full Electron app in development mode
npm run electron:dev

# Run tests
npm run test

# Run tests in watch mode (auto-rerun on changes)
npm run test:watch

# Run tests with interactive UI
npm run test:ui

# Run tests with coverage report
npm run test:coverage

# Run tests with CI coverage thresholds
npm run test:coverage:ci
```

### Code Quality

```bash
# Run ESLint to check code quality
npm run lint

# Auto-fix linting issues where possible
npm run lint -- --fix
```

---

## 📦 Production Build

### Building the Installer

> **Build Note**: While build configurations exist for macOS and Linux in `electron-builder.json`, these platforms are not yet fully tested or supported. Production builds are currently only recommended for Windows.

```bash
npm run electron:build
```

This command will:
1. Clean previous release builds
2. Build both frontend and Electron main process
3. Create platform-specific installers:
   - **Windows**: NSIS installer (`.exe`) in `release/`
   - **macOS**: DMG file (🚧 Not fully supported)
   - **Linux**: AppImage (🚧 Not fully supported)

### Build Output Locations

**Compiled Files**:
- Frontend: `dist/` directory
- Electron main process: `dist-electron/` directory

**Installers/Executables**:
- Windows installer: `release/Vault Setup X.X.X.exe`
- macOS DMG: `release/Vault-X.X.X.dmg` (🚧 Work in progress)
- Linux AppImage: `release/Vault-X.X.X.AppImage` (🚧 Work in progress)

### Individual Build Steps

If you need to build components separately:

```bash
# Build frontend only
npm run build

# Build Electron main process only
npm run build:electron

# Build both (frontend + Electron)
npm run build:all
```

---

## 📁 Project Structure

Understanding the project structure helps with development and troubleshooting:

```
Vault/
├── electron/                      # Electron main process
│   ├── main.ts                   # Main entry point
│   ├── preload.ts                # Preload script (IPC bridge)
│   ├── python/                   # Python scripts for PDF auditing
│   │   ├── pdf_security_audit.py
│   │   ├── pdf_redaction_audit.py
│   │   └── requirements.txt
│   └── utils/                    # Utility modules
│       ├── archiveConfig.ts      # Vault configuration
│       ├── archiveMarker.ts      # Archive validation
│       ├── bookmarkStorage.ts   # Bookmark data management
│       ├── generateAuditReport.ts # PDF audit report generation
│       ├── logger.ts            # Logging utility
│       ├── pathValidator.ts     # Path validation
│       ├── pdfExtractor.ts      # PDF processing
│       ├── pdfRedactionAudit.ts # PDF redaction auditing
│       ├── settings.ts          # Application settings
│       └── thumbnailGenerator.ts # Thumbnail generation
├── src/                          # React application
│   ├── components/              # React components
│   │   ├── Archive/            # Vault-specific components
│   │   ├── Bookmarks/          # Bookmark system components
│   │   ├── Settings/           # Settings panel
│   │   ├── Toast/              # Toast notification system
│   │   ├── WordEditor/         # Word editor components
│   │   └── ...                 # Other UI components
│   ├── contexts/               # React contexts
│   │   └── WordEditorContext.tsx
│   ├── hooks/                  # Custom React hooks
│   │   ├── useArchive.ts       # Vault management
│   │   ├── useArchiveExtraction.ts # Vault PDF extraction
│   │   ├── useCategoryTags.ts  # Category tag management
│   │   ├── usePDFExtraction.ts # Standard PDF extraction
│   │   ├── useRedactionAudit.ts # PDF redaction auditing
│   │   ├── useSettings.ts      # Settings management
│   │   └── useWordEditorState.ts # Word editor state
│   ├── types/                   # TypeScript type definitions
│   ├── utils/                   # Utility functions
│   │   ├── errorMessages.ts    # Error message formatting
│   │   ├── logger.ts           # Renderer process logging
│   │   ├── memoryManager.ts    # Memory management
│   │   └── settingsContext.tsx # Settings context
│   └── test-utils/             # Testing utilities and mocks
├── build/                       # Build assets
│   ├── icon.ico                # Windows icon
│   ├── icon.png                # macOS/Linux icon
│   ├── entitlements.mac.plist  # macOS entitlements
│   └── win-sign.js             # Windows code signing script
├── dist/                        # Built frontend (generated)
├── dist-electron/              # Built Electron main (generated)
├── release/                     # Production installers (generated)
├── scripts/                     # Build scripts
│   ├── clean-release.js        # Clean release directory
│   ├── electron-build.mjs      # Electron build script
│   ├── embed-icon-after-pack.cjs # Icon embedding
│   └── generate-icon.js       # Icon generation
├── .github/                     # GitHub configuration
│   └── workflows/
│       └── build.yml           # CI/CD workflow
├── electron-builder.json        # Electron Builder configuration
├── electron-build.config.js     # Electron build configuration
├── package.json                 # Project dependencies and scripts
├── tsconfig.json               # TypeScript configuration
├── tsconfig.node.json          # Node.js TypeScript config
├── vite.config.ts              # Vite configuration
└── vitest.config.ts            # Vitest test configuration
```

---

## 🔧 Configuration Files

### Key Configuration Files

**`package.json`**:
- Project metadata and dependencies
- npm scripts for building and development
- Electron Builder configuration

**`electron-builder.json`**:
- Platform-specific build configurations
- Installer settings
- Code signing configuration

**`vite.config.ts`**:
- Frontend build configuration
- Path aliases (`@/` for `src/`, `@electron/` for `electron/`)
- Code splitting configuration

**`tsconfig.json`**:
- TypeScript compiler options
- Strict type checking enabled
- Path alias resolution

---

## 🐛 Troubleshooting Installation

### Common Installation Issues

#### Issue: `npm ci` fails with dependency errors

**Solution**:
```bash
# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# On Windows:
rmdir /s node_modules
del package-lock.json

# Reinstall dependencies
npm install
```

#### Issue: Electron app doesn't launch

**Solution**:
```bash
# Ensure both frontend and Electron main process are built
npm run build:all

# Verify dist-electron/ directory exists
ls dist-electron/  # Unix/Mac
dir dist-electron\  # Windows

# Check package.json main field points to correct path
# Should be: "main": "dist-electron/electron/main.cjs"
```

#### Issue: Port 5173 already in use

**Solution**:
```bash
# Find and kill process using port 5173
# Windows:
netstat -ano | findstr :5173
taskkill /PID <PID> /F

# Unix/Mac:
lsof -ti:5173 | xargs kill
```

#### Issue: Build fails with TypeScript errors

**Solution**:
```bash
# Run linting to see specific errors
npm run lint

# Ensure all imports use correct path aliases
# Use @/ for src/ and @electron/ for electron/

# Check that all types are properly defined
# Review TypeScript errors in terminal output
```

#### Issue: Windows Defender flags the installer

**Solution**:
- This is expected for unsigned builds
- Click "More info" then "Run anyway"
- For production, code signing certificates are required (see [PRODUCTION_READINESS.md](../PRODUCTION_READINESS.md))

---

## 🔐 Security Considerations

### Development Builds

- DevTools are enabled in development mode
- Code is not minified or obfuscated
- Source maps are available for debugging
- Not recommended for production use

### Production Builds

- DevTools are disabled
- Code is minified and optimized
- Source maps are excluded
- Code signing recommended (see [PRODUCTION_READINESS.md](../PRODUCTION_READINESS.md))

---

## 📚 Next Steps

After installation:

1. **First Launch**: Follow the [Getting Started Guide](Getting-Started)
2. **Learn Features**: Explore the [Feature Guides](Home#-wiki-documentation-structure)
3. **Development**: Check the [Development Guide](Development) for contributors
4. **Troubleshooting**: See the [Troubleshooting Guide](Troubleshooting-Guide) for common issues

---

## 🔗 Related Documentation

- **[Getting Started](Getting-Started)** - Your first steps with The Vault
- **[Development Guide](Development)** - Development setup and workflow
- **[Production Readiness](../PRODUCTION_READINESS.md)** - Production deployment requirements
- **[Contributing Guidelines](../CONTRIBUTING.md)** - How to contribute to the project
- **[GitHub Releases](https://github.com/BridgewareDynamics/Vault/releases)** - All release versions

---

## 💡 Installation Tips

1. **Use Latest Release**: Always download from the [latest release page](https://github.com/BridgewareDynamics/Vault/releases/tag/Vault-1.0.0-Prerelease-.4)
2. **Check System Requirements**: Ensure your system meets minimum requirements
3. **Admin Rights**: Installation may require administrator privileges on Windows
4. **Antivirus**: Some antivirus software may flag unsigned installers (expected)
5. **Clean Install**: If upgrading, uninstall previous version first for clean installation

---

**Need Help?** If you encounter issues during installation, check the [Troubleshooting Guide](Troubleshooting-Guide) or open an issue on [GitHub](https://github.com/BridgewareDynamics/Vault/issues).
