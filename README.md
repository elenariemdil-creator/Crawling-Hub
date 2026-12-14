# Crawling Hub

**A play-by-post home for Dungeon Crawl Classics (DCC):** asynchronous campaigns, character and party records, Judge tools, and game-aware dice in a neon-lit retrofuture wrapper.

This repository is at the product-planning stage. This document is the product brief, proposed feature scope, implementation outline, and delivery plan. It is not a claim that the features below already exist.

## Product direction

Crawling Hub should make it easy to run and join long-running, text-first DCC campaigns without forcing a group to be online at the same time. It takes inspiration from the play-by-post forum model—campaigns, persistent topics, character voices, and asynchronous turns—while designing its own navigation, interface, and visual identity.

### Design pillars

- **Posts are the game table.** Fiction, table talk, rolls, and Judge rulings stay together in the scene where they matter.
- **Asynchronous by default.** Every campaign has clear turn expectations, participation status, and useful notifications without requiring live chat.
- **Rules-aware, Judge-led.** The app handles records, dice, and workflow; the Judge remains in control of rulings, exceptions, and what is revealed.
- **The whole campaign has a home.** Characters, parties, campaign notes, handouts, and session history connect to the play feed.
- **Retro future, readable first.** Think CRT terminals, amber phosphor, starship-console labels, and restrained scanline/glow effects—not low-contrast novelty UI.
- **Portable and respectful of the game.** Campaigns can export their own content. The product does not ship copied rulebook prose, tables, artwork, or adventure text.

## Audience and roles

- **Player:** joins a campaign, writes in-character and out-of-character posts, maintains their character, rolls when allowed, and follows the party's state.
- **Judge:** creates campaigns and scenes, sets house rules and posting cadence, manages secrets and NPCs, adjudicates rolls, and advances the game.
- **Co-Judge/moderator:** helps manage scenes, players, and campaign content with permissions granted by the campaign owner.
- **Visitor:** sees only public campaign material explicitly made public; private campaigns are invite-only.

## Core experience

### Main navigation

1. **Home / Activity:** unread campaign posts, mentions, pending prompts, roll results that need attention, and upcoming deadlines.
2. **Campaigns:** a user's campaigns, invitations, recruitment listings, and campaign status.
3. **Campaign room:** overview, play feed, characters, party, journal, handouts, rules settings, and member roster.
4. **Character sheet:** identity, attributes, class/level, derived values, equipment, abilities, and a private player notes area.
5. **Account / preferences:** notification controls, accessibility options, privacy, connected accounts, and data export.

The campaign room is the primary destination. A persistent campaign header should show its name, current adventure/arc, party status, posting expectations, and the next open scene.

### Campaigns and scenes

- Create a private, invite-only, or publicly recruitable campaign.
- Set a campaign pitch, content notes, house rules, allowed rules options, time zone, posting cadence, and inactivity policy.
- Support multiple concurrent scenes, including a main party scene, side scenes, downtime, and private Judge/player scenes.
- Let the Judge open, pause, archive, pin, and move scenes; preserve a visible scene history.
- Provide scene participants, status (open, waiting, paused, concluded), last activity, and a clear prompt or next-turn request.
- Support structured recruitment: application questions, player count, expectations, and accept/decline controls.
- Allow players to mark themselves active, away, or withdrawing, with optional return date.

### Posts and conversation

- Threaded campaign posts with in-character, out-of-character, Judge note, and system-event labels.
- Rich text for readable fiction, quoted speech, lists, and links; safe plain-text fallback.
- Drafts, edit history, deletion/tombstone policy, edit windows, and Judge moderation.
- Character/avatar identity selector when a player controls multiple characters.
- Reactions or lightweight acknowledgement for “read/understood” without turning the play feed into a social scoreboard.
- Scene-level roll embeds and handout links; reply/quote-to-post for continuity.
- Optional posting order, turn queue, or freeform mode configured per scene.
- Per-campaign posting cadence and gentle “waiting on” indicators; no punitive streaks.

### DCC character and campaign records

Character sheets should be structured, editable, and versioned. The exact fields and calculations must be configurable by campaign ruleset so a Judge can handle house rules and future supplements.

Support the core campaign lifecycle:

- **Zero-level funnel:** multiple fragile characters per player, occupations, starting gear, party formation, casualties, and the transition of survivors to a class.
- **Character creation and advancement:** identity, ancestry, occupation, class, level, abilities, hit points, Luck and its relevant character notes, alignment/deity where used, experience, and advancement history.
- **Class features:** structured sections for class abilities and resources; allow the Judge to add campaign-specific fields.
- **Equipment and treasure:** inventory, quantity, carried/equipped state, notes, encumbrance if the campaign tracks it, and shared party treasure.
- **Conditions and resources:** wounds, temporary effects, ammunition, daily/scene resources, and other Judge-defined trackers.
- **Retainers and NPCs:** compact records with owner, role, status, and campaign visibility.
- **Party dashboard:** member status, shared resources, current location, marching order or caller if used, and party notes.
- **Journal:** session recaps, character milestones, campaign timeline, and links back to the scenes where events occurred.
- **Privacy controls:** player-only notes, Judge-only notes, party-visible fields, and public campaign details must be clearly distinguished.

