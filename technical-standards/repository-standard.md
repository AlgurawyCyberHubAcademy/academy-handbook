
# 🗂️ ALGURAWY CyberHub Academy
# GitHub Repository Standard

**Document Type:** Technical Standard  
**Document ID:** ACHA-TS-001  
**Version:** 1.0  
**Effective Year:** 2027  
**Responsible Unit:** Academic and Technical Administration  
**Approved By:** Academy Management  
**Review Cycle:** Annually or when required  

---

## 1. Introduction

The ALGURAWY CyberHub Academy GitHub Repository Standard establishes the rules and guidelines for creating, organising, documenting, maintaining and publishing repositories used for the Academy's educational, technical, research and practical activities.

GitHub will serve as an important platform for:

- Publishing educational materials.
- Organising course curricula and learning resources.
- Hosting practical laboratory instructions.
- Sharing demonstration projects and source code.
- Supporting collaborative learning.
- Developing student technical portfolios.
- Documenting research and development activities.
- Encouraging professional software development practices.

All repositories created under the Academy's educational programme should follow this standard.

## 2. Purpose

The objectives of this standard are to:

1. Establish a consistent repository structure across the Academy.
2. Improve the quality and readability of educational materials.
3. Encourage professional documentation practices.
4. Support collaboration between instructors and learners.
5. Protect confidential information and student records.
6. Promote secure and responsible use of GitHub.
7. Make educational resources easier to maintain and reuse.
8. Prepare students for professional software development and cybersecurity workflows.

## 3. Scope

This standard applies to repositories created, managed or maintained for ALGURAWY CyberHub Academy, including:

- Academy administration and handbook repositories.
- Foundation programme repositories.
- Individual course repositories.
- Practical laboratory repositories.
- Programming and development projects.
- Cybersecurity demonstration projects.
- Digital forensics learning materials.
- Instructor resources.
- Research and development repositories.
- Student portfolio templates.

Students and instructors must follow the applicable requirements when contributing to Academy-managed repositories.

## 4. Repository Naming Convention

All Academy repositories should use clear, descriptive and professional names.

### 4.1 Naming rules

Repository names should:

- Use lowercase letters.
- Use hyphens to separate words.
- Avoid unnecessary abbreviations.
- Avoid spaces.
- Avoid special characters.
- Clearly communicate the repository's purpose.
- Remain reasonably short and easy to remember.

### 4.2 Recommended naming examples

| Repository name | Purpose |
|---|---|
| `academy-handbook` | Academy policies and institutional documentation |
| `foundation-curriculum` | Complete foundation programme curriculum |
| `digital-literacy` | Computing and digital literacy course |
| `linux-fundamentals` | Linux learning materials |
| `networking-fundamentals` | Networking course resources |
| `python-programming` | Python programming lessons and exercises |
| `cybersecurity-fundamentals` | Introductory cybersecurity materials |
| `cybersecurity-labs` | Approved practical cybersecurity exercises |
| `digital-forensics` | Digital forensics learning materials |
| `student-portfolio-template` | Student portfolio development template |

### 4.3 Naming practices to avoid

Avoid names such as:

- `repo1`
- `new-project`
- `myfiles`
- `test123`
- `final-final-version`

Use names that communicate the repository's actual purpose.

## 5. Repository Categories

Academy repositories should be organised according to their intended purpose.

### 5.1 Institutional repositories

These contain official Academy information, policies, governance documents and institutional guidelines.

Example:

`academy-handbook`

### 5.2 Curriculum repositories

These contain programme structures, course descriptions, syllabi, learning outcomes and academic schedules.

Example:

`foundation-curriculum`

### 5.3 Course repositories

Each course may have a dedicated repository containing its lessons, weekly modules, practical exercises and assessments.

Examples:

- `introduction-to-computing`
- `linux-fundamentals`
- `networking-fundamentals`
- `python-programming`
- `cybersecurity-fundamentals`

### 5.4 Laboratory repositories

These contain practical exercises, lab instructions, sample datasets and technical demonstrations.

Example:

`cybersecurity-labs`

### 5.5 Project repositories

These contain practical projects developed by instructors or learners.

Examples:

- `python-security-tools`
- `network-monitoring-project`
- `digital-forensics-case-study`

### 5.6 Student portfolio repositories

These allow learners to demonstrate their technical knowledge, projects and documented progress.

Example:

`student-portfolio-template`

Student portfolio repositories must not expose confidential Academy information or personal data unnecessarily.

## 6. Repository Visibility and Access Control

Repositories must be assigned an appropriate visibility level.

### 6.1 Public repositories

Public repositories may contain:

- Approved lecture notes.
- General learning materials.
- Public laboratory instructions.
- Demonstration source code.
- Approved project documentation.
- Public reference materials.
- Academy information approved for publication.

Before publication, contributors must check that the repository contains no confidential information, personal records or sensitive technical details.

