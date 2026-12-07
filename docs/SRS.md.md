# Task 4 — Create the Repository, Write the SRS and Baseline v1.0

## Goal
Put the Online Library System specification under version control and freeze the approved requirements as **baseline v1.0**.

---

## Step 1: Create the GitHub repository

1. Open [GitHub](https://github.com/).
2. Click **New repository**.
3. Enter the repository name:

   `library-requirements`

4. Tick **Add a README file**.
5. Click **Create repository**.

## Step 2: Clone the repository and create folders

Open Git Bash or the terminal and run the following commands. Replace `<your-username>` with your GitHub username.

```bash
git clone https://github.com/<your-username>/library-requirements.git
cd library-requirements
mkdir docs src tests
```

The folders will be:

```text
library-requirements/
├── README.md
├── docs/
├── src/
└── tests/
```

## Step 3: Create `docs/SRS.md`

Inside the `docs` folder, create a file named **SRS.md**.

Use this structure:

```markdown
# Software Requirements Specification: Online Library System

## Version History

| Version | Date | Author | Approver | Change |
|---|---|---|---|---|
| 0.1 | 03-Jan | A. Khan | | Initial draft |
| 1.0 | 20-Jan | A. Khan | Library Director | Baseline approved |

## Requirements

| ID | Requirement | MoSCoW | Source | Acceptance criteria | Status |
|---|---|---|---|---|---|
| REQ-001 | The system shall allow a visitor to register as a member using name, member ID and email. | Must | Librarian interview | Duplicate member ID is rejected; confirmation email is sent. | Approved |
| REQ-002 | The system shall allow a registered member to log in using email and password. | Must | Student survey | After 3 failed attempts, account is locked for 15 minutes. | Approved |
| REQ-003 | The system shall allow a member to search the catalogue by title, author or ISBN. | Must | Student survey | Partial title returns matching books; no match shows “No results found”. | Approved |
| REQ-004 | The system shall allow a registered member to borrow up to 5 books at a time. | Must | Librarian interview | A 6th borrow attempt is refused with a message. | Approved |
| REQ-005 | The system shall allow a librarian to record a returned book and mark it available. | Must | Issue-desk observation | After return, the book shows Available in search. | Approved |
| REQ-006 | The system shall set a loan period of 14 days and display the due date. | Must | Library policy document | Due date equals borrow date + 14 days and is shown on borrow confirmation. | Approved |
| REQ-007 | The system shall calculate a fine of Rs. 20 per day for each day overdue beyond a 3-day grace period. | Should | Workshop (conflict resolved) | Fine = Rs. 20 × (days late − 3), with a minimum of Rs. 0. | Approved |
| REQ-008 | The system shall email a reminder 2 days before a book's due date. | Should | Student survey | Email is sent 48 hours before the due date. | Approved |
| REQ-009 | The system shall allow a member to reserve a book that is currently on loan. | Should | Student survey | Member is notified when the book is returned; reservation is held for 2 days. | Approved |
| REQ-010 | The system shall allow a librarian to add, edit and remove catalogue records. | Must | Librarian interview | A new record appears in search immediately after saving. | Approved |
| REQ-011 | The system shall return search results within 3 seconds for 95% of queries on a catalogue of up to 50,000 records. | Should | Workshop with IT team | Load test shows 95th-percentile response time is <= 3 seconds. | Approved |
| REQ-012 | The system shall suggest up to 5 books based on a member's borrowing history. | Could | Workshop | Suggestions exclude books the member has already borrowed. | Approved |
| REQ-013 | The system shall provide a native mobile app. | Won't (this release) | Student survey | Not applicable; deferred to a later release. | Deferred |
```

**Important:** The table above follows the 13 requirements from the Online Library System scenario. If your approved Jira records contain slightly different wording, use the final reviewed wording from Jira so that the SRS and Jira stay consistent.

Save the file at:

`docs/SRS.md`

## Step 4: Make the first commit (draft v0.1)

Run these commands from inside the `library-requirements` repository:

```bash
git add docs/SRS.md
git commit -m "SRS v0.1: initial draft of 13 requirements"
```

This saves the initial draft in Git history.

## Step 5: Update the version history and make the baseline commit

After the requirements have been reviewed and approved:

1. Open `docs/SRS.md`.
2. Make sure the Version History includes the v1.0 row:

   `| 1.0 | 20-Jan | A. Khan | Library Director | Baseline approved |`

3. Save the file.
4. Run:

```bash
git add docs/SRS.md
git commit -m "SRS v1.0: approved baseline"
git push origin main
```

This creates the second commit and pushes the commits to GitHub.

> If your repository's default branch is not named `main`, use its actual branch name in the push command.

## Step 6: Create the annotated baseline tag

Run:

```bash
git tag -a v1.0 -m "SRS baseline v1.0 approved by library director"
git push origin v1.0
```

The tag marks the approved baseline version in Git.

## Step 7: Add the baseline label in Jira

1. Open your Jira `Librarysystem` space.
2. Find the **12 approved Stories** (REQ-001 through REQ-012).
3. Add this label to each of those Stories:

   `baseline-1.0`

4. Do **not** add this label to REQ-013 because it is Deferred / Won't for this release.

The label identifies the requirements that are part of the approved v1.0 baseline. Changes to these requirements later must follow change control (Task 7).

## Step 8: Check your work

### Check Git history and tag

Run:

```bash
git log --oneline --decorate
```

Confirm that the history shows:
- The initial draft commit (`SRS v0.1`).
- The approved baseline commit (`SRS v1.0`).
- The annotated tag `v1.0` on the baseline commit.

You can also open your GitHub repository and check **Releases** or **Tags** to confirm that `v1.0` is listed.

### Final checklist

- [ ] GitHub repository named `library-requirements` created.
- [ ] Repository cloned to the computer.
- [ ] `docs`, `src` and `tests` folders created.
- [ ] `docs/SRS.md` created with all 13 requirements.
- [ ] First commit made for draft v0.1.
- [ ] Version History updated to v1.0 after approval.
- [ ] Second commit made for approved baseline v1.0.
- [ ] Changes pushed to GitHub.
- [ ] Annotated tag `v1.0` created and pushed.
- [ ] `baseline-1.0` label added to all 12 approved Jira Stories.
- [ ] REQ-013 remains Deferred and is not given the baseline label.
- [ ] `git log --oneline --decorate` shows the two commits and tag.
- [ ] GitHub Releases / Tags shows `v1.0`.

## Important notes

- Replace `<your-username>` in the clone URL with your actual GitHub username.
- The dates and author/approver names shown in the screenshot's sample Version History are examples. Use the actual details required by your instructor or project.
- Do not create the baseline tag before the approved v1.0 commit; the tag should identify the approved baseline.
