# Rise — Claude Code Handoff

## Purpose

This file is the shared source of truth for continuing Rise in Claude Code. Read it before changing the product. Preserve the working end-to-end experience, then improve it with deliberate product and design judgment.

## Live product

- Public app: https://ajeetrashi.github.io/rise/
- Repository: https://github.com/ajeetrashi/rise
- Product name: **Rise — An app for teens**
- Positioning: **A fun place for teens to learn money management, build streaks and earn rewards through real progress.**

Do not change the public URL unless Ajeet explicitly requests it. Do not add AI, ChatGPT, Claude, or LLM branding to the user-facing product.

## Product idea

Rise is a teen financial-capability experience presented through a fictional youth banking partnership. It turns short, practical lessons into visible progress, streaks, Sparks, family missions, and parent-approved rewards.

The emotional promise is not “study finance.” It is: make one useful money move today, feel progress immediately, and unlock experiences that money cannot simply buy.

### Audience

- Primary: teens roughly 13–18
- Secondary: parents or guardians who approve rewards and control categories
- Potential partners: banks, youth-account providers, Mastercard-style experience and reward ecosystems

### Safety and trust principles

- No teen spending is required to progress.
- Rewards recognize learning and progress, not consumption.
- No social feed, advertising, or public comparison.
- Parents see progress, not private lesson answers.
- Redemption requires parent approval.
- The teen does not receive a payment card through Rise.
- Family Boost uses only an eligibility signal; it does not expose merchant names, purchase amounts, or transaction history.

## Current end-to-end journey

1. A branded welcome page introduces Rise and opens directly into the demo as Jordan.
2. The home screen shows today's lesson, streak, Sparks, daily wins, weekly progress, and the next experience.
3. The teen opens a short lesson about giving money three jobs: needs, wants, and future.
4. The lesson includes an explanation, example, and scored question.
5. A correct answer earns 15 Sparks, moves the demo from 785 to 800, extends the streak from 12 to 13 days, and unlocks the Creator Studio Session.
6. The teen requests parent approval from Rewards.
7. The Parent Hub explains cost, timing, participant details, consent, funding, and data use.
8. The parent approves the experience.
9. Progress and approval state persist across browser refreshes.

The app also includes a family mission, everyday reward explanations, privacy details, configurable parent controls, and a demo reset.

## Product mechanics

- Sparks are earned through progress, never purchased.
- The featured experience unlocks at exactly 800 Sparks.
- The current lesson awards 15 Sparks.
- The default demo starts at 785 Sparks and a 12-day streak.
- Lesson completion results in 800 Sparks and a 13-day streak.
- Everyday rewards remain issuer-funded and parent-approved.
- Family Boost is capped and funded by the bank based on eligible adult-account activity.

Keep thresholds, labels, progress percentages, and completion messages mathematically consistent across every screen.

## Current information architecture

- Home: daily action, featured unlock, weekly streak, Family Boost
- Learn: lesson path, current lesson, upcoming lessons, family mission
- Rewards: featured experience, everyday rewards, transparency explanation
- Me: identity, streak and skill stats, badges, privacy summary, demo reset
- Parent Hub: approval request, category controls, funding and data explanation

Desktop uses a left navigation rail. Mobile uses a persistent bottom navigation bar.

## Design direction

The current visual language is energetic but premium: dark ink surfaces, warm coral, electric blue, rounded cards, large editorial type, and playful symbols. Preserve the contrast between youthful energy and financial trust.

When embellishing:

- Improve hierarchy, rhythm, microcopy, motion, and responsive polish.
- Keep interactions fast and obvious for a teenager.
- Prefer one strong action per screen.
- Use progress and celebration without making the app feel childish.
- Avoid generic fintech dashboards, dense charts, corporate stock imagery, and gamification that encourages spending.
- Keep accessibility, keyboard behavior, reduced motion, and readable contrast in scope.

## UAT already completed

The deployable single-file GitHub build was tested on desktop and a 390 × 844 mobile viewport.

Validated:

- Fresh onboarding
- Dynamic date display
- Mobile and desktop navigation
- Wrong-answer and correct-answer lesson behavior
- Disabled completion until a valid answer is selected
- 785 → 800 Sparks calculation
- 12 → 13 day streak calculation
- Reward-unlock copy and 100% progress state
- Parent approval request and approval
- Reload persistence
- Mission, reward, privacy, and funding detail dialogs
- Parent control switches
- Demo reset
- No horizontal mobile overflow
- No browser console warnings or errors on the live site

Previously fixed:

- State loss after refresh
- Conflicting reward thresholds
- Hard-coded weekday mismatch
- Four checkmarks described as a three-day rhythm
- Fake-clickable upcoming lesson cards
- Non-functional mission and reward cards
- Non-functional privacy summary
- Incorrect completion and unlock copy
- Old “Money skills that open doors” browser title

Treat these as regression requirements. Do not reintroduce them.

## Technical notes

- The source app is React/Next-oriented.
- `app/page.tsx` contains the current product flow and state.
- `app/globals.css` contains the visual system and responsive layout.
- `app/layout.tsx` contains page metadata.
- `standalone-entry.tsx` mounts the app for the standalone build.
- `scripts/build-standalone.mjs` produces the self-contained GitHub Pages file.
- `standalone/index.html` is the tested publishable artifact.
- Browser state is stored locally for demo continuity; this is not yet a production backend.

Before publishing any update, rebuild and test the exact static artifact—not only the development server.

## Recommended next phase

1. Inspect the live app and repository before proposing changes.
2. Preserve the complete working journey as the baseline.
3. Create a short enhancement brief covering product, UX, visual design, accessibility, and technical quality.
4. Implement improvements in coherent passes rather than replacing working behavior with a static mockup.
5. Add lightweight automated tests for the core journey and state calculations.
6. Re-run desktop and mobile UAT against the final static artifact.
7. Keep the same GitHub Pages URL.

Potential product extensions should remain grounded in the core promise. Strong candidates include richer lesson variety, goal-based learning paths, parent-created missions, a reward approval history, accessible celebration motion, and a partner-ready content/reward configuration layer.

## Presentation brief

Create a polished presentation that explains Rise as a product and partnership opportunity. Use the live app as visual evidence; do not invent unsupported traction, research statistics, financial projections, or partner commitments.

Suggested 10-slide story:

1. **Rise** — an app for teens
2. **The tension** — money education often arrives too late or feels like homework
3. **The idea** — one useful money win each day
4. **How Rise works** — learn, earn Sparks, build streaks, unlock
5. **Teen journey** — lesson to visible progress
6. **Parent trust layer** — consent, controls, privacy, and transparency
7. **Rewards model** — progress over spending
8. **Experience walkthrough** — key screens from the live product
9. **Why it can matter to partners** — engagement, capability, trust, and differentiated youth relationships
10. **Next phase** — pilot, content expansion, measurement, and partner configuration

Use concise headlines, restrained text, large product screenshots, and a consistent Rise visual system. Clearly label hypotheses and proposed pilot metrics as proposals.

## Definition of done for future work

- The full teen-to-parent journey remains functional.
- Values and states remain consistent across screens.
- Refresh persistence still works.
- Desktop and mobile layouts are verified.
- The production static artifact has no console errors.
- The public URL remains https://ajeetrashi.github.io/rise/.
- User-facing output contains no AI-tool branding.
- The presentation accurately reflects the working product.

