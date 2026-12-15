---
name: module-scaffolder
description: Plan and build a bounded software module after its purpose and ownership have been agreed. Use for a new module or small feature with a deliberate interface and tests.
---

# Module Scaffolder

1. Inspect existing conventions and reuse an existing module if it already owns the same facts.
2. Write down purpose, owned data, inputs, outputs and dependencies before creating files.
3. Define a narrow public interface; keep implementation details internal.
4. Keep domain logic independently testable. Use adapters for framework, storage and network concerns.
5. Specify events only if consumers need them, including their meaning and expected input/output.
6. Test the core behavior, boundary conditions and failure cases. Use synthetic fixtures.
7. Integrate using the existing project's conventions; run focused tests and report the results honestly.
8. Check that removal affects only declared consumers, and update relevant documentation.

Output: ownership and interface summary, minimal implementation, tests and verification results.

Stop when ownership is unclear, another component is authoritative, or a change would require unapproved production access. Do not claim success merely because files were created.