Avoid silently recalculating historical results when a character changes. Store the values and rule settings used at the time of a roll or advancement.

### Dice and rules workflow

The dice roller should support standard polyhedral dice, pools, modifiers, and the DCC dice chain, including nonstandard die sizes where enabled by the campaign. It should produce a persistent, legible roll card with:

- roller and character, scene, timestamp, expression, modifier, result, and optional reason;
- the applicable campaign ruleset/house-rule identifier;
- visibility (public, participants, Judge-only), with Judge rolls able to remain secret;
- an auditable record of the roll event and any correction or reroll, rather than silently replacing a result.

Rules-aware workflows to support, without hard-coding every ruling:

- attack, damage, saves, checks, initiative, and other Judge-defined checks;
- class-specific roll options and resources, including Mighty Deeds, thief skills, spell checks, and cleric checks where enabled;
- spell result workflows, including Judge adjudication and campaign-specific handling of misfires, corruption, or other consequences;
- Luck-related rolls and spending/changes where the campaign tracks them;
- critical/fumble results and other tables as Judge-resolved outcomes;
- Judge-only rolls, secret checks, and revealed results;
- manual result entry for physical dice and external-table adjudication.

The app must not presume a roll is valid just because it matches a preset. The Judge can correct a mistaken setup, annotate the reason, and preserve the original event in the audit history. Avoid automated outcome text that dictates fiction or replaces a Judge's interpretation.

### Turn-based encounters

- Encounter state attached to a scene: participants, initiative/order, round, active turn, and encounter notes.
- Track combat-relevant character resources and conditions, with explicit Judge control over changes.
- Support a map or zone view with optional tokens, labels, and fog/visibility controlled by the Judge; the text scene remains usable without the map.
- Let players post declared actions and fiction in the same scene; make turn status visible without requiring real-time presence.
- Keep the record of state changes and who made them. Encounters can be run entirely freeform if the Judge disables trackers.

### Judge workspace

- Campaign and scene management, member roles, recruitment, and inactivity handling.
- Private NPC/monster notes, secrets, clocks, encounter prep, and campaign-only reference notes.
- Handouts and attachments with audience-specific visibility; access must be checked on every request.
- Templates for recurring prompts, recaps, and house-rule notices.
- Roll review and correction tools, character edits with attribution, and campaign event history.
- Optional spoiler reveal controls and private player messages tied back to the relevant campaign.
- Campaign import/export in a documented format, with private material excluded unless explicitly selected.

## UX and visual system

### Art direction

Use an original **retrofuturist field-console** identity: dark ink/navy surfaces, phosphor teal as the primary accent, amber for warnings and highlights, and warm off-white for long-form text. Pair a characterful display face for headings with a highly legible body font. Use pixel/terminal motifs as accents, not as the only way to communicate meaning.

### Interaction requirements

- Responsive from phone to desktop; writing and reading posts must work comfortably on small screens.
- Meet WCAG 2.2 AA as a target: keyboard operation, visible focus, semantic headings, screen-reader labels, reduced-motion support, and sufficient contrast.
- Do not encode state using color alone. Offer a low-effects mode that removes scanlines, pulsing, and glow.
- Provide autosaved drafts with an explicit saved indicator and a recovery path after navigation or a failed request.
- Clearly mark private content, spoilers, unrevealed rolls, and Judge-only material.
- Use progressive disclosure for game mechanics: everyday posting stays simple, while the sheet and Judge tools expose deeper controls.

## Information architecture and data model

Suggested primary records:

| Record | Purpose |
| --- | --- |
| User | Account, preferences, notification settings |
| Campaign | Owner, visibility, description, rules configuration, house rules |
| Membership | User role, invite/application state, campaign-specific permissions |
| Character | Owner, campaign, structured sheet data, visibility, version |
| Scene | Campaign, participants, status, posting mode, cadence |
| Post | Scene, author/character, content, type, edit history, visibility |
| Roll event | Post/scene, expression, inputs, outcome, ruleset version, visibility, audit metadata |
| Encounter | Scene, round/order, participants, state history |
| Journal entry | Campaign/session, author, visibility, chronology, linked scenes |
| Handout / attachment | Owner scope, storage key, audience, metadata |
| Notification | Recipient, source event, read state, delivery state |

Use explicit campaign membership and scene participation checks for authorization. Do not rely on obscurity of IDs or frontend-only hiding. Treat a post's visibility and a character's field visibility as first-class access rules.

## Technical outline

Keep the initial implementation deliberately small and modular:

- **Web client:** responsive server-rendered web app with typed UI components and accessible design tokens.
- **Application/API:** authenticated service for campaigns, memberships, posts, characters, rolls, and notifications; validate input at the boundary.
- **Database:** relational store for ownership, memberships, ordered posts, audit events, and ruleset versions.
- **Attachments:** private object storage with short-lived authorized links and file-type/size limits.
- **Notifications:** in-app inbox first; email digests and push/web notifications can follow with opt-in controls.
- **Search:** campaign-scoped search with authorization filtering; index posts and journals only after privacy rules are defined.
- **Operations:** migrations, automated tests, structured logs, backups, error monitoring, and an admin audit trail.

