<div align="center">

# 🎨 Grok Spirit

*Grok Imagen Parameter Editor - Chrome Extension*

[English](README.md) | [中文](README_zh.md)

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/logaoplejbodjhnogdndgllocmpmlako?label=Chrome%20Web%20Store&color=blue)](https://chromewebstore.google.com/detail/logaoplejbodjhnogdndgllocmpmlako)
[![Chrome Web Store Users](https://img.shields.io/chrome-web-store/users/logaoplejbodjhnogdndgllocmpmlako?label=Active%20Users&color=green)](https://chromewebstore.google.com/detail/logaoplejbodjhnogdndgllocmpmlako)
[![GitHub stars](https://img.shields.io/github/stars/OtokoNoIzumi/grok_spirit?color=yellow&label=GitHub%20Stars)](https://github.com/OtokoNoIzumi/grok_spirit/stargazers)
[![GitHub license](https://img.shields.io/github/license/OtokoNoIzumi/grok_spirit?color=blue)](https://github.com/OtokoNoIzumi/grok_spirit/blob/main/LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/OtokoNoIzumi/grok_spirit)](https://github.com/OtokoNoIzumi/grok_spirit/commits)

**A Chrome extension that reveals and allows editing of Grok Imagen prompt parameters**

![Grok Spirit Screenshot](https://otokonoizumi.github.io/media/grok%20spirit.png)

[🏪 Chrome Web Store](https://chromewebstore.google.com/detail/logaoplejbodjhnogdndgllocmpmlako) · [📋 Usage Guide](#usage-guide) · [🛠️ Local Installation](#local-installation) · [❓ Issues](https://github.com/OtokoNoIzumi/grok_spirit/issues)

</div>

---

## ✨ Features

- 🎯 **Complete Structure View** — Display the full (when available) Grok Imagen prompt structure for every video, when the API returns structured data.
- ⚠️ **Prompt Structure Notice** — As of recent Grok updates, the official API no longer returns the complete "structured (hidden) prompt" for new videos. Structured editing only applies to old/history pages that still contain structured data, and new videos only display the original prompt. However, if you inject a correctly formatted structured prompt, Grok Spirit can still recognize and parse it successfully.
- 🔗 **View Prompt Schemas** — For reference and advanced editing/copy or injection, see [full prompt structure here](https://otokonoizumi.github.io/Diary/grok_imagen_research) (external guide).
- ⚙️ **Direct Editing** — Edit parameters directly in the interface (when structure is available).
- 💾 **Video Download** — Download videos with matching metadata.
- 📦 **Force Overwrite Option** — New: optionally overwrite cached records, or only update if the new result contains structure or the record is new (see the popup for toggle).
- 🎬 **Metadata Processing** — Python tool for batch embedding metadata into videos.
- 🛡️ **Smart Filename Protection** — Defense mode to prevent download filename conflicts with other extensions.
- 🌙 **Dark Mode Support** — Automatically syncs with Grok's light/dark theme.

## 🚀 Quick Start

### Chrome Web Store Installation (Recommended)

Click the button below to install directly from Chrome Web Store:

[Chrome Web Store Installation](https://chromewebstore.google.com/detail/logaoplejbodjhnogdndgllocmpmlako)

### Local Installation

1. **Download Project**
   ```bash
   git clone https://github.com/OtokoNoIzumi/grok_spirit.git
   # or download ZIP file and extract
   ```

2. **Load Extension**
   - Open Chrome browser and visit `chrome://extensions/`
   - Enable "Developer mode" in the top right corner
   - Click "Load unpacked extension"
   - Select the project directory

3. **Start Using**
   - Visit grok.com/imagine
   - The extension will automatically activate and show parameter editing interface

## 📖 Usage Guide

### Notes on Structured Prompts
- Due to recent Grok backend changes, newly generated videos **no longer include the original internal structured prompt (hidden JSON block)**. You can only view and edit full parameters for videos created during the period when Grok provided structured responses. For understanding or creating your own structured prompts, see the research and schema reference: [Prompt Structure Research](https://otokonoizumi.github.io/Diary/grok_imagen_research).
- Popup has a direct link to this resource, and will automatically indicate current ability to edit structure based on response type.

### Overwrite Mode
- By default, only new (first) results or those containing structured data will update a cache record.
- If you always want to overwrite, use the "Force Overwrite" toggle in the popup.

### Basic Operations

1. **🔍 Parameter Discovery**
   - Visit grok.com/imagine and generate a video
   - The extension automatically captures and displays the complete prompt structure used for generation
   - View detailed parameters including camera settings, lighting, motion, and scene composition

2. **✏️ Parameter Editing**
   - Modify any parameter value directly in the interface
   - Experiment with different camera angles, lighting conditions, and motion settings
   - Changes are applied in real-time for immediate testing

3. **💾 Content Management**
   - Download generated videos with matching metadata filenames
   - Save and reuse your favorite parameter combinations
   - Build a personal library of effective prompt structures

4. **🌙 Theme Support**
   - Automatically detects and syncs with Grok's current theme
   - Seamless experience in both light and dark modes
   - All UI elements adapt to maintain readability and visual consistency

### Advanced Features

- **🎯 Preset Support**: Works with both custom prompts and official preset parameters
- **🔄 Real-time Injection**: Modify parameters without regenerating from scratch
- **📊 Structure Analysis**: Understand how Grok processes your prompts internally
- **🎨 Meta Prompting**: Use discovered structures as templates for new creations
- **🛡️ Smart Conflict Resolution**: Automatic detection and prevention of extension conflicts

## 🛡️ Filename Protection (v1.1.4+)

### Smart Defense Mode

Grok Spirit now includes intelligent filename protection to prevent conflicts with other Chrome extensions:

- **🔒 Default Safe Mode**: By default, Grok Spirit operates in "good citizen" mode, never interfering with other extensions
- **⚡ On-Demand Protection**: Enable "Filename Protection" in the popup settings when conflicts occur
- **🎯 Dynamic Control**: Automatically registers/unregisters filename listeners based on user preference
- **🔄 Instant Toggle**: Changes take effect immediately without requiring browser restart

### When to Use

Enable filename protection if you experience:
- Download conflicts with other extensions (e.g., LMArena Auto Refresh)
- Error messages like "another extension has determined a different filename"
- Inconsistent or missing filenames for Grok Spirit downloads

### How It Works

1. **Normal Operation**: Grok Spirit relies on Chrome's built-in filename handling
2. **Defense Mode**: When enabled, Grok Spirit takes active control of filename determination
3. **Smart Detection**: Only processes downloads initiated by Grok Spirit itself
4. **Conflict Prevention**: Prevents other extensions from overriding Grok Spirit's intended filenames

## 🎬 Video Metadata Processing

For users who download multiple videos, I provide a Python tool for batch processing:

### What it does
- **Metadata Embedding**: Embeds JSON metadata into MP4 files using FFmpeg
- **Smart Renaming**: Automatically organizes files by prompt groups and versions
- **Batch Processing**: Process entire directories of downloaded videos at once

### Quick Setup
1. **Prerequisites**: Python 3.10+, FFmpeg
2. **Installation**:
   ```bash
   cd grok_video_processor
   pip install -r requirements.txt
   ```
3. **Usage**:
   ```bash
   python meta_video.py
   ```

### File Organization
The tool automatically organizes your downloaded videos:
- Groups videos by similar prompts
- Assigns priority numbers (P1, P2, etc.)
- Adds version numbers within groups (v1, v2, etc.)
- Final format: `grok_video_[uuid]_P1_v1.mp4`

### Language Note
⚠️ **Important**: The Python script (`meta_video.py`) currently uses Chinese prompts and messages. This is a personal tool primarily designed for Chinese users.

**Feel free to edit** the script to translate prompts to your preferred language, or create your own localized version. The core functionality is language-independent and will work regardless of the prompt language.

**📖 Detailed documentation**: See [`grok_video_processor/README.md`](grok_video_processor/README.md) for complete setup and usage instructions.

## 🤝 Contributing

Welcome to contribute code! Please follow these steps:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

Thanks to the following open source projects and developers for inspiration and help:

- [Grok](https://grok.com/) - Provides a powerful AI image generation platform
- Chrome Extension Development Community - Provides rich resources and guidance for extension development
- [@nmsbnmsb1](https://github.com/nmsbnmsb1) - Initial dark mode implementation ideas and contributions

## 📈 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=OtokoNoIzumi/grok_spirit&type=Date)](https://star-history.com/#OtokoNoIzumi/grok_spirit&Date)
