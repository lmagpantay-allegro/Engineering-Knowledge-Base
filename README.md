# Engineering Knowledge Base

Central repository for engineering documentation,
technical references, troubleshooting, and lessons learned.

---

## Table of Contents

### 1. Test Development
- [Opens and Shorts Validation](Test-Development/Opens-Shorts.md)

### 2. Troubleshooting
- [Troubleshooting Documents](Troubleshooting/README.md)

### 3. Lessons Learned
- [Lessons Learned](Lessons-Learned/README.md)

### 4. Procedures
- [Engineering Procedures](Procedures/README.md)

### 5. Software
- [Software References](Software/README.md)

### 6. Equipment
- [Equipment Documentation](Equipment/README.md)

---

## Documentation Guidelines

1. Store technical documentation in Markdown format.
2. Preserve original HTML files for email reference.
3. Organize documentation by category.
4. Update the table of contents when adding documents.
5. Use GitHub commit history to track revisions.

## Procedures
ok how to start this reposistoru in github send steps by steps
et's set up your Engineering Knowledge Base in GitHub, using Markdown (.md) for documentation and HTML (.html) as your original email reference.

We'll start with a simple setup that you can expand later. You can do everything directly in the GitHub website without installing software.

Step 1. Create a new repository
Open GitHub.
Sign in to your account.
Click the + button in the upper-right corner.
Select New repository.
Enter the following:
Setting	Value
Repository name	Engineering-Knowledge-Base
Description	Engineering documentation, technical references, troubleshooting, and lessons learned
Visibility	Private
Add README	✅ Enabled
Add .gitignore	None
Choose a license	None
Click Create repository.

Important: Select your company's GitHub organization as the owner if this is intended to be a shared engineering knowledge base and your organization permits it.

Step 2. Create your main categories

Inside your new repository:

Click Add file.

Select Create new file.

In the filename field, enter:

Test-Development/README.md

In the editor, enter:

# Test Development
 
Technical documentation related to test development.

Click Commit changes.

Confirm the commit.

GitHub will create the Test-Development folder automatically.

Repeat these steps for the following folders:

Filename	Purpose
Troubleshooting/README.md	Issues and solutions
Lessons-Learned/README.md	Engineering lessons learned
Procedures/README.md	Standard procedures
Software/README.md	Programming and software references
Equipment/README.md	Equipment-related documentation

You can add more categories later.

Step 3. Upload your first HTML document

Let's say you have an HTML email about Opens and Shorts validation.

Open your repository.

Click the Test-Development folder.

Click Add file → Upload files.

Drag and drop Opens-Shorts.html.

Enter a commit message:

Add original Opens and Shorts HTML reference

Click Commit changes.

Your original HTML file is now stored in GitHub.

Step 4. Create the Markdown version

While inside the Test-Development folder:

Click Add file → Create new file.

Name the file:

Opens-Shorts.md

Paste the following template:

# Opens and Shorts Validation
 
**Category:** Test Development
 
**Document Type:** Technical Reference
 
**Original HTML:** [View Original](Opens-Shorts.html)
 
---
 
## Overview
 
Enter your overview here.
 
## Objective
 
Enter the objective here.
 
## Procedure
 
Enter the procedure here.
 
## Results
 
Enter your findings here.
 
## Issues Encountered
 
Document any issues.
 
## Lessons Learned
 
Document important observations.
 
## References
 
Add relevant links.
 
Replace the placeholder text with the content from your HTML document.
Click Preview to check the formatting.
Click Commit changes.

You now have:

An HTML copy for email reference.
A Markdown copy for reading in GitHub.

Tip: For your existing HTML files, you can use an HTML-to-Markdown converter rather than manually rewriting each document. Check the converted tables, images, and links before committing.

Step 5. Create your main table of contents

Return to the main repository page.

Open README.md.
Click the pencil icon to edit.
Replace its contents with:
# Engineering Knowledge Base
 
Central repository for engineering documentation,
technical references, troubleshooting, and lessons learned.
 
---
 
## Table of Contents
 
### 1. Test Development
- [Opens and Shorts Validation](Test-Development/Opens-Shorts.md)
 
### 2. Troubleshooting
- [Troubleshooting Documents](Troubleshooting/README.md)
 
### 3. Lessons Learned
- [Lessons Learned](Lessons-Learned/README.md)
 
### 4. Procedures
- [Engineering Procedures](Procedures/README.md)
 
### 5. Software
- [Software References](Software/README.md)
 
### 6. Equipment
- [Equipment Documentation](Equipment/README.md)
 
---
 
## Documentation Guidelines
 
1. Store technical documentation in Markdown format.
2. Preserve original HTML files for email reference.
3. Organize documentation by category.
4. Update the table of contents when adding documents.
5. Use GitHub commit history to track revisions.
Click Commit changes.

Your repository now has a clickable table of contents.

Step 6. Use GitHub's automatic document outline

When you open Opens-Shorts.md, GitHub recognizes headings such as:

Overview
Objective
Procedure
Results
Issues Encountered
Lessons Learned
References

Click the Outline icon near the upper-right corner of the rendered Markdown file.

GitHub automatically generates a navigable table of contents from these headings. You do not need to create one manually.

Step 7. Your ongoing workflow

Whenever you create a new technical document:

Step	Action
1	Prepare your HTML email
2	Send the email
3	Upload the HTML to GitHub
4	Create or upload its Markdown version
5	Add a link to the main README
6	Commit the changes

For now, I recommend not setting up GitHub Actions or automation. First, establish a working repository and upload a few documents.

Once the process works, we can automate the HTML-to-Markdown conversion and table of contents updates.

What your finished repository will look like
Engineering-Knowledge-Base
│
├── README.md                    ← Main Table of Contents
│
├── Test-Development
│   ├── README.md
│   ├── Opens-Shorts.md          ← Knowledge Article
│   └── Opens-Shorts.html        ← Original Email
│
├── Troubleshooting
│   └── README.md
│
├── Lessons-Learned
│   └── README.md
│
├── Procedures
│   └── README.md
│
├── Software
│   └── README.md
│
└── Equipment
    └── README.md
 
