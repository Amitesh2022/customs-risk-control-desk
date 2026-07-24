# Customs Risk Control Desk

## One-sentence benefit

Customs Risk Control Desk helps authorities identify unsafe low-value imports and coordinate inspections.

## Live demo

[Watch the verified product walkthrough](docs/demo.webm).

## Screenshots

![Customs Risk Control Desk overview](docs/screenshot.png)

## Main features

- See customs checks and their current stage.
- Search by consignment, owner or status.
- Add a new import-safety check.
- Move checks through review and clearance.
- Highlight high-risk consignments.
- Review the targeted inspection plan.

## Technology used

Angular powers the browser application. Java and Spring Boot provide the shared customs service.

## Installation instructions

Install Java 21 or newer, Maven, Node.js and npm. Run `cd backend && mvn spring-boot:run`. In another terminal run `npm ci && npm start`, then open the local address shown on screen.

## Commercial licensing/contact

This portfolio demonstration is not offered under an open-source licence. Contact Amitesh2022 through GitHub to discuss business use or a commercial licence.

## Business problem and users

Large numbers of small online orders can include unsafe or incorrectly labelled goods. This product is useful for customs officers, product-safety authorities and e-commerce control teams.

## Key workflows

Users can review the risk board, find a consignment, add a safety check and move it forward as inspection information is confirmed.

## Angular highlights

Angular keeps the customs view fast and consistent. It provides safe information handling, immediate updates, efficient screen refreshes and automated component checks.

## Java backend highlights

The Spring Boot service lists, searches, creates and updates customs checks. It checks incoming information, returns clear errors, provides a health check and includes automated Java tests.

## Architecture and state flow

The browser calls the Java service on port 8083. The service checks and stores each inspection, then returns it so the risk board refreshes.

## Accessibility and responsive behaviour

Clear headings, labels, progress and keyboard-friendly controls support busy operational teams. The board simplifies on smaller screens while essential status remains visible.

## Verification commands

Run `npm test -- --watch=false`, `npm run build` and `cd backend && mvn test package`.

## Project structure

The `src` folder contains the Angular application. The `backend` folder contains the Java service. The `docs` folder contains the verified screenshot and video.

## Tradeoffs

The demonstration uses sample consignments held in memory. A production version would connect declarations, product identifiers, laboratory evidence and protected authority systems.

## Roadmap

Future work could add product-identifier scans, fee calculations, trader profiles, inspection evidence, authority referrals and risk scoring.
