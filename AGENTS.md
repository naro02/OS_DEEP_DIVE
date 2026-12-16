# Operating System Notes

When the user pastes operating system chapter notes in a Codex chat for this folder, save the notes as a chapter page and update the homepage in the same turn.

1. Use the chapter number and topic supplied by the user. For unnumbered notes, use the next unused chapter number. Name the file `chapter01.html` or `chapter01-process-management.html`. When the notes update an existing chapter, keep its current filename and link.
2. Create a standalone HTML page in the repository root. Set the language, UTF-8 encoding, viewport, and page title. Link `style.css` and add a link back to `index.html`. Use a `main` element, one `h1`, and semantic headings, lists, and tables. Wrap wide tables in `.table-scroll` and use `pre` and `code` for code blocks.
3. Preserve the supplied facts, examples, and code. Format for readability and escape pasted HTML when it is meant to appear as text. Keep the pages usable offline.
4. Add or update one entry in the `#chapters` list in `index.html`, in chapter-number order. Use the chapter number and topic in the link text. Remove the `#empty-state` paragraph when adding the first chapter.
5. Use a separate topic branch and pull request for each topic. Start each branch from `origin/main` when it exists, and keep the chapter changes and their homepage link together.
6. Verify the homepage link, the chapter’s back link, and the shared stylesheet path. Review the Git diff, stage only the topic’s files, and commit with a descriptive message. Push the topic branch to `origin` and open a pull request targeting `main`. Leave merging to the user.
7. Push directly to `main` only with the user’s explicit permission for that push. If the remote has no `main` branch, GitHub needs a base branch before a pull request can be opened. Ask the user to initialize it or give explicit permission for a one-time setup push. Report any authentication or remote blockers.
