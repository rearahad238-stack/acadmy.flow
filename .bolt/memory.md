# Project memory

## Product intent & audience

- AcademyFlow is an attendance tracking app for an academy/educational context.
- Originally migrated from GitHub as-is; now actively receiving feature additions.
- Quick Roll Number Attendance feature implemented for staff who need rapid, keyboard-only attendance marking by Roll Number (e.g., at a classroom door).

## Brand personality & voice

- Not yet established — user prefers focused, functional communication over deep inspection of existing pages.

## Visual design & UX direction

- **Stack**: React + TypeScript, Vite, Tailwind CSS, Supabase.
- Pages, components, and store are located under the `src/` folder.
- Attendance page uses a tabbed layout; tabs include "Mark Attendance," "History," and now "Quick Entry."
- Quick Entry UX: large roll-number input field, auto-clear and refocus after each entry, green confirmation with student name + roll number, red error messages for unknown/wrong-section/duplicate entries, inline Undo button per confirmation, live count badges (Present / Absent Candidates / Not Marked).
- Input disabled when session is locked/submitted.

## Decisions, constraints & rationale

- **Preserve existing workflows**: new features must reuse existing attendance state, student records, permissions, lock rules, and absence verification — no rebuild or redesign.
- **Quick Entry implementation**: added as a third tab on the existing Attendance page; only that file was modified.
- **Undo behavior**: clears the mark (returns student to unmarked), does not set Absent.
- **No auto-marking**: unentered students are never automatically marked Present.
- **Error handling covers**: unknown roll numbers, valid roll number in a different section, and duplicate marks (with existing status shown).
- **QR scanning**: explicitly deferred — not implemented yet.
- **Verification**: TypeScript check and production build both pass after changes.

## Open questions & assumptions

- `.env` still missing from repo; Supabase keys needed if runtime functionality is exercised.
- Full feature set and page structure beyond Attendance remain largely unexplored.
- QR scanning is a planned future feature but scope/timing is unspecified.