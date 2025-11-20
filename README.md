# Nubra API FAQs Documentation

This repository contains the **official FAQ documentation** for the Nubra API ecosystem. It is built using **MkDocs** with the **Material theme**, providing a clean, fast, and responsive documentation experience.

The FAQs cover real-world questions from developers, HFT teams, quants, and integrators working with Nubra’s API platform — including authentication, market data, order execution, UAT/LIVE behavior, algo registration, compliance, and troubleshooting.

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher  
- `pip` (Python package manager)

---

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/<your-org-or-username>/nubra-api-faqs.git
cd nubra-api-faqs
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

---

## 🏃 Running the FAQ Site Locally

To preview the documentation during development:

```bash
mkdocs serve
```

Then open your browser at:

```
http://127.0.0.1:8000
```

The site will automatically reload on file changes.

---

## 📚 Project Structure

```
nubra-api-faqs/
│
├── docs/                 # All FAQ markdown content
├── overrides/            # Custom HTML/Jinja2 overrides for Material theme
├── assets/               # Images, icons, and CSS
├── styles/               # Custom CSS files
│
├── mkdocs.yml            # Main MkDocs configuration
├── readme.md             # This file
└── requirements.txt      # Python dependencies
```

---

## 🛠️ Building the Documentation

To generate static HTML output:

```bash
mkdocs build
```

The generated site will appear in the `site/` directory.

---

## 🚀 Deployment

### GitHub Pages Deployment

1. Build the site:
```bash
mkdocs build
```

2. Deploy to GitHub Pages:
```bash
mkdocs gh-deploy
```

### Optional: Mike Versioning Support
```bash
pip install mike
mike deploy latest
mike set-default latest
```

---

## 📝 Editing or Adding FAQ Content

- Each FAQ is written as a Markdown file in the `docs/` directory  
- Use folder structure to group FAQs by topic  
- Update the navigation inside `mkdocs.yml`  
- You can use Material features such as:

  - Admonitions:
    ```
    !!! note
        This is an example note.
    ```

  - Code blocks:
    ```python
    print("Hello")
    ```

  - Collapsible sections using `<details>` tags

- Custom CSS goes inside the `styles/` folder

---

## 🔧 Configuration

This documentation uses:

- Material for MkDocs  
- Dark/light mode toggle  
- Custom header with an “API Docs” link  
- Full-width FAQ layout  
- Nubra-themed CSS overrides  
- Customized tables, FAQ panels, typography, and header

All configuration lives inside:

```
mkdocs.yml
```

---

## 🤝 Contributing

1. Create a branch  
2. Make your changes  
3. Test locally using `mkdocs serve`  
4. Submit a pull request  

---

## 📄 License

Copyright © 2025  
**Zanskar Securities Private Limited**  
All rights reserved.

