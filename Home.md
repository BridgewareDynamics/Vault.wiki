# Welcome to The Vault Wiki

**A Comprehensive Guide to Your Professional Research Organization Tool**

---

## 🎯 Overview

**The Vault** is a powerful, enterprise-grade desktop application engineered for researchers, investigators, legal professionals, and knowledge workers who demand systematic organization, extraction, and management of PDF documents and research materials. Built with cutting-edge technologies including Electron, React, and TypeScript, The Vault provides a sophisticated, intuitive interface that transforms how you handle document workflows.

### Current Version
**Version**: [1.0.0-prerelease.4](https://github.com/BridgewareDynamics/Vault/releases/tag/Vault-1.0.0-Prerelease-.4)

### Core Philosophy
The Vault is designed around the principle that research organization should be **powerful yet intuitive**, **flexible yet structured**, and **comprehensive yet efficient**. Every feature has been crafted with the professional researcher in mind, balancing advanced capabilities with user-friendly workflows.

---

## 🚀 Quick Start Navigation

### For New Users
- **[Getting Started Guide](#getting-started-with-the-vault)** - Your first steps with The Vault
- **[Installation & Setup](Installation-Setup)** - Complete setup instructions
- **[Basic Usage Guide](#your-first-steps)** - Learn the fundamentals

### For Power Users
- **[Advanced Features](Advanced-Features)** - Master the advanced capabilities
- **[Workflow Optimization](Workflow-Optimization)** - Optimize your research workflows
- **[Keyboard Shortcuts Reference](Keyboard-Shortcuts)** - Complete keyboard reference

### For Developers
- **[Architecture Overview](Architecture)** - Deep dive into the technical architecture
- **[Development Guide](Development)** - Set up your development environment
- **[API Reference](API-Reference)** - IPC handlers and component APIs
- **[Contributing Guidelines](Contributing)** - How to contribute to the project

---

## ✨ Core Features

### 📄 PDF Extraction & Processing
The Vault excels at PDF document processing with enterprise-grade capabilities:

- **High-Fidelity Conversion**: Extract individual pages from PDF documents as high-quality PNG images with pixel-perfect accuracy
- **Intelligent Batch Processing**: Process entire PDFs with real-time progress tracking, status updates, and error handling
- **Flexible Export Options**: Save extracted pages to custom directories, ZIP archives, or directly into your vault structure
- **Parent File Preservation**: Optionally preserve original PDF files alongside extracted pages for complete document history
- **Advanced PDF Handling**: Support for complex PDF structures, embedded fonts, and various PDF standards

### 🗂️ The Vault - Research Organization System
A sophisticated case-based filing system designed for professional research workflows:

#### Case Management
- **Hierarchical Case Structure**: Create and manage case files with unlimited nesting depth
- **Case Descriptions**: Add rich descriptions and metadata to each case
- **Case-Based Organization**: Logical grouping of related research materials
- **Persistent Storage**: Vault location is remembered across sessions

#### Category Tagging System
- **Custom Color-Coded Tags**: Create unlimited custom category tags with personalized colors
- **Multi-Level Tagging**: Assign tags to both cases and individual files
- **Visual Tag Indicators**: Instantly identify tagged items with color-coded visual indicators
- **Advanced Filtering**: Filter and search by category tags across your entire vault
- **Tag-Based Organization**: Organize research materials using a flexible tagging system

#### File Management
- **Intelligent File Operations**: Rename, delete, and organize files with inline editing
- **Drag-and-Drop Support**: Seamlessly add files to cases via drag-and-drop
- **Advanced Search**: Real-time search across case names and file names with tag filtering
- **Hierarchical Navigation**: Navigate through nested folders with intuitive breadcrumb navigation
- **Extraction Folders**: Automatically organize PDF extractions within case folders

### 🔍 PDF Security & Redaction Audit
Comprehensive PDF security analysis and redaction risk detection:

- **Overlay Redaction Detection**: Identifies potential insecure "overlay" redactions where black rectangles may have been drawn over text without removing underlying content
- **Advanced Security Auditing**: Comprehensive 12-point security analysis including:
  - Metadata analysis and hidden information detection
  - Embedded attachments and file structure analysis
  - Annotations, comments, and form fields
  - JavaScript and action detection
  - Digital signature verification
  - Incremental updates detection
  - Layer and thumbnail analysis
- **Risk Scoring**: Automated risk assessment with detailed scoring system
- **Report Generation**: Professional PDF audit reports with visual annotations
- **Detached Window Support**: Run audits in separate windows for multi-tasking

### 🖼️ Advanced File Viewing & Management

#### Thumbnail Generation
- **Multi-Format Support**: Automatic thumbnail generation for images, PDFs, and videos
- **High-Performance Processing**: 
  - Image thumbnails using Sharp library (industry-leading performance)
  - PDF page thumbnails (first page extraction)
  - Video thumbnails captured at optimal timestamps (10% duration or 1 second)
- **Intelligent Caching**: Cached thumbnails for improved performance and reduced processing time
- **Optimized Rendering**: Efficient thumbnail generation even for large files

#### Professional Image Viewer
- **Advanced Zoom Controls**: 
  - Zoom in/out with buttons and keyboard shortcuts (+/=, -, 0)
  - Live zoom percentage display
  - Double-click to zoom functionality
  - Smooth zoom animations
- **Pan & Navigation**: 
  - Drag-to-pan when zoomed in
  - Reset zoom button for quick return to default
  - Smooth animations and visual feedback
- **Full-Screen Viewer**: Dedicated viewer with comprehensive navigation controls
- **Keyboard Navigation**: Arrow keys to navigate between files in viewer

#### File Type Intelligence
- **Automatic Detection**: Automatic categorization of files (images, PDFs, videos, other)
- **Metadata Tracking**: File size, modification dates, and parent PDF relationships
- **Smart Organization**: Files are automatically organized by type for easy access

### 🔖 Bookmark System
A comprehensive bookmark management system for PDF research:

- **Context-Aware Bookmarks**: Create bookmarks directly from PDF viewer with automatic context capture
- **Automatic Thumbnail Generation**: Bookmarks automatically generate and store thumbnails for visual reference
- **Organized Library**: Browse and manage all bookmarks in a dedicated library interface
- **Hierarchical Organization**: Organize bookmarks in folders with unlimited nesting
- **Rich Metadata**: Add names, descriptions, notes, and tags to bookmarks
- **Quick Navigation**: Open bookmarked PDF pages directly from the library with one click
- **Visual Indicators**: See bookmark indicators in the PDF viewer for easy reference
- **Cross-Window Support**: Open bookmarks from detached editor windows in the main window

### 📝 Word Editor
A full-featured rich text editor built on the Lexical framework:

- **Professional Text Editing**: Full-featured word processor with rich text formatting
- **Comprehensive Formatting**: Bold, italic, underline, font sizes (8pt-72pt), text alignment
- **Complete File Management**: Create, save, delete, and export text files
- **Text Library**: Browse and manage all your text files in one centralized location
- **Multi-Window Editing**: Detached windows for multi-document workflows
- **Auto-Save Drafts**: Automatic draft saving to localStorage with intelligent debouncing
- **Data Protection**: Unsaved changes detection with confirmation dialogs
- **Keyboard Shortcuts**: Complete keyboard shortcut support (Ctrl+S, Ctrl+N, Ctrl+B, etc.)
- **Text Statistics**: Word count, sentence count, and comprehensive text analysis
- **Export Support**: Export to TXT (PDF, DOCX, RTF planned for future releases)

### 🎨 User Experience Excellence

#### Modern Interface Design
- **Cyberpunk-Themed UI**: Modern, professional interface with cyberpunk aesthetic
- **Smooth Animations**: Framer Motion-powered animations for fluid user experience
- **Responsive Design**: Adapts seamlessly to different screen sizes and resolutions
- **Visual Feedback**: Real-time toast notifications and progress bars for all operations

#### Keyboard Shortcuts
- **Dialog Controls**: Enter to confirm, Escape to cancel in dialogs
- **File Navigation**: Arrow keys to navigate between files in viewer
- **Zoom Controls**: +/= (zoom in), - (zoom out), 0 (reset)
- **Window Management**: Escape to close viewers and dialogs
- **Editor Shortcuts**: Complete keyboard shortcut support in Word Editor

---

## 🏗️ Technical Architecture

### Technology Stack

#### Frontend Technologies
- **React 18.2**: Modern UI library with hooks and functional components
- **TypeScript 5.3**: Type-safe development with strict type checking
- **TailwindCSS 3.4**: Utility-first CSS framework for rapid UI development
- **Framer Motion 10.16**: Production-ready animation library for React
- **Lexical 0.19**: Rich text editing framework for Word Editor
- **Lucide React 0.303**: Modern icon library

#### Backend Technologies
- **Electron 28.1**: Cross-platform desktop application framework
- **Node.js 20+**: Modern JavaScript runtime with latest features

#### Processing Libraries
- **PDF.js 3.11.174**: Mozilla's industry-leading PDF rendering library
- **Sharp 0.33.2**: High-performance image processing library
- **PyMuPDF (fitz)**: Python library for advanced PDF security auditing

#### Development Tools
- **Vitest 1.1.0**: Fast unit test framework with excellent DX
- **Testing Library**: Simple and complete testing utilities
- **Vite 5.0**: Next-generation frontend build tool
- **Electron Builder 24.9**: Professional application packaging

### Architecture Principles

#### Security-First Design
- **Path Validation**: All file paths are validated before operations to prevent directory traversal attacks
- **Context Isolation**: Renderer process cannot access Node.js directly, ensuring security
- **Safe IPC**: Only whitelisted operations are exposed through IPC
- **Input Sanitization**: Folder and file names are validated and sanitized

#### Performance Optimization
- **Code Splitting**: Intelligent code splitting for optimal bundle sizes
- **Lazy Loading**: Components are loaded on-demand for faster initial load
- **Thumbnail Caching**: Cached thumbnails reduce processing overhead
- **Memory Management**: Efficient memory usage for large document sets

#### Maintainability
- **TypeScript Strict Mode**: Comprehensive type safety throughout the codebase
- **Component-Based Architecture**: Modular React components for easy maintenance
- **Separation of Concerns**: Clear separation between UI and business logic
- **Comprehensive Testing**: Full test coverage with unit, component, and integration tests

---

## 📚 Wiki Documentation Structure

This wiki is organized into comprehensive sections to help you master The Vault:

### Getting Started
- **Getting Started Guide** - Your first steps with The Vault
- **Installation & Setup** - Complete installation instructions
- **Basic Usage Guide** - Learn the fundamentals

### User Guides
- **PDF Extraction Guide** - Master PDF extraction workflows
- **Vault Organization Guide** - Organize your research effectively
- **PDF Security Audit Guide** - Use the PDF audit system
- **Bookmark System Guide** - Leverage the bookmark system
- **Word Editor Guide** - Use the rich text editor
- **Keyboard Shortcuts Reference** - Complete keyboard reference

### Advanced Topics
- **Advanced Features** - Explore advanced capabilities
- **Workflow Optimization** - Optimize your research workflows
- **Best Practices** - Professional research organization strategies
- **Troubleshooting Guide** - Solve common issues

### Developer Resources
- **Architecture Overview** - Deep dive into technical architecture
- **Development Guide** - Set up your development environment
- **API Reference** - IPC handlers and component APIs
- **Contributing Guidelines** - How to contribute to the project
- **Testing Guide** - Comprehensive testing documentation

---

## 🎓 Learning Path

### Beginner Path
1. Start with the **Getting Started Guide** (below)
2. Follow the **Basic Usage Guide**
3. Learn **PDF Extraction**
4. Explore **Vault Organization**

### Intermediate Path
1. Master **Bookmark System**
2. Learn **Word Editor**
3. Study **Keyboard Shortcuts**
4. Review **Best Practices**

### Advanced Path
1. Explore **Advanced Features**
2. Optimize with **Workflow Optimization**
3. Study **Architecture Overview**
4. Contribute with **Contributing Guidelines**

---

## 🔗 Quick Links

### Essential Resources
- **[Main Repository](https://github.com/BridgewareDynamics/Vault)** - Source code and issues
- **[Latest Release](https://github.com/BridgewareDynamics/Vault/releases/tag/Vault-1.0.0-Prerelease-.4)** - Current version download
- **[README.md](../README.md)** - Project overview and documentation
- **[CHANGELOG.md](../CHANGELOG.md)** - Version history and release notes
- **[LICENSE](../LICENSE)** - License terms and conditions
- **[CONTRIBUTING.md](../CONTRIBUTING.md)** - Contribution guidelines

### Support & Community
- **Issues**: Report bugs and request features on GitHub
- **Email**: Bridgewarefreelance@gmail.com for commercial inquiries
- **License Questions**: Contact Bridgeware Dynamics for licensing information

---

## 📊 Project Status

### Current Release
**Version**: [1.0.0-prerelease.4](https://github.com/BridgewareDynamics/Vault/releases/tag/Vault-1.0.0-Prerelease-.4)

### Release Status
This is a **prerelease version**. Features and APIs may change before the stable 1.0.0 release.

### Recent Updates
- ✅ Comprehensive bookmark management system
- ✅ Full-featured word editor with Lexical framework
- ✅ PDF Security & Redaction Audit system
- ✅ Category tagging system for cases and files
- ✅ Advanced image viewer with zoom controls
- ✅ Video thumbnail generation
- ✅ Atomic write pattern for data integrity

### Upcoming Features
- 🔄 Batch PDF extraction (multiple PDFs at once)
- 🔄 PDF password support
- 🔄 Custom thumbnail sizes
- 🔄 Export vault to different formats
- 🔄 Cloud storage integration
- 🔄 Tag editing and deletion

---

## 🛡️ License & Usage

### License Type
**The Vault Proprietary License**

### Personal Use
✅ **Free for personal, non-commercial use**
- Use The Vault for personal projects and research
- View and study the source code for educational purposes
- Modify the software for your own personal use (keep modifications private)

### Commercial Use
⚠️ **Requires explicit written permission from Bridgeware Dynamics**
- Use by businesses or corporations
- Use in client projects or work-for-hire
- Any revenue-generating activity

### Restrictions
- ❌ No redistribution or sharing of the software
- ❌ No hosting on public repositories without permission
- ❌ No selling or licensing of the software
- ✅ Must maintain all copyright notices

**For commercial use inquiries**: Contact Bridgeware Dynamics at Bridgewarefreelance@gmail.com

---

## 🙏 Acknowledgments

The Vault is built on the shoulders of giants:

- **PDF.js** - Mozilla's PDF rendering library (Apache 2.0)
- **Electron** - Cross-platform desktop application framework (MIT/BSD)
- **React** - UI library (MIT)
- **Framer Motion** - Animation library
- **Lucide Icons** - Icon library
- **Vitest** - Fast unit test framework
- **Testing Library** - Simple and complete testing utilities
- **Sharp** - High-performance image processing (Apache 2.0)
- **Lexical** - Rich text editing framework
- **PyMuPDF** - Advanced PDF processing for security audits

---

## 🎯 Mission Statement

**The Vault** - *Organize your research, extract your insights.*

We believe that research organization should be powerful, intuitive, and efficient. The Vault is designed to transform how professionals handle document workflows, making complex research organization tasks simple and enjoyable.

---

## 📝 Wiki Maintenance

This wiki is actively maintained and updated with each release. If you find any inaccuracies or have suggestions for improvement, please:

1. Open an issue on GitHub
2. Contact the maintainers
3. Submit a pull request (subject to license terms)

---

**Last Updated**: January 2025  
**Wiki Version**: 1.0.0  
**Maintained by**: Bridgeware Dynamics

---

*Welcome to The Vault. Let's organize your research together.*