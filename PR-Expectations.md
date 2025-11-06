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
- **Draft PRs:**  
  Draft PRs are a **recognized industry practice** that allows developers to share early work for visibility or initial feedback before the final review.  
  This approach helps teams avoid large, last-minute merges and improves collaboration. 
  - Any draft PR should **be labeled "DRAFT"** somewhere in the description.
- **Scope:** Keep PRs focused. Large, unrelated changes should be split into smaller ones. Many companies prohibit PRs that add over 500 lines of code, but try to stay well under this limit.
- **Branch Naming:** Follow the convention `<task#>-short-description`. For example, '13-main-page-prototype' would be a descriptive branch name.

---

## Review Process

- **Reviewer Assignment:** Only reviewers **explicitly requested** should leave formal review comments. One lead and non-lead should be requested.
- **Response Time:** Assigned reviewers should aim to review within **2 business days**.
- **Merging:** Leads will merge once required approvals and checks have passed.
- **Revisions:** Authors are responsible for addressing comments and resolving conversations before merging.
- **Non-blocking Feedback:** Optional suggestions can be shared in chat or as comments marked “optional.”

---

## Communication & Etiquette

- **Respectful Tone:** Feedback should focus on the code. Use constructive phrasing such as:
  > “Consider refactoring this for readability.”  
  instead of  
  > “This is wrong.”
- **Collaborative Reviews:** Ask clarifying questions when something is unclear. Assume good intent.
- **Role Boundaries:**  
  - Leads coordinate reviews, merge approvals, and overall architecture decisions.  
  - Reviewers provide feedback only on assigned PRs.  
- **Naming and Structure Decisions:**  
  Major decisions should be reviewed and approved by project leads before implementation.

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

If there’s any confusion or disagreement about these guidelines, please email idevgan@vt.edu or maggielum04@vt.edu. 

---


