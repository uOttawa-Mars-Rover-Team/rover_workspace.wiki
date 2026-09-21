---
title: Git Branch Naming Guide
---
# Git Branch Naming Conventions

Standardizing our branch names helps keep the repository organized and makes it easy for the team to understand the purpose of any branch at a glance.

## Supported Prefixes

When creating a new branch off of `master`, always start with one of the following prefixes, followed by a forward slash (`/`), and a descriptive name.

| Prefix | Purpose | Example |
|--------|---------|---------|
| **`feature/`** | Developing new features or enhancements. | `feature/usbip-setup` |
| **`bugfix/`** | Fixing bugs or issues in the existing code. | `bugfix/controller-axis-wrong` |
| **`docs/`** | Changes exclusively to documentation (READMEs, wikis, etc.). | `docs/robotic-arm-guide` |
| **`test/`** | Adding missing tests or correcting existing ones. | `test/lidar-unit-tests` |
| **`chore/`** | Routine tasks, maintenance, or dependency updates. | `chore/update-packages-sept-2026` |

## Best Practices

* **Keep it lowercase:** Use lowercase letters for the descriptive part of the branch name.
* **Use hyphens:** Separate words with hyphens (`-`) for readability. Avoid using spaces or underscores.
* **Be descriptive but concise:** The name should clearly indicate what the branch does without being a full sentence.