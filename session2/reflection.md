\# Session 2 Reflection



\## Q1. Why link Issues, Pull Requests, and Commits?

Linking issues, pull requests, and commits creates end-to-end traceability from the original change request to the exact code modification and merge decision. During maintenance or an audit, anyone can inspect a file change and immediately see why it was requested, who reviewed it, and which commit integrated it.



\## Q2. Lessons from Resolving Merge Conflicts

Resolving merge conflicts locally and on GitHub showed that conflicts happen when two branches modify the same lines of a file from a shared base commit. Instead of blindly deleting conflict markers, a developer must inspect both versions, choose or combine the intended logic, and verify the file before committing.



\## Q3. Role of Peer Review in Change Control

Peer review acts as a lightweight quality gate before changes reach the main branch, catching formatting errors, missing acceptance criteria, or unintended edits early while documenting accountability.

