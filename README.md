# Fates of Legend

## Elevator Pitch Snapshot
- Tarot-inspired post-game collectible experience that turns yearly League match histories into an eight-card archetype deck.
- Each card is triggered by recognisable player behaviours (throws, heroics, off-meta gambles) and can mint rare foil variants for highlight moments.
- Weekly AI spreads retell the player journey with humour and coaching insight, encouraging sharing and re-engagement.

## Hackathon Requirements Checklist
- AWS AI services: Amazon Bedrock (Claude 3) generates narrative spreads; Amazon Comprehend flags sentiment/tilt; AWS Lambda orchestrates analysis.
- League data: Riot Games Match-V5, Timeline-V5, and Champion Mastery APIs fuel performance triggers; data cached securely per policy.
- Deliverables: Source repo under MIT license, demo video walkthrough, methodology write-up, and judge testing instructions.
- Compliance: Uses required AWS + Riot stack, avoids restricted regions, supports individual or team submission, and documents data handling.

## Implementation Plan
1. Foundations
   - Register team on Devpost, confirm eligibility, request AWS credits if needed, create MIT license in repo.
   - Provision AWS accounts, set up Bedrock access, and generate Riot API keys with rate-limit monitoring.
2. Data Pipeline
   - Implement ingestion Lambda pulling season-long match data into S3 via API Gateway webhook.
   - Build ETL Step Functions job to normalise stats, compute per-match features, and store aggregates in DynamoDB.
3. Tarot Engine
   - Define behaviour heuristics per archetype (deaths, objective control, split push time, morale events).
   - Train lightweight AWS SageMaker endpoint (or Lambda) to map features to card probabilities and record foil triggers.
4. AI Narrative Agent
   - Feed aggregated stats + card history into Bedrock (Claude 3) prompt templates to craft weekly spreads and coaching takeaways.
   - Use Comprehend for toxicity detection to modulate tone and surface tilt recovery insights.
5. Experience Layer
   - Build React (Next.js) web app served via AWS Amplify; include deck gallery, spread timeline, and shareable exports.
   - Add authenticated API (API Gateway + Lambda + Cognito) for summoner onboarding and report retrieval.
6. Demo & Validation
   - Capture scripted demo video (data flow + UI + AI spread reveal).
   - Document methodology, testing matrix, and reproducible sample summoner scenario for judges.
   - Write automated tests (unit + integration) and load-test Riot API usage limits with mock data.
7. Submission Prep
   - Finalise README, architecture diagram, runbook, and deployment instructions.
   - Publish demo video, complete Devpost submission, and verify open-source compliance.

## Tech Stack & Services
- AWS: Bedrock (Claude 3), Comprehend, Lambda, Step Functions, API Gateway, DynamoDB, S3, Amplify, CloudWatch.
- Riot Games: Match-V5, Timeline-V5, Spectator-V5 (for highlight context), Champion-Mastery-V4 endpoints.
- Frontend: Next.js + TypeScript, Tailwind CSS, Vite Storybook for components.
- Tooling: IaC with AWS CDK (TypeScript), Jest + Vitest for testing, GitHub Actions CI.

## Deliverables & Timeline
- Week 1: Foundations, Riot data ingestion prototype, initial heuristics.
- Week 2: Tarot engine, Bedrock prompt design, DynamoDB schema, basic UI shells.
- Week 3: Full-stack integration, foil logic, shareable spread exports, testing harness.
- Week 4: Polish, demo video, documentation, submission packaging.

## Open Questions
- Which regions/platforms do we prioritise for the MVP (NA vs multi-region)?
- Do we need GDPR/CCPA disclosures for stored match history if players opt in?
- Should we cache Riot data locally for offline demo resilience, and if so how do we scrub PII?

## Next Steps
- Confirm team roles (data, AI, frontend, devops).
- Set up shared project board and track hackathon milestones.
- Begin API key requests and AWS credit application immediately.
