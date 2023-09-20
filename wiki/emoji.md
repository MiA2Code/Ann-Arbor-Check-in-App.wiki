# Common Emoji Usage

### References:

- [Markdown All in One Doc](https://markdown-all-in-one.github.io/docs/contributing/emoji.html#introduction)

- [emoji-cheat-sheet](https://github.com/ikatyang/emoji-cheat-sheet)

- [Gitmoji](https://gitmoji.dev/)

---

### Approved emojis

This section lists all the emojis allowed in commit messages of the mainline (typically the master or main branch). Each table consists of the Unicode code, character, and meaning of each emoji. Each emoji represents a general category of actions.

This specification requires to use single code point. This page is carefully generated. You can copy these emojis with confidence.

### content:

| Emoji                     | Code    | MD code                   | Meaning     |
| ------------------------- | ------- | ------------------------- | ----------- |
| :bug:                     | U+1F41B | `:bug:`                   | Fixing      |
| :sparkles:                | U+2728  | `:sparkles:`              | Feature     |
| :building_construction:\* | U+1F3D7 | `:building_construction:` | Refactoring |
| :fire:                    | U+1F525 | `:fire:`                  | Removal     |

The content is the most significant part of a repository.

Typically, for a repository that hosts a product, the content is the source of the product. For a repository that hosts documentation, the content is the source of the documentation. The concrete definition depends on your project.

- Fixing: Fix a bug, which is typically an error or unexpected behavior.
- Feature: Introduce a new feature, or enhance existing features. For a documentation repository, a feature usually refers to an article.
- Refactoring: A content change that neither fixes a bug nor adds a feature. For instance, reorganization, improving structure, internal renaming, and formatting.
- Removal: Remove dead code or resources.

### Meta

| Emoji                 | Code    | MD code                 | Meaning        |
| --------------------- | ------- | ----------------------- | -------------- |
| :construction_worker: | U+1F477 | `:construction_worker:` | Infrastructure |
| :white_check_mark:    | U+2705  | `:white_check_mark:`    | Test case      |
| :wrench:              | U+1F527 | `:wrench:`              | Configuration  |
| :memo:                | U+1F4DD | `:memo:`                | Documentation  |

Other parts of a repository are meta (the things about the repository itself).

The concrete definition depends on your project.

- Infrastructure: Change build system, test system, and CI/CD configuration files.
- Test case: Change test cases only.
- Configuration: Change miscellaneous configuration files, such as gitignore, editorconfig, and housekeeping bot configuration.
- Documentation: Change documentation only. The documentation here usually consists of repository README, license, contributing guide, code of conduct, and issue templates.

---

## Other emojis

Emojis except the approved are not allowed in commit messages of the mainline, but are useful in communications. This section is a recommendation about their usage. It can be regarded as a complement to [gitmoji](https://gitmoji.dev/).

| Emoji       | Code    | MD code       | Meaning         |
| ----------- | ------- | ------------- | --------------- |
| :zap:       | U+26A1  | `:zap:`       | Performance     |
| :art:       | U+1F3A8 | `:art:`       | Formatting      |
| :boom:      | U+1F4A5 | `:boom:`      | Breaking change |
| :test_tube: | U+1F9EA | `:test_tube:` | Experiment      |

---
