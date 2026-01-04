# Getting Started with The Vault

**Your First Steps to Professional Research Organization**

---

## 🎯 Welcome

Welcome to **The Vault**! This guide will help you get started with the application, from installation to your first research project. Whether you're a researcher, investigator, legal professional, or knowledge worker, this guide will get you up and running quickly.

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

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

## 🚀 Installation

### Option 1: Using Pre-built Installer (Recommended for End Users)

> **Note**: Currently, pre-built installers are only available for **Windows**. macOS and Linux installers will be available in future releases.

1. **Download the Installer**
   - Visit the [GitHub Releases](https://github.com/BridgewareDynamics/Vault/releases) page
   - Download the latest Windows installer: `Vault Setup X.X.X.exe`
   - The installer is an NSIS (Nullsoft Scriptable Install System) package

2. **Run the Installer**
   - Locate the downloaded `.exe` file
   - Right-click and select "Run as administrator" (recommended)
   - If Windows Defender SmartScreen appears, click "More info" then "Run anyway" (for unsigned builds)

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
   - Follow the steps below for initial setup

### Option 2: Development Build (For Developers)

If you want to build from source or contribute to the project:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/BridgewareDynamics/Vault.git
   cd Vault
   ```
   **Note**: Repository access is subject to license terms. See [LICENSE](../LICENSE) for details.

2. **Install Dependencies**
   ```bash
   npm ci
   ```

3. **Run in Development Mode**
   ```bash
   npm run electron:dev
   ```

For complete development setup instructions, see the [Installation & Setup](Installation-Setup) guide.

---

## 🎬 First Launch

### Initial Setup

When you first launch The Vault, you'll see the **Welcome Screen** with three main options:

1. **Select file** - Extract pages from a PDF document
2. **The Vault** - Access your research organization system
3. **PDF Audit** - Analyze PDF security and redaction risks

### Welcome Screen Features

The welcome screen provides:
- **Modern Cyberpunk UI**: Sleek, professional interface design
- **Clear Navigation**: Intuitive buttons for main functions
- **Quick Access**: Direct access to core features
- **Settings Panel**: Access to application settings (gear icon)

---

## 📄 Your First PDF Extraction

Let's start with extracting pages from a PDF document:

### Step 1: Select a PDF File

1. Click **"Select file"** on the welcome screen
2. Navigate to a PDF file on your system
3. Select the file and click **Open**

### Step 2: Monitor Extraction Progress

Once you select a PDF:
- **Automatic Extraction**: The extraction process begins automatically
- **Progress Bar**: Watch real-time progress in the progress bar
- **Status Messages**: View detailed status messages during extraction
- **Live Preview**: See extracted pages appear in the gallery as they're processed

### Step 3: Review Extracted Pages

After extraction completes:
- **Gallery View**: All extracted pages are displayed in a grid gallery
- **Thumbnail Preview**: Each page shows as a thumbnail image
- **Page Navigation**: Click any page to view it in full size
- **Image Viewer**: Use the viewer to zoom, pan, and navigate pages

### Step 4: Save Your Extracted Pages

1. Click the **"Save"** button (or use the toolbar)
2. Choose a save directory when prompted
3. Configure save options:
   - **Save parent file**: Include the original PDF alongside extracted pages
   - **Save to ZIP**: Package everything in a ZIP archive
   - **Folder name**: Organize in a named folder (optional)
4. Click **"Save"** to export

**Save Options Explained**:
- **Save parent file**: Preserves the original PDF for reference
- **Save to ZIP**: Creates a single ZIP file containing all pages
- **Folder name**: Creates a subfolder with your specified name

---

## 🗂️ Setting Up Your Vault

The Vault is your research organization system. Let's set it up:

### Step 1: Select Vault Location

1. Click **"The Vault"** from the welcome screen
2. **First Time Setup**: You'll be prompted to select a directory
   - Choose a location with sufficient storage space
   - Avoid system directories (Program Files, etc.)
   - Recommended: Use a dedicated folder like `Documents/TheVault`
3. **Location Persistence**: The vault location is saved and remembered for future sessions

### Step 2: Create Your First Case

1. Click **"Start Case File"** button
2. Enter a descriptive case name (e.g., "Research Project 2024", "Legal Case XYZ")
3. **Optional**: Add a case description for additional context
4. **Optional**: Assign a category tag (create tags first if needed)
5. Click **"Create"** to create the case

**Case Naming Tips**:
- Use descriptive, meaningful names
- Include dates or project codes if relevant
- Keep names concise but informative
- Avoid special characters that might cause issues

### Step 3: Add Files to Your Case

1. **Drag and Drop**: Simply drag files from your file explorer into the case view
2. **Add Files Button**: Click **"Add Files"** and select files from the dialog
3. Files are automatically copied into the case folder

**Supported File Types**:
- **PDFs**: Document files for extraction and viewing
- **Images**: JPG, PNG, GIF, WebP, and more
- **Videos**: MP4, AVI, MOV, MKV, WebM
- **Text Files**: TXT, MD, and other text formats
- **Other**: Any file type (stored for reference)

### Step 4: Extract PDFs Within Cases

1. Click on a PDF file in your case
2. Click the **play button** or use the **PDF options dropdown**
3. Configure extraction settings:
   - **Create new extraction folder**: Creates a dedicated folder for pages
   - **Folder name**: Name your extraction folder
   - **Save parent PDF**: Optionally include the original PDF
4. Click **"Extract"** to begin extraction

**Extraction Folder Structure**:
```
Case-Name/
├── document.pdf
└── Extraction-Folder-1/
    ├── .parent-pdf (metadata file)
    ├── document.pdf (optional parent file)
    ├── page-1.png
    ├── page-2.png
    └── ...
```

---

## 🔍 Using PDF Security Audit

The Vault includes comprehensive PDF security and redaction audit capabilities:

### Step 1: Access PDF Audit

**From Welcome Screen**:
1. Click **"PDF Audit"** on the welcome screen
2. Select a PDF file when prompted
3. The Security Checker Modal opens

**From Vault**:
1. Navigate to a PDF file in your vault
2. Click the **PDF options dropdown** (three dots icon)
3. Click **"PDF Audit"**
4. The Security Checker Modal opens with the PDF pre-selected

### Step 2: Configure Audit Settings

1. **Select PDF**: Choose the PDF file to audit (if not pre-selected)
2. **Audit Configuration**:
   - **Include Security Audit**: Enable comprehensive security analysis
   - **Black Threshold**: Adjust sensitivity for overlay detection (default: 0.15)
   - **Min Overlap Area**: Minimum overlap to flag (default: 4.0)
   - **Min Hits**: Minimum overlaps per page to flag (default: 1)

### Step 3: Run the Audit

1. Click **"Run Security Audit"** button
2. **Monitor Progress**: Watch real-time progress messages
3. **Wait for Completion**: The audit may take a few moments depending on PDF size

### Step 4: Review Audit Results

After the audit completes, you'll see:

- **Overlay Redaction Risks**: Pages with potential insecure redactions
- **Security Findings**: Comprehensive security analysis including:
  - Metadata presence and details
  - Hidden text detection
  - Embedded attachments
  - Annotations and comments
  - Form fields
  - JavaScript and actions
  - Digital signatures
  - Incremental updates
- **Risk Score**: Overall security risk assessment
- **Flagged Pages**: Specific pages with security concerns

### Step 5: Export Audit Report

1. Click **"Export Report"** or **"Save Report"** button
2. Choose save location
3. A comprehensive PDF report is generated with all findings

**Detached Window Support**:
- Click the detach icon to open audit in a separate window
- Work on other tasks while audit runs
- Reattach the window when done

---

## 🔖 Using Bookmarks

Bookmarks help you quickly reference important PDF pages:

### Creating a Bookmark

1. Open a PDF in the viewer (click any PDF file)
2. Navigate to the page you want to bookmark
3. Click the **bookmark icon** or use the bookmark button
4. Fill in bookmark details:
   - **Name**: Descriptive name for the bookmark
   - **Description**: Optional description
   - **Notes**: Additional notes or observations
   - **Tags**: Optional tags for organization
5. Click **"Create"** to save the bookmark

**Automatic Features**:
- Thumbnail is automatically generated and stored
- PDF path and page number are automatically captured
- Timestamp is automatically added

### Accessing Your Bookmarks

1. Click the **bookmark icon** in the toolbar
2. Browse your bookmarks in the bookmark library
3. Use folders to organize bookmarks hierarchically
4. Search and filter bookmarks by name, description, or tags
5. Click **"Open"** on any bookmark to navigate directly to that PDF page

### Organizing Bookmarks

- **Create Folders**: Organize bookmarks in folders
- **Move Bookmarks**: Drag bookmarks between folders
- **Edit Details**: Update bookmark name, description, notes, or tags
- **Delete**: Remove bookmarks you no longer need

---

## 📝 Using the Word Editor

The Vault includes a full-featured rich text editor:

### Opening the Editor

1. Click the **word editor icon** in the toolbar
2. Choose to:
   - **Create a new file**: Start with a blank document
   - **Open existing file**: Browse your text library

### Text Formatting

Use the toolbar or keyboard shortcuts:

- **Bold**: `Ctrl+B` / `Cmd+B`
- **Italic**: `Ctrl+I` / `Cmd+I`
- **Underline**: `Ctrl+U` / `Cmd+U`
- **Font Size**: 8pt to 72pt (dropdown menu)
- **Text Alignment**: Left, center, right, justify

### File Management

- **New File**: `Ctrl+N` / `Cmd+N`
- **Save File**: `Ctrl+S` / `Cmd+S`
- **Text Library**: Browse all your text files
- **Delete File**: Remove files you no longer need

### Detached Editor Mode

1. Click the **detach button** in the editor
2. Editor opens in a separate window
3. Work on multiple documents simultaneously
4. **Reattach**: Return editor to main window
5. **Cross-Window Support**: Bookmarks opened from detached editor open in main window

**Auto-Save Features**:
- Drafts are automatically saved to localStorage
- Unsaved changes are detected
- Confirmation dialogs prevent accidental data loss

---

## 🏷️ Category Tags

Organize your research with custom category tags:

### Creating Tags

1. Click the **tag selector** in case creation or file management
2. Click **"Create New Tag"**
3. Enter a tag name
4. Choose a color for visual identification
5. Click **"Create"** to save the tag

### Assigning Tags

- **To Cases**: Assign tags when creating or editing cases
- **To Files**: Assign tags to individual files in your vault
- **Visual Indicators**: Tags appear as colored indicators on cases and files

### Filtering by Tags

1. Use the **tag selector** in the vault view
2. Select a tag to filter
3. View only cases/files with that tag
4. Clear filter to show all items

---

## ⌨️ Essential Keyboard Shortcuts

Master these shortcuts for efficient workflow:

### General Navigation
- **Enter**: Confirm in dialogs
- **Escape**: Cancel dialogs, close viewers
- **Arrow Keys**: Navigate between files in viewer

### Image Viewer
- **+/=**: Zoom in
- **-**: Zoom out
- **0**: Reset zoom
- **Double-click**: Toggle zoom
- **Drag**: Pan when zoomed

### Word Editor
- **Ctrl+S** / **Cmd+S**: Save file
- **Ctrl+N** / **Cmd+N**: New file
- **Ctrl+B** / **Cmd+B**: Toggle bold
- **Ctrl+I** / **Cmd+I**: Toggle italic
- **Ctrl+U** / **Cmd+U**: Toggle underline
- **Ctrl+Z** / **Cmd+Z**: Undo
- **Ctrl+Shift+Z** / **Cmd+Shift+Z**: Redo

---

## 🎯 Best Practices

### Case Organization

1. **Separate Projects**: Create separate cases for different research projects
2. **Descriptive Names**: Use clear, descriptive case names
3. **Consistent Structure**: Maintain consistent folder structures across cases
4. **Regular Review**: Periodically review and organize your vault

### File Management

1. **Keep Originals**: Save parent PDFs alongside extractions
2. **Use Folders**: Organize files into logical folders
3. **Naming Conventions**: Use consistent naming for extraction folders
4. **Tag Everything**: Use category tags to organize and filter

### PDF Security Auditing

1. **Audit Before Sharing**: Always audit PDFs before public release
2. **Review Flagged Pages**: Manually verify all flagged pages
3. **Save Reports**: Export and save audit reports for documentation
4. **Regular Audits**: Periodically audit important documents

### Performance Tips

1. **Local Storage**: Keep vault directory on local drive (not network)
2. **Regular Cleanup**: Remove files you no longer need
3. **Thumbnail Cache**: Thumbnails are cached for performance
4. **Large Files**: Be patient with very large PDFs (>100MB)

---

## 🐛 Troubleshooting

### Common Issues

**PDF Extraction Fails**:
- Verify PDF is not corrupted
- Ensure PDF is not password-protected
- Try with a simpler PDF file first

**Vault Directory Selection Fails**:
- Ensure you have write permissions
- Avoid system directories (especially on Windows)
- Try selecting a directory in your user folder

**PDF Audit Fails**:
- Ensure Python dependencies are installed (for development builds)
- Check that PDF is not corrupted
- Verify PDF is not password-protected
- Check Python path is configured correctly

**Files Not Appearing**:
- Refresh the vault view (navigate away and back)
- Check file permissions
- Verify files were actually copied

**Thumbnails Not Generating**:
- Wait a few moments for large files
- Check file permissions
- Verify file types are supported

### Platform-Specific Notes

**Windows**:
- ✅ Fully supported and tested
- Avoid installing in Program Files directory
- Windows Defender may flag unsigned executables (expected for development builds)

**macOS** (🚧 Work in Progress):
- Development builds may work but are not fully tested
- Gatekeeper may require manual approval for unsigned builds
- Full support coming in future releases

**Linux** (🚧 Work in Progress):
- Development builds may work but are not fully tested
- AppImage requires FUSE to be installed
- Full support coming in future releases

For more detailed troubleshooting, see the [Troubleshooting Guide](Troubleshooting-Guide).

---

## 📚 Next Steps

Now that you're up and running:

1. **Explore Advanced Features**: Check out the [Advanced Features](Advanced-Features) guide
2. **Optimize Workflows**: Learn [Workflow Optimization](Workflow-Optimization) techniques
3. **Master Keyboard Shortcuts**: Review the complete [Keyboard Shortcuts](Keyboard-Shortcuts) reference
4. **Best Practices**: Study [Best Practices](Best-Practices) for professional research organization

---

## 🔗 Related Documentation

- **[Installation & Setup](Installation-Setup)** - Detailed installation instructions
- **[PDF Extraction Guide](PDF-Extraction-Guide)** - Master PDF extraction workflows
- **[Vault Organization Guide](Vault-Organization-Guide)** - Organize your research effectively
- **[PDF Security Audit Guide](PDF-Security-Audit-Guide)** - Use the PDF audit system
- **[Bookmark System Guide](Bookmark-System-Guide)** - Leverage the bookmark system
- **[Word Editor Guide](Word-Editor-Guide)** - Use the rich text editor

---

## 💡 Tips for Success

1. **Start Simple**: Begin with a single case and a few files
2. **Use Tags**: Create tags early and use them consistently
3. **Bookmark Important Pages**: Don't rely on memory - bookmark key pages
4. **Audit Important PDFs**: Use PDF audit before sharing sensitive documents
5. **Regular Organization**: Spend a few minutes organizing regularly
6. **Explore Features**: Take time to explore all features gradually

---

**Welcome to The Vault!** You're now ready to organize your research professionally. If you have questions or need help, refer to the other wiki pages or open an issue on GitHub.

*Happy researching!*