# Design

## Source of truth
Active · 2026-12-30 · Personal academic homepage. The public [layout reference](https://songminhak.github.io/) guides proportions and reading order. The profile content, CSS palette, and system typeface come from [index.html](index.html) and the portrait from [profile.jpeg](profile.jpeg).

## Brand
Keep the profile personal, quiet, and precise. Lead with the researcher, affiliations, and work. Avoid promotional banners and decorative cards.

## Product goals
Readers should find the research focus, open a paper, or contact the author from the first screen. Preserve the full publication, writing, education, and news history.

## Personas and jobs
Researchers scan venues and author lists. Prospective collaborators follow contact links. Readers looking for technical articles browse titles and summaries.

## Information architecture
Keep a single page. Put the portrait and contact details in a left column. Order the main column as introduction, Papers, Blogs, Education, and News. Keep the existing section anchors.

## Design principles
Use one entry per row, clear heading levels, fine rules between sections, and whitespace between entries. Let titles link directly to the work.

## Visual language
Use the system font stack, near-black text, muted gray metadata, a solid off-white background, and navy links and top rule. Reserve pale blue-gray for the author highlight and burgundy for Spotlight. Italicize conference names and blog summaries, but not links. Keep the portrait gently rounded with a subtle shadow.

## Components
The profile contains a name, role, institution, contact links with equal-sized icons, and section shortcuts. Papers use a numbered list with linked titles, full authors, venue, and bracketed resource links on their own line. Keep the equal-contribution note beside the list and the stars on the appropriate authors. Align publication years to the right of blog titles. Keep dates aligned in Education and News.

## Accessibility
Aim for WCAG AA. Preserve logical heading order, descriptive links, keyboard focus, portrait alt text, and native disclosure controls. Respect reduced motion. Keep the award label readable without color.

## Responsive behavior
Use a centered desktop grid with a 260px profile and an approximately 800px reading column. Keep the profile sticky when it fits. On narrow screens center it above a single, left-aligned reading column. Allow dates and links to wrap.

## Interaction states
Show the newest ten news items, then offer Show all news and Show less. With JavaScript disabled all items remain readable. Omit the disclosure when there are no older items. Give links a visible hover and focus state.

## Content voice
Use first-person English, consistent degree abbreviations, exact paper titles, and the spelling arXiv. Show years in Blogs and month/year dates in Education and News.

## Implementation constraints
Keep the static GitHub Pages site dependency-free. Own design tokens in the inline stylesheet. Review desktop and phone screenshots and verify links, author annotations, keyboard controls, and horizontal fit at 320px.

## Open questions
None.