### 6.2 Private repositories

Private repositories should be used for:

- Confidential instructor materials.
- Unpublished assessments and answer keys.
- Internal administrative documents.
- Restricted research materials.
- Sensitive project documentation.
- Materials requiring limited access.

Access should only be granted to authorised individuals.

### 6.3 Access management

Repository owners and administrators are responsible for:

- Assigning appropriate permissions.
- Reviewing contributor access.
- Removing access when no longer required.
- Protecting repository settings.
- Reviewing proposed changes before publication.

The principle of least privilege should guide access decisions.

## 7. Standard Repository Structure

Course repositories should follow a consistent structure wherever practical.

### 7.1 Recommended course repository structure

```text
course-repository/
│
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
│
├── syllabus/
│   ├── course-overview.md
│   ├── learning-outcomes.md
│   └── course-outline.md
│
├── modules/
│   ├── week-01/
│   │   ├── README.md
│   │   ├── lecture-notes.md
│   │   ├── practical-exercises.md
│   │   └── resources.md
│   │
│   ├── week-02/
│   │   ├── README.md
│   │   ├── lecture-notes.md
│   │   ├── practical-exercises.md
│   │   └── resources.md
│   │
│   └── ...
│
├── labs/
│   ├── lab-01/
│   │   ├── README.md
│   │   └── instructions.md
│   └── ...
│
├── projects/
│   ├── project-01/
│   │   └── README.md
│   └── ...
│
├── assessments/
│   ├── assessment-guidelines.md
│   └── rubrics/
│
├── resources/
│   ├── glossary.md
│   ├── recommended-reading.md
│   └── external-links.md
│
└── assets/
    ├── images/
    ├── diagrams/
    └── screenshots/
```

This is a recommended structure, not a requirement to create every folder in every repository. The structure should reflect the actual needs of the course or project.

## 8. README.md Requirements

Every Academy repository must have a meaningful `README.md` file.

The README is the primary introduction to a repository.

It should normally contain:

1. Repository title.
2. Brief description.
3. Academy identification.
4. Purpose of the repository.
5. Intended audience.
6. Learning objectives or project objectives.
7. Repository contents.
8. Folder structure.
9. Prerequisites, where applicable.
10. Instructions for using the materials.
11. Contribution guidelines.
12. Safety and responsible-use notice, where relevant.
13. Licence information.
14. Contact or official Academy website.

A README should help a new visitor understand what the repository contains and how to use it.

## 9. Folder and File Naming Standards

All folders and files should use consistent naming conventions.

### 9.1 Folder naming

Use lowercase names with hyphens where necessary.

Examples:

- `lecture-notes`
- `practical-labs`
- `weekly-modules`
- `project-resources`
- `assessment-guidelines`

### 9.2 File naming

Use descriptive filenames.

Examples:

- `course-overview.md`
- `learning-outcomes.md`
- `week-01-lecture-notes.md`
- `network-security-lab.md`
- `laboratory-report-template.md`

Avoid vague filenames such as:

- `document.md`
- `new-file.md`
- `notes2.md`
- `latest-version.md`

### 9.3 Weekly module numbering

Weekly learning materials should use two-digit numbering.

Examples:

- `week-01`
- `week-02`
- `week-03`
- `week-10`
- `week-12`

This keeps modules in the correct order.

## 10. Documentation and Content Standards

Repository documentation must be:

- Clear and professionally written.
- Accurate and technically relevant.
- Appropriate for the intended learner level.
- Organised with meaningful headings.
- Supported by examples where useful.
- Consistent in terminology.
- Reviewed before publication.

Markdown should be the preferred format for general documentation.

Code examples should identify the relevant programming language.

Technical diagrams and screenshots should include captions or explanations.

External materials must be properly attributed.

## 11. Version Control and Collaboration

Contributors should use GitHub's version-control features responsibly.

### 11.1 Commit messages

Commit messages must briefly describe the changes made.

Recommended examples:

- `Add course overview`
- `Update week 02 lecture notes`
- `Add Linux practical exercises`
- `Correct networking terminology`
- `Improve laboratory instructions`

Avoid vague messages such as:

- `Update`
- `Changes`
- `Fix`
- `Final`

### 11.2 Branching

For collaborative or substantial changes, contributors should use separate branches rather than making every change directly to the main branch.

Suggested branch names:

- `feature/add-week-03`
- `docs/update-course-outline`
- `fix/correct-lab-instructions`

Small repositories may use a simpler workflow when appropriate.

### 11.3 Pull requests

For repositories with multiple contributors, pull requests should be used to:

1. Explain the proposed change.
2. Identify the files affected.
3. Allow review by an authorised instructor or maintainer.
4. Correct identified issues.
5. Obtain approval before merging.

Contributors must not merge changes they are not authorised to approve.

## 12. Security and Privacy Requirements

