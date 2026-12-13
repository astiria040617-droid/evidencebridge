# EvidenceBridge

**CSI405 Interactive Systems · Individual Project · Xinyu Wan**

[Open the final application on GitHub Pages](https://astiria040617-droid.github.io/evidencebridge/)

## Abstract

EvidenceBridge is a browser-based workspace for literature review writing. It combines AI-assisted literature search, PDF reading, evidence collection, and citation management. Writers can search for papers from a claim in their draft, save a passage as an evidence card, and link it back to the claim. Each card keeps the excerpt, its source page, and the writer's interpretation together. Before exporting a Markdown manuscript, writers can compare their claims with the linked passages and formatted references.

In a task-based evaluation with seven participants, six identified search or recommendations as helpful, and six exported manuscripts with three traceable citations. The quick-start guide and side-by-side export review were added after the evaluation.

## User Manual

### 1. Get started

Open the hosted application in a web browser. The AI-assisted search requires no personal API key. Workspace data is saved in the current browser.

| Workspace | What you can do |
|---|---|
| **Writing** | Draft a review, mark claims, search for papers, link evidence, and export manuscripts. |
| **Sources** | Import papers, read PDFs, manage bibliographic details, and create evidence cards. |
| **Review** | Check excerpts, revisit links to claims, and see how many cards remain unlinked. |

Open **Quick start** in the toolbar for a five-step guide through writing, marking a claim, finding papers, linking evidence, and exporting citations. Each step provides a short instruction and a button for the relevant action. Use **Hide** to close the guide and **Quick start** to reopen it. The language button switches the interface between English and Chinese.

### 2. Draft and mark claims

1. Open **Writing**, select **New article**, and enter a manuscript title. Write or paste your draft into the editor.
2. Select a sentence or passage that needs a citation and choose **Mark as claim**.
3. Switch to **Claim highlights** to see the marked passages in context. Select a claim in the right-hand panel to see its wording and linked evidence.

Use **Locate in manuscript** to find the selected claim in the draft. Use **Article history** to return to an article you worked on earlier.

### 3. Find and import papers

1. With a claim selected, click **Find related papers** and choose a search purpose.
2. Enter English keywords or select **Generate keywords with AI**. Edit the suggested query if needed and optionally set a publication year range.
3. Click **Search & recommend**. Read **Why relevant** and **Check before using** on each result, expand **View abstract**, or open the publication page. Select **More recommendations** if you need additional candidates.
4. Use one-click import when an accessible open-access PDF is available. If the file cannot be retrieved, open the publication page or upload a copy through **Sources → Import materials**. You can also save the abstract separately or add a paper to the reading list.

The recommendation notes are based on the available title and abstract. Open the original paper to check the passage you plan to cite.

### 4. Read a source and capture evidence

Open **Sources** and choose a paper from **My sources**. You can filter the list by title, author, or DOI. Choose **Text reading** for extracted text or **PDF layout · selectable** to read and select text directly on the original page. Use the zoom controls to adjust the view and the controls below the document to turn pages or jump to a page number.

Select a passage and click **Capture selection**. The card form shows the excerpt, the source title, and the page number. Choose a content type, write your interpretation, and add any limitations or points to check. Select **Save evidence**. If direct selection is difficult, use **Manual capture** to enter the excerpt yourself.

| Additional tool | How to use it |
|---|---|
| **Focus reading** | Expand the reader. Select **Exit focus** to return to the regular layout. |
| **Download original** | Save a copy of the imported PDF. |
| **Details** | Edit fields such as title, authors, year, journal, and DOI. Use **Match bibliographic details** to look up a publication record, then check the details before saving. |
| **Paste text** | Add a text source directly to the workspace. |
| **Reading list** | View saved papers under **Unread** or **Read**. Select **Mark as read** when you finish a paper. Reading status is managed separately from PDF import. |
| **Evidence inbox** | Search saved excerpts or interpretations, filter by source, and follow a card's source link back to the captured page. |

### 5. Link evidence and insert a citation

Return to **Writing**, select a claim, and choose **Link existing card**. Pick a saved card, classify the relationship as **Supports**, **Challenges**, **Background**, or **Undecided**, and explain why the passage belongs with this claim.

Use **Check source** to revisit the original passage or **Edit link** to revise the relationship and its reason. When you are ready to cite the paper, select **Insert source marker** to add a marker that corresponds to its reference entry. Use **All claims** to inspect the evidence attached to each claim and see how many distinct sources it draws on.

### 6. Review your evidence

| Review indicator | What it shows |
|---|---|
| **Cards to check** | Evidence cards awaiting a check against the source. |
| **Links to confirm** | Relationships between claims and evidence that still need confirmation. |
| **Unlinked cards** | Saved excerpts that have yet to be associated with a claim. You can keep them for later use. |

Open **Edit & check** on an evidence card to compare your interpretation with the quotation. You can expand the current page's context while keeping the editor open. If you revise a claim or an interpretation, affected links return to review so you can reconsider the original reason for citing the passage.

### 7. Format references and export

Open **Reference list** to preview the bibliography. Available styles include APA 7, Harvard (Cite Them Right), IEEE, MLA 9, and GB/T 7714–2015. Choose **Copy list** to paste the bibliography elsewhere or **Export TXT** to save it as a separate file.

To export the full draft, select **Export manuscript**. The review table places each claim beside its linked source passage and reference. Check the citation and confirm that the passage supports the wording of the claim. Use **Back to edit** if changes are needed. Select your citation style and click **Export Markdown** to download the draft with its citations and reference list.

### 8. Back up your workspace

Use **Export backup** in the toolbar to save a separate copy of your workspace before switching devices or clearing browser data. To save a readable copy of an individual article, use **Export manuscript**.
