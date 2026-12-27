
# 📝 ALGURAWY CyberHub Academy
# Markdown Writing and Formatting Standard

**Document Type:** Technical Standard  
**Document ID:** ACHA-TS-002  
**Version:** 1.0  
**Effective Year:** 2027  
**Responsible Unit:** Academic and Technical Administration  
**Review Cycle:** Annually or when required  

---

## 1. Introduction

Markdown is a lightweight markup language used to format text and documentation.

ALGURAWY CyberHub Academy adopts Markdown as the preferred format for educational documentation across its GitHub repositories.

Markdown allows instructors and students to create structured, readable and professional documents without requiring advanced word-processing software.

It is particularly useful for:

- Lecture notes.
- Course syllabi.
- Weekly learning modules.
- Laboratory instructions.
- Practical exercises.
- Technical reports.
- Project documentation.
- Student portfolios.
- Research documentation.
- Repository README files.

This standard defines how Markdown documents should be structured, formatted, reviewed and published within the Academy.

## 2. Purpose

The objectives of this standard are to:

1. Establish consistent formatting across Academy repositories.
2. Improve the readability of educational materials.
3. Help beginners understand technical documentation.
4. Promote professional technical writing.
5. Improve navigation through long documents.
6. Ensure consistency between different instructors and courses.
7. Support effective rendering on GitHub.
8. Encourage reusable and maintainable learning materials.

## 3. Scope

This standard applies to all Markdown documents created for Academy-managed repositories.

Common Markdown file extensions include:

- `.md`
- `.markdown`

The `.md` extension is preferred.

## 4. General Writing Principles

All Markdown documents should follow these principles:

### 4.1 Clarity

Write in simple, direct and understandable language.

Avoid unnecessary technical jargon, especially in beginner-level courses.

When a technical term is introduced, explain its meaning before using it repeatedly.

### 4.2 Consistency

Use the same formatting conventions throughout a document and across related course materials.

For example, use the same heading style for every weekly lecture.

### 4.3 Accuracy

Technical explanations, commands, examples and definitions must be checked before publication.

### 4.4 Organisation

Divide lengthy documents into meaningful sections.

Use headings, lists, tables and examples to improve navigation.

### 4.5 Beginner-friendly presentation

Where materials are intended for beginners:

- Explain concepts before introducing complex procedures.
- Provide practical examples.
- Define unfamiliar terminology.
- Explain expected results.
- Avoid assuming prior technical knowledge.

## 5. Document Structure

Every substantial educational Markdown document should follow an appropriate structure.

A recommended lecture document structure is:

1. Document title.
2. Course identification.
3. Week or module identification.
4. Weekly focus.
5. Learning objectives.
6. Introduction.
7. Main lecture content.
8. Practical examples.
9. Practical activities.
10. Summary.
11. Review questions.
12. Additional resources.

Not every document requires all these sections. The structure should reflect the document's purpose.

## 6. Heading Standards

Markdown uses the `#` symbol to create headings.

### 6.1 Heading levels

| Markdown | Heading level | Recommended use |
|---|---|---|
| `#` | H1 | Main document title |
| `##` | H2 | Major sections |
| `###` | H3 | Subsections |
| `####` | H4 | Smaller subsections |

### 6.2 Heading rules

- Use one main H1 heading per document.
- Use H2 for major sections.
- Use H3 for subsections.
- Use H4 only when necessary.
- Do not skip heading levels without a good reason.
- Keep headings descriptive and concise.
- Avoid using headings only to make text appear larger.

### 6.3 Example

```markdown
# Introduction to Cybersecurity

## 1. Introduction

### 1.1 Meaning of Cybersecurity

#### Key Characteristics
```

## 7. Paragraph Formatting

Paragraphs should be short enough to read comfortably.

Recommended practices:

- Focus each paragraph on one main idea.
- Avoid very long blocks of text.
- Separate different ideas with blank lines.
- Use bold formatting to highlight important terminology.
- Avoid excessive italic or bold formatting.

Example:

```markdown
Cybersecurity is the practice of protecting
computer systems, networks and digital
information from unauthorised access,
damage or disruption.

**Confidentiality** ensures that information
is accessible only to authorised individuals.
```

## 8. Text Emphasis

Markdown supports bold, italic and strikethrough formatting.

### 8.1 Bold text

Use double asterisks for important terms.

```markdown
**Cybersecurity**
```

### 8.2 Italic text

