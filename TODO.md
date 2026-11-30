# TODO

- [ ] **With the first release on macOS 27, say so outside the repo.** The floor is 27 (swift-utils' floor) from the next release on; the build out today still runs on 26, so two things change WITH that release, not before: the tap's `Casks/awake.rb` `depends_on macos: :tahoe` becomes `">= :golden_gate"`, and the site's badge becomes `pnpm garden genesis awake --badge "macOS 27+"`.

- [ ] **The battery read from swift-utils' MachineStates.** `Sources/AwakeKit/Battery.swift` is a battery reader of its own; MachineStates (swift-utils `Sources/MachineStates`) reads a Mac's power, and the floor and the menu read it from there, the app's own reader deleted.

- [ ] **Demo gif in the README.** The one thing that explains the lid-closed case faster than three paragraphs.

- [ ] **Rethink the sudoers model for other people's machines.** The rule is pinned to the installing user, which is right for a single-user Mac and unexamined for anything else: per-user rules mean any of them can disable sleep for everyone. The adopt / external-writer reconciliation already converges multiple writers, so the state machine is fine; the grant model is what needs a decision.