Do not introduce real-time infrastructure for the MVP. Polling or refresh-based updates are sufficient for asynchronous play; add live updates only when measured need justifies the operational complexity.

## Delivery plan

### Phase 0 — Product decisions and foundations

- Confirm target DCC edition and what source materials the project is authorized to use.
- Define campaign visibility, post privacy, retention/export, moderation, and account deletion rules.
- Choose the initial stack, hosting, and attachment limits.
- Produce wireframes for the activity page, campaign room, post composer, character sheet, and Judge workspace.
- Establish design tokens and accessibility checks before visual polish.

**Exit:** a reviewed data model, permission matrix, and clickable end-to-end wireframe.

### Phase 1 — Playable MVP

- Accounts, profiles, campaign creation, invitation, membership roles, and basic recruitment.
- Campaign room with multiple scenes, threaded posts, drafts, edit history, and in-character/out-of-character labels.
- Basic character records, zero-level character grouping, party roster, and player/Judge notes.
- Dice roller with standard dice, modifiers, configurable dice chain, roll visibility, and persistent roll cards.
- In-app notifications for invitations, mentions, replies, and scene activity.
- Mobile-responsive retrofuture visual system; accessibility and private-content authorization tests.
- Basic moderation, campaign export, and account deletion.

**Exit:** a small group can create a campaign, invite players, run a funnel scene, post asynchronously, record rolls, and export their campaign data.

### Phase 2 — DCC campaign depth

- Configurable class-specific sheet sections and advancement history.
- Rule-aware roll presets and campaign-configurable Luck/resource tracking.
- Spell and Judge-adjudication workflows; private rolls and reveal controls.
- Encounter turn/order and condition tracking; optional map/zone board.
- Session journal, recaps, handouts, campaign timeline, and search.
- Email digest preferences and improved Judge preparation tools.

**Exit:** a Judge can run a campaign from character creation through advancement with records and rulings attached to the play history.

### Phase 3 — Reliability and community

- Optional public campaign directory and richer recruitment workflows.
- Better import/export, archival, campaign duplication, and reusable templates.
- Additional authorized rules modules and house-rule sharing.
- Performance, usability, and accessibility review based on real campaign use.
- Consider live updates only if asynchronous workflows show a clear limitation.

**Exit:** documented operating procedures, backup/restore test, support/moderation workflow, and validated privacy boundaries at production scale.

## MVP acceptance criteria

- A player can distinguish all campaigns with unread activity and open the correct scene from a notification.
- A campaign owner can create a campaign, invite a player, assign a role, and configure its posting and privacy rules.
- A player can maintain more than one zero-level character in a campaign and link a surviving character to the party.
- A post can be in-character or out-of-character, edited under the campaign policy, and shown in chronological context with its edit history.
- A roll can be attached to a scene/post, use a configured dice expression, be public or private, and remain in the campaign's event history.
- A non-member cannot retrieve private campaign, character, post, roll, or attachment data by changing a URL or request identifier.
- Drafts survive a refresh or recoverable network interruption; failed saves are visible and do not masquerade as success.
- Core reading, posting, character editing, and navigation work with keyboard and screen reader, and in reduced-motion mode.
- A campaign owner can export campaign data and delete the account according to the published retention policy.

## Safety, privacy, and content boundaries

- Campaigns need content notes and a way to pause, revise, or remove content. Consider optional safety tools such as lines/veils and private check-ins.
- Provide block/report and Judge moderation controls, with a clear escalation and appeal path.
- Keep private player notes and secret Judge content outside public feeds, notifications, search results, and exports unless explicitly included.
- Use rate limits, secure sessions, CSRF protections where applicable, upload validation, authorization checks on every resource, and auditable role changes.
- Publish a retention policy for deleted accounts, posts, and campaign exports.
- DCC is a third-party tabletop game. Before shipping game text, tables, art, or branded assets, confirm permission and licensing. Default to original interface copy, rules-neutral mechanics, Judge-entered data, and user-provided references/page citations. Do not bundle adventure content or reproduce rulebook tables.
- Use RPOL only as a product-category reference for asynchronous play-by-post; do not copy its branding, layout, text, or assets.

## Open decisions before implementation

1. Which DCC edition and supplements are in scope for the first release?
2. Should the campaign directory be public at launch, or should all campaigns begin invite-only?
3. Which parts of the character sheet should be automated versus Judge-entered, especially where rules text or tables would otherwise be needed?
4. What hosting, budget, and preferred technology constraints should guide stack selection?
5. What moderation and safety process should apply to publicly listed campaigns?

## Out of scope for the first release

- Replacing the official rulebooks or automating every possible rules ruling.
- Bundling copyrighted adventures, art, rulebook text, or roll tables without permission.
- Voice/video chat, matchmaking algorithms, payments, or a full virtual tabletop.
- Real-time synchronized play as a prerequisite for using the site.
