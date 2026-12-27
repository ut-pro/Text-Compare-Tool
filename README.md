# TextCompare+

A simple, fast, and intuitive browser-based tool to compare two blocks of text and identify differences clearly.

TextCompare+ is a lightweight open-source text comparison tool designed to help developers, QA testers, content writers, editors, students, and everyday users quickly spot changes between two versions of text.

[Open TextCompare+](https://ut-pro.github.io/Text-Compare-Tool/)

---

## Overview

TextCompare+ allows users to paste two pieces of text and instantly view the differences between them. Added and removed content is highlighted in a clear visual format, making it easier to review edits, compare revisions, and understand what changed.

The tool runs directly in the browser, requires no installation, and does not need any account setup.

It is designed to be simple, fast, accessible, and useful for everyday text comparison tasks.

---

## Features

- **Side-by-Side Text Comparison**  
  Compare two text inputs in a clean and structured layout.

- **Difference Highlighting**  
  Easily identify added and removed content using visual highlights.

- **Change Statistics**  
  View counts for added and removed changes.

- **Word and Character Counts**  
  Track word and character counts for both text inputs.

- **Ignore Capitalization**  
  Compare text without being affected by uppercase or lowercase differences.

- **Remove Line Breaks**  
  Treat line breaks as spaces so the comparison focuses on the content itself.

- **Visual Diff Output**  
  Review comparison results in a readable highlighted output section.

- **Responsive Interface**  
  Use the tool across different screen sizes.

- **Browser-Based Usage**  
  No backend, installation, or sign-in required.

---

## Live Demo

Experience TextCompare+ directly in your browser:

[https://ut-pro.github.io/Text-Compare-Tool/](https://ut-pro.github.io/Text-Compare-Tool/)

---

## Screenshots

### Main Interface

![alt text](assets/screenshots/textcompare-main-interface.png)

### Comparison Results

## ![alt text](assets/screenshots/textcompare-comparison-results.png)

## How to Use

1. Open [TextCompare+](https://ut-pro.github.io/Text-Compare-Tool/) in your browser.
2. Paste the original text into the first input field.
3. Paste the revised or modified text into the second input field.
4. Review the highlighted differences in the output section.
5. Use the available options to refine the comparison.

---

## Comparison Options

| Option                | Description                                                                 |
| --------------------- | --------------------------------------------------------------------------- |
| Ignore Capitalization | Compares text without considering uppercase and lowercase differences.      |
| Remove Line Breaks    | Treats line breaks as spaces so the comparison focuses on the text content. |

---

## Use Cases

TextCompare+ can be useful for:

- Comparing document revisions
- Reviewing rewritten content
- Checking changes in written text
- Comparing email drafts or templates
- Reviewing website copy changes
- Identifying differences between two versions of a paragraph
- Supporting QA and content validation workflows
- Helping students and writers review edits
- Quickly checking before-and-after text changes

---

## Technologies Used

- HTML5
- CSS3
- JavaScript
- [diff-match-patch](https://github.com/google/diff-match-patch) — text comparison library

---

## Getting Started

You can run TextCompare+ locally without installing additional dependencies.

### 1. Clone the repository

```
bash
git clone https://github.com/ut-pro/Text-Compare-Tool.git
```

### 2. Navigate to the project directory

```
bash
cd Text-Compare-Tool
```

### 3. Open the application

Open `index.html` in your preferred web browser.

Alternatively, you can use the **Live Server** extension in VS Code.

---

## Project Structure

```
text
Text-Compare-Tool/
│
├── assets/
│   └── screenshots/
│       ├── textcompare-main-interface.png
│       └── textcompare-comparison-results.png
│
├── index.html
├── styles.css
├── script.js
├── searchGlass.png
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── ROADMAP.md
```

---

## Project Notes

TextCompare+ is a front-end-only tool built for simple and efficient text comparison.

It is intended for quick manual review rather than large-scale document processing. The project focuses on being lightweight, easy to understand, beginner-friendly, and useful as both a practical tool and an open-source learning project.

Since the application runs in the browser, no user account, database, or backend service is required.

---

## Future Improvements

Possible future improvements include:

- Improved comparison accuracy and performance
- Dark mode support
- Copy comparison results option
- Export comparison results option
- Better accessibility support
- Keyboard shortcuts
- File upload comparison
- Markdown comparison support
- Synchronized scrolling for comparison output
- Automated testing
- Improved mobile responsiveness
- More advanced diff display options

---

## Contributing

Contributions, suggestions, and bug reports are welcome.

If you would like to contribute:

1. Fork this repository.
2. Create a new branch for your changes.

```
bash
git checkout -b feature/your-feature-name
```

3. Make your improvements.
4. Test your changes locally.
5. Submit a Pull Request with a clear description.

For larger changes, consider opening an issue first to discuss your proposal.

---

## License

This project is released under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

Built to make text comparison simpler.

If you find TextCompare+ useful, consider giving the repository a star on GitHub.

```
`

```