Use single asterisks for emphasis or publication titles.

```markdown
*Introduction to Computer Networks*
```

### 8.3 Strikethrough

Use double tildes when showing removed or outdated text in an appropriate context.

```markdown
~~Old course schedule~~
```

Avoid using text emphasis excessively.

## 9. Lists

Lists should be used to organise related information.

### 9.1 Unordered lists

Use hyphens for unordered lists.

```markdown
- Computer hardware
- Computer software
- Operating systems
- Computer networks
```

### 9.2 Ordered lists

Use numbered lists for procedures, sequences and instructions.

```markdown
1. Switch on the computer.
2. Wait for the operating system to load.
3. Sign in using your authorised account.
4. Open the required application.
```

### 9.3 Nested lists

Use indentation to show relationships between list items.

```markdown
- Computer hardware
  - Keyboard
  - Monitor
  - Mouse
- Computer software
  - System software
  - Application software
```

### 9.4 List consistency

Use the same list style within related sections.

Do not combine different list styles unnecessarily.

## 10. Tables

Tables should be used when information is easier to understand in rows and columns.

Example:

```markdown
| Component | Function |
|---|---|
| CPU | Processes instructions |
| RAM | Temporarily stores active data |
| SSD | Stores files and applications |
| Monitor | Displays visual information |
```

### 10.1 Table guidelines

- Keep column headings short.
- Use meaningful column names.
- Avoid unnecessary columns.
- Keep cell content concise.
- Do not use tables for long paragraphs.
- Ensure that tables remain readable on smaller screens.

### 10.2 Alignment

Markdown supports column alignment.

```markdown
| Topic | Duration | Status |
|:---|:---:|---:|
| Introduction | 2 hours | Complete |
| Practical session | 3 hours | Pending |
```

## 11. Links

Links should direct readers to useful and relevant resources.

### 11.1 External links

Use descriptive link text.

```markdown
[Official GitHub Documentation](https://docs.github.com/)
```

Avoid unclear links such as:

```markdown
[Click here](https://docs.github.com/)
```

### 11.2 Internal links

Use relative paths when linking to another file in the same repository.

Example:

```markdown
[Course Overview](../syllabus/course-overview.md)
```

### 11.3 Link verification

Contributors should check that links:

- Point to the intended resource.
- Use the correct file path.
- Do not expose restricted content.
- Refer to reputable sources where appropriate.

## 12. Images and Diagrams

Images and diagrams should support learning rather than serve as decoration.

### 12.1 Image storage

Where practical, store repository images in an organised `assets/` folder.

Example:

```text
assets/
├── images/
├── diagrams/
└── screenshots/
```

### 12.2 Adding an image

Example:

```markdown
![Basic computer system diagram](../assets/diagrams/computer-system.png)
```

### 12.3 Alternative text

Every meaningful instructional image should include descriptive alternative text.

Example:

```markdown
![Diagram showing the relationship between a computer, router and internet](../assets/diagrams/network-overview.png)
```

### 12.4 Image requirements

- Use clear and relevant images.
- Avoid low-quality or unreadable screenshots.
- Respect image copyright and licensing.
- Do not publish private student information.
- Remove unnecessary personal information from screenshots.
- Include a short explanation where the image needs context.

## 13. Code Blocks

Code blocks should be used for programming examples, terminal commands, configuration files and technical demonstrations.

### 13.1 Fenced code blocks

Use three backticks to open and close a code block.

Always identify the language where possible.

Example:

```python
print("Welcome to ALGURAWY CyberHub Academy")
```

### 13.2 Terminal commands

Use the appropriate language identifier for command examples.

```bash
pwd
ls
mkdir cybersecurity-labs
```

### 13.3 HTML example

```html
<h1>Introduction to Computing</h1>
<p>Welcome to the Academy.</p>
```

### 13.4 Code explanation

Where necessary, explain:

- What the code does.
- Where it should be executed.
- What learners should expect.
- Any prerequisites.
- Any potential risks.

Never include real passwords, API keys, private tokens or confidential configuration values in code examples.

## 14. Inline Code

Use single backticks for short commands, filenames, variables and technical terms within a paragraph.

Examples:

- Use `pwd` to display the current directory.
- The `README.md` file introduces a repository.
- The `username` variable stores a user's name.

Do not use inline code for long programmes or multiple commands.

## 15. Blockquotes and Important Notices

