# Constitution of Nepal (Nepali & English Dataset)

This repository contains a structured, bilingual (English and Nepali) JSON dataset of the **Constitution of Nepal (संविधान सभाबाट जारी भएको नेपालको संविधान)**. It is designed to be developer-friendly, easily parsed, and suitable for building applications, search engines, or reference tools.

This project was originally forked from: [computerclubkec/constitution-of-nepal-dataset](https://github.com/computerclubkec/constitution-of-nepal-dataset)

---

## 📂 Repository Structure

The dataset is divided into individual files for clean organization, modular loading, and easy maintenance.

```
constitution-of-nepal-dataset/
├── index.json                    # Main table of contents and mapping
├── LICENSE                       # License information
├── README.md                     # Repository documentation (this file)
└── articles/                     # Raw constitution data directory
    ├── preamble.json             # Preamble in English & Nepali
    ├── part1/                    # Directories for each part (part1 to part35)
    │   ├── article1.json         # Article details in JSON format
    │   ├── article2.json
    │   └── ...
    ├── part2/
    └── ...
```

### 1. `index.json`
Acts as the central index (Table of Contents) mapping out all parts, their constituent articles, titles, and relative file paths.
- **Purpose**: Fast indexing, rendering lists of parts/articles, and resolving file paths without parsing every individual article file.

### 2. `articles/`
Contains the actual textual content.
- `articles/preamble.json`: The preamble text in both English and Nepali.
- `articles/part[1-35]/`: Folders corresponding to the 35 Parts of the Constitution. Each folder contains individual JSON files for every article within that part (e.g., `article1.json`, `article2.json`, etc.).

---

## 📊 Data Formats & Schemas

### `index.json` Schema
The root index maps the title, preamble location, and an array of constitution parts.

```json
{
  "title": "Constitution of Nepal",
  "preamble": {
    "title": "Preamble",
    "file": "articles/preamble.json",
    "titleNp": "प्रस्तावना",
    "summary": "We, the sovereign people of Nepal, ...",
    "summaryNp": "हामी, नेपालका सार्वभौम जनताले, ...",
    "keywords": [
      "democracy",
      "republic",
      "..."
    ]
  },
  "parts": [
    {
      "part_number": 1,
      "title": "Preliminary",
      "titleNp": "प्रारम्भिक",
      "articles": [
        {
          "article_number": 1,
          "title": "Constitution as the fundamental law",
          "titleNp": "संविधान मूल कानून",
          "file": "articles/part1/article1.json",
          "summary": "This Constitution is the fundamental law of Nepal...",
          "summaryNp": "यो संविधान नेपालको मूलकानून हो...",
          "keywords": [
            "1",
            "constitution",
            "..."
          ]
        }
      ]
    }
  ]
}
```

### Preamble Schema (`articles/preamble.json`)
```json
{
  "title": "Preamble",
  "titleNp": "प्रस्तावना",
  "content": [
    {
      "type": "paragraph",
      "text": "We, the Sovereign People of Nepal, ...",
      "textNp": "हामी सार्वभौमसत्तासम्पन्न नेपाली जनता; ..."
    }
  ],
  "summary": "We, the sovereign people of Nepal, ...",
  "summaryNp": "हामी, नेपालका सार्वभौम जनताले, ...",
  "keywords": [
    "democracy",
    "republic",
    "..."
  ]
}
```

### Article Schema (`articles/partX/articleY.json`)
Each article is defined by its metadata, an array of content blocks representing clauses or sub-sections, summaries, and keywords.

```json
{
  "part_number": 1,
  "article_number": 1,
  "title": "Constitution as the fundamental law",
  "titleNp": "संविधान मूल कानून",
  "content": [
    {
      "type": "clause",
      "clause_number": 1,
      "text": "This Constitution is the fundamental law of Nepal. Any law inconsistent with this Constitution shall, to the extent of such inconsistency, be void.",
      "textNp": "(१) यो संविधान नेपालको मूल कानून हो । यस संविधानसँग बाझिने कानून बाझिएको हदसम्म अमान्य हुनेछ ।"
    },
    {
      "type": "clause",
      "clause_number": 2,
      "text": "It shall be the duty of every person to observe this Constitution.",
      "textNp": "(२) यस संविधानको पालना गर्नु प्रत्येक व्यत्तिको कर्तव्य हुनेछ ।"
    }
  ],
  "summary": "This Constitution is the fundamental law of Nepal...",
  "summaryNp": "यो संविधान नेपालको मूलकानून हो...",
  "keywords": [
    "1",
    "constitution",
    "..."
  ]
}
```

---

## 🤝 Contributing & Pull Requests

Contributions are welcome! If you notice typos, incorrect translations, missing clauses, or formatting issues, please submit a pull request.

### Contribution Guidelines

1. **Fork the Repository**: Create a personal fork of the repository.
2. **Create a Feature Branch**: Use a descriptive branch name:
   - `fix/typo-article-12`
   - `update/amendment-3`
3. **Verify JSON Integrity**:
   - Ensure all edited JSON files are valid and well-formatted.
   - Maintain the existing indentation (typically 2 spaces).
4. **Bilingual Updates**:
   - When correcting content, ensure both English (`text` / `title` / `summary`) and Nepali (`textNp` / `titleNp` / `summaryNp`) fields, as well as `keywords`, are corrected/updated if applicable.
   - Use official government sources (such as the Law Commission of Nepal) for text verification.
5. **Sync the Index**:
   - If an article's title, number, or path changes, make sure to update both the individual article file and its reference inside `index.json`.

### Pull Request (PR) Methods

To propose changes:

1. **Submit a PR**: Open a pull request against the `main` branch.
2. **Describe Your Changes**: Explain *what* was updated and *why* (e.g., pointing out a typo or referring to a recent amendment). If possible, provide a link to the official reference source.
3. **Maintain Consistency**: Ensure no schema-breaking changes are made (like renaming properties like `textNp` to `nepaliText`) unless it is discussed in an issue first.
