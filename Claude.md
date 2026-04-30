## Context Management & Compression Rules
- **Auto-Compression Trigger:** Monitor context window usage. Proactively execute the `/compact` command when it reaches ~50% capacity.
- **Strict Preservation Rules (during /compact):**
    1. **Current Status:** Always keep the current task and all key architectural decisions made.
    2. **File Tracker:** Keep an updated list of all modified files in the current session.
    3. **Backlog:** Preserve all open, unresolved questions and pending todos.
- **Autonomy:** Do not ask for permission to compact; execute automatically and provide a brief status report of what was preserved.