All contributors must observe the Academy's security and privacy requirements.

The following information must never be published in public repositories:

- Passwords.
- API keys.
- Authentication tokens.
- Private SSH keys.
- Database credentials.
- Student passwords.
- Student personal records.
- Confidential examination questions.
- Unreleased answer keys.
- Private institutional documents.
- Sensitive organisational information.

Student names, telephone numbers, addresses, identification numbers and academic records must not be published without a legitimate, authorised basis.

Before publishing a repository, contributors must inspect its files, commit history and configuration for accidental exposure of sensitive information.

If a secret is exposed, it must be revoked or rotated immediately. Simply deleting the visible file does not guarantee that the secret has been removed from Git history.

All cybersecurity laboratory activities must take place in owned, Academy-controlled, intentionally vulnerable or explicitly authorised environments.

Refer to the Academy's `SECURITY.md` and `academic-policies/laboratory-safety.md` for additional requirements.

## 13. Licensing and Intellectual Property

Repositories must identify the licence governing their educational content and code.

Contributors must:

- Respect the licence attached to third-party materials.
- Credit original authors.
- Avoid copying copyrighted materials without permission.
- Identify externally sourced images and diagrams.
- Avoid presenting another person's work as original Academy work.

The Academy's name, logo, visual identity and trademarks must not be assumed to be freely reusable simply because a repository is public.

Where ownership or licensing is uncertain, obtain clarification before publication.

## 14. Accessibility and Usability

Repositories should be accessible to learners with different levels of technical experience.

Contributors should:

- Use meaningful headings.
- Write descriptive link text.
- Provide alternative text for important images.
- Avoid relying exclusively on colour to communicate information.
- Explain unfamiliar technical terms.
- Provide instructions before complex practical exercises.
- Use readable code examples.
- Organise lengthy materials into manageable sections.

## 15. Quality Assurance Before Publication

Before publishing or updating a repository, the maintainer should verify the following:

- [ ] Repository name is appropriate.
- [ ] README.md is present and complete.
- [ ] Folder structure is logical.
- [ ] Filenames are descriptive.
- [ ] Markdown formatting is readable.
- [ ] Code examples have been checked.
- [ ] External references are valid where practical.
- [ ] No passwords or credentials are exposed.
- [ ] No unauthorised student information is included.
- [ ] No confidential examination materials are exposed.
- [ ] Licensing and attribution are addressed.
- [ ] Cybersecurity exercises include appropriate safety boundaries.
- [ ] Changes have been reviewed where required.

## 16. Repository Maintenance

Repository owners are responsible for maintaining the quality and relevance of their repositories.

Maintenance activities include:

- Correcting errors.
- Updating outdated learning materials.
- Reviewing external references.
- Improving documentation.
- Addressing reported security issues.
- Removing obsolete content where appropriate.
- Maintaining a clear contribution history.

A repository should be reviewed at least annually or whenever significant changes occur.

## 17. Release and Version Management

Where a repository contains substantial course materials or software projects, maintainers should use clear version identifiers.

Examples:

- `v1.0.0` – Initial approved release.
- `v1.1.0` – New content or significant improvements.
- `v1.1.1` – Minor corrections or fixes.
- `2027-edition` – Academic-year release identifier.

Version numbers should communicate meaningful changes.

Maintainers should document major updates in a changelog or release notes where appropriate.

## 18. Roles and Responsibilities

### Academy Management

- Approves institutional repository standards.
- Oversees implementation.
- Provides direction on publication and access policies.

### Repository Administrator

- Creates and manages repository settings.
- Controls access permissions.
- Monitors repository security.
- Coordinates repository maintenance.

### Course Instructor

- Develops and reviews learning materials.
- Ensures technical accuracy.
- Maintains course documentation.
- Reviews relevant student contributions.

### Student Contributor

- Follows repository contribution guidelines.
- Uses appropriate commit messages.
- Respects intellectual property.
- Avoids publishing confidential information.
- Submits accurate and original contributions.

## 19. Compliance

All contributors to Academy-managed repositories are expected to comply with this standard.

Failure to follow the requirements may result in:

- Rejection of a contribution.
- Removal of inappropriate content.
- Temporary restriction of repository access.
- Referral to the relevant Academy authority.
- Further action under applicable Academy policies.

## 20. Review and Approval

This standard should be reviewed annually or when significant changes occur in the Academy's technical environment, educational delivery or security requirements.

**Document Owner:** ALGURAWY CyberHub Academy  
**Responsible Unit:** Academic and Technical Administration  
**Document ID:** ACHA-TS-001  
**Version:** 1.0  
**Effective Year:** 2027

---

*ALGURAWY CyberHub Academy*  
*Building Partnerships for a Safer, Smarter Digital Future.*

Website: https://algurawycyberhub.com.ng  
Email: info@algurawycyberhub.com.ng
