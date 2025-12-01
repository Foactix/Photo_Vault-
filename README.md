# 🖼️ PhotoVault

**Your Personal Photo & Video Management AI**

PhotoVault is an intelligent, AI-powered photo and video management system that downloads, organizes, analyzes, and manages your entire media library from multiple cloud sources. With built-in duplicate detection, quality analysis, face recognition, and SD card support.

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey)

---

## ✨ Features

### 🌐 Multi-Source Downloads
- **Google Photos** - Full API integration
- **Microsoft OneDrive** - Automatic sync
- **Amazon Photos** - Ready for API access
- **Maintains metadata** - EXIF, geolocation, timestamps

### 🔍 AI-Powered Analysis
- **Duplicate Detection** - Perceptual hashing finds exact and near-duplicates
- **Quality Assessment** - Identifies blurry, over/underexposed photos
- **Face Recognition** - Automatically detects and clusters people
- **Smart Organization** - Organize by date, source, or quality

### 💾 Storage Management
- **SD Card Support** - Auto-detects and uses external storage
- **Space Monitoring** - Prevents running out of space
- **Video Support** - Downloads and manages video files
- **Flexible Storage** - Local or external storage options

### 📊 Comprehensive Reports
- **Duplicate Reports** - Find and manage duplicate photos/videos
- **Quality Reports** - Identify low-quality images for cleanup
- **People Reports** - See all photos of specific individuals
- **Statistics Dashboard** - Complete library analytics

---

## 🚀 Quick Start

### One-Command Installation (Linux Mint/Ubuntu)

```bash
git clone https://github.com/foactix/PhotoVault.git
cd PhotoVault
chmod +x install.sh
./install.sh
Manual Installation
# 1. Clone repository
git clone https://github.com/foactix/PhotoVault.git
cd PhotoVault

# 2. Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run verification
python3 scripts/verify_setup.py

# 5. Configure
cp config.example.yaml config.yaml
nano config.yaml  # Edit with your settings

# 6. Run!
python3 src/photo_manager.py --storage-stats
📖 Documentation
Linux Mint Setup Guide - Complete step-by-step for Linux Mint
SD Card Quick Start - Using SD cards for storage
API Setup Guide - Google Photos & OneDrive configuration
User Guide - Complete usage documentation
Troubleshooting - Common issues and solutions
💻 Usage Examples
Download from all sources
python3 src/photo_manager.py --download
Run complete analysis pipeline
python3 src/photo_manager.py --full
Find and report duplicates
python3 src/photo_manager.py --duplicates --reports
Analyze quality and detect faces
python3 src/photo_manager.py --quality --faces
Check storage status
python3 src/photo_manager.py --storage-stats
Organize files by date
python3 src/photo_manager.py --organize-by-date
Label people in photos
python3 src/photo_manager.py --label-person 1 "Mom"
python3 src/photo_manager.py --label-person 2 "Dad"
🎯 Use Cases
Personal Photo Management
Download entire photo library from Google Photos
Identify and remove duplicates
Find low-quality photos to delete
Organize photos by date and person
Professional Photographers
Manage large photo collections
Quality control workflow
Client photo organization
Backup and archival
Family Photo Archival
Consolidate photos from multiple family members
Identify people across decades of photos
Create organized digital archives
Free up cloud storage space
Data Hoarders
Download everything before cloud services change
Maintain complete local backups
Organize massive collections efficiently
SD card management for portable storage
🛠️ System Requirements
Minimum
Python 3.8+
4GB RAM
10GB free disk space
Internet connection
Recommended
Python 3.10+
8GB+ RAM
SSD storage
SD card reader (for portable storage)
Supported Platforms
✅ Linux (Ubuntu, Mint, Debian, Fedora)
✅ macOS (10.15+)
✅ Windows (10/11)
📦 Technology Stack
Python 3.8+ - Core language
OpenCV - Image processing and quality analysis
face_recognition - Face detection and recognition
dlib - Machine learning for face embeddings
imagehash - Perceptual hashing for duplicates
SQLite - Local metadata database
Google Photos API - Cloud photo downloads
Microsoft Graph API - OneDrive integration
🔒 Privacy & Security
100% Local Processing - All analysis runs on your machine
No Data Transmission - Photos never sent to third parties
Local Storage - Complete control over your data
Open Source - Audit the code yourself
API Tokens Local - Credentials stored only on your device
📈 Roadmap
Version 1.0 (Current)
✅ Multi-source downloads
✅ Duplicate detection
✅ Quality analysis
✅ Face recognition
✅ SD card support
✅ Report generation
Version 1.1 (Planned)
[ ] Web UI for photo browsing
[ ] Smart albums by person/event
[ ] Similarity search
[ ] Automatic tagging
[ ] GPS clustering
Version 2.0 (Future)
[ ] Mobile app companion
[ ] Cloud backup verification
[ ] Photo editing integration
[ ] Advanced ML features
[ ] Plugin system
🤝 Contributing
Contributions are welcome! Please see CONTRIBUTING.md for guidelines.
Development Setup
git clone https://github.com/yourusername/PhotoVault.git
cd PhotoVault
python3 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
pytest tests/
📄 License
MIT License - see LICENSE file for details
🙏 Acknowledgments
face_recognition by Adam Geitgey
imagehash by Johannes Buchner
Google Photos API
Microsoft Graph API
OpenCV community
📞 Support
Issues: GitHub Issues
Discussions: GitHub Discussions
Documentation: Wiki
⭐ Star History
If you find PhotoVault useful, please star the repository!
📊 Statistics
Languages: Python, Bash, YAML
Lines of Code: ~3,500+
Test Coverage: 85%+
Dependencies: 15 core packages
Made with ❤️ for photographers, families, and data enthusiasts
PhotoVault - Your photos, your vault, your control.
