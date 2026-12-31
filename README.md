# JOSM Guide for Humanitarian Mapathons

> **Status:** Work in Progress — New sections and visual walkthroughs are actively being added.

## Context & Objective

During humanitarian mapathons (such as those organized via the HOT Tasking Manager), volunteer mappers often start with the web-based iD Editor before transitioning to **JOSM** (Java OpenStreetMap Editor) for higher speed and geometric accuracy. While the official JOSM documentation is comprehensive, new volunteers frequently struggle with initial configuration and essential keyboard shortcuts.

This repository contains a streamlined, step-by-step beginner's guide designed to get new mappers operational within minutes.

## Editorial & Style Choices

* **Task-Oriented Architecture:** Organized chronologically from initial setup to data validation and upload.
* **Imperative Mood & Active Voice:** Short, direct action steps starting with imperative verbs.
* **Consistent UI Formatting:**
  * **Bold** for menu paths, dialog titles, and buttons (e.g., **Edit > Preferences**).
  * `Monospace` for keyboard shortcuts, tag keys/values, and plugin names (e.g., `buildings_tools`, `building=yes`).
* **Admonitions:** Dedicated **Note** and **Warning** callouts to prevent common mapping errors (such as editing outside assigned task boundaries).

## Documentation Workflow (Single Sourcing)

This project follows a **Docs-as-Code** and **Single Sourcing** methodology to ensure consistency and eliminate duplicate maintenance:

* **Single Source of Truth:** All content is authored and maintained exclusively in Markdown (`josm-guide.md`) using **Visual Studio Code**.
* **Automated Multi-Format Output:** The printable deliverable (`josm-guide.pdf`) is generated directly from the Markdown source via the *Markdown PDF* extension, keeping web and PDF versions synchronized.
* **Version Control:** Updates are tracked via Git with descriptive commit history.

## Repository Structure

* `josm-guide.md`: Master Markdown source file containing the procedural guide and keyboard shortcut cheat sheet.
* `josm-guide.pdf`: Auto-generated PDF deliverable synchronized with the Markdown source.
* `assets/`: Annotated screenshots supporting key setup and validation steps.

## Feedback & Support

This repository is maintained as a personal reference guide, so **pull requests are not accepted**. 

* **Found this guide helpful?** Feel free to give the repository a **Star** at the top right!
* **Questions or suggestions?** Join the **Discussions** tab or open an **Issue** to share your feedback.
