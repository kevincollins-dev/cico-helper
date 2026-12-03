# CICO Helper

A browser panel that makes daily Check-In / Check-Out scoring easier in an existing Google Form. Three educators, including me, use it.

**[Try the interactive demo](https://kevin-collins-portfolio.thecollinsk.workers.dev/cico-demo)** · [Read the case study](https://kevin-collins-portfolio.thecollinsk.workers.dev/cico-case-study)

## What's different

Teachers can keep a roster by class period, apply ratings with shortcuts, and see who is finished for the day. Panel selections update the underlying form so teachers can verify them before submitting. The tool works alongside the existing form rather than replacing it.

Try opening the panel, switching periods, and completing a fictional check-in. The demo shows the roster, scoring controls, and daily completion state with a simulated form.

## How I maintained it

I used AI-assisted development to build and refine the JavaScript interface and browser automation, then validated changes in the teacher workflow. I added a version check and installer path so teachers could update without searching for the latest release. When a colleague requested cross-grade support, I kept the original update path while adding grade-specific settings to the new launcher.

## What's here

This repository documents the project. The hosted demo runs the original v7.0.2 panel against fictional records; it cannot submit to the production form. Live form addresses, deployment configuration, production source, and student records are not included.
