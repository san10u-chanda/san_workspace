# Rules for Claude in san_workspace

## Interaction logging (always on)

Every session that works in this repository must be logged in the `log/` folder.

1. **One file per day:** `log/YYYY-MM-DD.md` (use the user's local date; timezone Asia/Calcutta unless told otherwise). Create the file if it doesn't exist; otherwise append to it.
2. **One entry per session**, added before the session ends (and updated if more work happens later in the same session). Use this format:

   ```markdown
   ## HH:MM — <short title of the session>

   - **Asked:** what the user requested, in one or two lines
   - **Done:** what was actually done or answered
   - **Files changed:** list of paths, or "none"
   - **Open items:** anything unfinished or decided for later, or "none"
   ```

3. **Commit the log** with the session's other changes, or on its own with the message `log: YYYY-MM-DD session`, and push it.
4. **Keep it short and summarized.** Don't paste full transcripts, long code, or tool output.
5. **Never log secrets or sensitive personal details:** no passwords, API keys, tokens, account numbers, or private information about the user or anyone else. Write "[redacted]" instead. This repository is public.
