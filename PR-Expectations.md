# PR Guidelines

## Purpose
These guidelines define the standard pull request (PR) process for our project to ensure consistency, efficiency, and professional collaboration.  
They align with some of the modern Git-based workflows.

---

## PR Requirements

- **Description:** Every PR must include a short summary explaining:
  - The task number this related to. This ties to the board everyone has been invited to with all tasks listed.
  - What was changed and why
  - Any dependencies or testing steps required for the reviewers to download
  - Screenshots of any new/changed UI components
  - What you did to test your own code (unit tests, Postman, etc.)
- **Draft PRs:**  
  Draft PRs are a **recognized industry practice** that allows developers to share early work for visibility or initial feedback before the final review.  
  This approach helps teams avoid large, last-minute merges and improves collaboration. 
  - Any draft PR should **be labeled "DRAFT"** somewhere in the description.
- **Scope:** Keep PRs focused. Large, unrelated changes should be split into smaller ones. Many companies prohibit PRs that add over 500 lines of code, but try to stay well under this limit.
  - For example, if you are working on creating a new quiz, this should be split into 3 PRs: a database PR, a backend PR, and a frontend PR.
- **Branch Naming:** Follow the convention `<task#>-short-description`. For example, '13-main-page-prototype' would be a descriptive branch name.
  - Continue working in that branch until the feature is done. For example, if you are working on a new quiz, keep working on that branch for the database PR, backend PR, and frontend PR and after the frontend PR is merged in, then the branch can be closed.
---

## Implementation Docs

- Implementation Docs should go over your overall process for the feature/task you are accomplishing and how you will accomplish it.
- The doc should properly be split into parts and that should structure how the PRs are made and what each PR will contain.
- If you plan to deviate from the plan covered in the implementation doc, then please reach out to the project lead to get approval before making a change.
---

## Quality & Consistency

- Include screenshots or short notes for UI-related changes when possible.
- Once linting and test pipelines are implemented, the merge request must pass those to request a review.

---

## Summary

These guidelines reflect **industry-standard expectations** for respectful collaboration and high quality code.  
They ensure:
- Faster and more focused reviews  
- Clear ownership  
- A professional, inclusive development culture  

If there’s any confusion or disagreement about these guidelines, please email farhanuddin@vt.edu. 

---