Blockquotes can be used for explanations, quotations and important instructional notes.

Example:

```markdown
> **Important:** Always save your work before
> shutting down the computer.
```

For cybersecurity laboratories:

```markdown
> **Safety Notice:** Perform this exercise
> only in an authorised laboratory environment.
```

Important notices must be clear and proportionate. Do not use warnings unnecessarily.

## 16. Task Checklists

Markdown supports interactive-looking checklists on GitHub.

Example:

```markdown
- [ ] Read the lecture notes.
- [ ] Complete the practical exercise.
- [ ] Review the learning objectives.
- [ ] Submit the required report through the official Academy portal.
```

Checklists are useful for:

- Student learning tasks.
- Instructor preparation.
- Laboratory procedures.
- Repository quality checks.
- Project milestones.

A checklist in a public repository is not a substitute for official attendance, grading or assignment records.

## 17. Mathematical and Technical Notation

Mathematical expressions should be written clearly.

For simple inline expressions:

```markdown
The total number of bits in an IPv4 address is 32.
```

For mathematical notation, use a format supported by the intended publishing platform.

Example:

```text
Network Address = IP Address AND Subnet Mask
```

Technical notation should be explained when learners may not recognise the symbols.

## 18. Document Metadata

Formal Academy documents should include appropriate metadata near the beginning.

Recommended fields:

```markdown
**Course:** Introduction to Cybersecurity  
**Course Code:** ACHA-107  
**Module:** Week 01  
**Document Type:** Lecture Notes  
**Level:** Foundation  
**Academic Year:** 2027  
**Prepared By:** ALGURAWY CyberHub Academy
```

Not every Markdown file requires all these fields.

Institutional policies and technical standards should additionally include document ID, version, owner and review cycle where appropriate.

## 19. Academic and Technical Writing Rules

Academy documentation must observe the following:

1. Use professional language.
2. Avoid unsupported technical claims.
3. Explain abbreviations when first introduced.
4. Use consistent technical terminology.
5. Provide references for externally sourced information.
6. Identify assumptions in technical examples.
7. Distinguish facts from recommendations.
8. Avoid copying another author's material without attribution.
9. Use examples appropriate to the learner's level.
10. Review spelling, grammar and technical accuracy.

## 20. Markdown Formatting Mistakes to Avoid

Common mistakes include:

- Forgetting to close fenced code blocks.
- Using multiple H1 headings unnecessarily.
- Skipping heading levels without reason.
- Creating tables that are too wide.
- Using unclear link text.
- Omitting alternative text from instructional images.
- Using inconsistent indentation.
- Including unnecessary blank lines.
- Mixing code examples with ordinary paragraphs without clear formatting.
- Publishing incomplete or broken Markdown documents.

## 21. Recommended Markdown Editor and Preview Tools

Contributors may use:

- GitHub's built-in Markdown editor and preview.
- Visual Studio Code.
- Other Markdown editors that support GitHub Flavoured Markdown.

The GitHub preview should be checked before committing substantial changes.

The Academy does not require a specific editor as long as the final document follows this standard.

## 22. Review Checklist

Before publishing a Markdown document, confirm the following:

- [ ] The document has a meaningful title.
- [ ] Heading levels are properly organised.
- [ ] Paragraphs are clear and readable.
- [ ] Lists use consistent formatting.
- [ ] Tables are readable.
- [ ] Links are descriptive and functional.
- [ ] Images have suitable alternative text.
- [ ] Code blocks identify the appropriate language.
- [ ] Commands and code examples have been reviewed.
- [ ] Technical terms are explained where necessary.
- [ ] References and attributions are included.
- [ ] No confidential information is exposed.
- [ ] The GitHub preview has been checked.

## 23. Compliance and Review

All instructors, students and contributors creating Markdown documentation for Academy-managed repositories are expected to follow this standard.

Documents that do not meet the required quality may be returned for correction before approval or publication.

This standard should be reviewed annually or when significant changes occur in the Academy's documentation practices.

---

**Document Owner:** ALGURAWY CyberHub Academy  
**Document ID:** ACHA-TS-002  
**Version:** 1.0  
**Effective Year:** 2027  
**Responsible Unit:** Academic and Technical Administration

---

*ALGURAWY CyberHub Academy*  
*Building Partnerships for a Safer, Smarter Digital Future.*

Website: https://algurawycyberhub.com.ng  
Email: info@algurawycyberhub.com.ng
