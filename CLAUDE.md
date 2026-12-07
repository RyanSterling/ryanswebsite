# Claude Project Notes

> **IMPORTANT FOR CLAUDE:** When working on this project, update this file after completing tasks.

---

## Pending Launch Tasks

### The Content Compass Course
**Status:** Preview mode - not yet launched

When Ryan says he's ready to launch The Content Compass course:

1. Remove the preview check in `src/pages/ContentCompassSalesPage.tsx` (lines 10-20):
   - Delete the `useSearchParams` import
   - Delete the `PREVIEW_KEY` constant
   - Delete the `searchParams` and `isPreview` code
   - Delete the early return that shows "Coming Soon"

2. Set the course to published in Supabase:
   ```sql
   UPDATE courses SET published = true WHERE slug = 'content-compass';
   ```

3. The course will then be live at `/content-compass`

**Preview URL (for testing):** `ryansterling.com/content-compass?preview=compass`

---

## Project Structure

This is Ryan Sterling's personal website at ryansterling.com, built with:
- React + Vite + TypeScript
- Tailwind CSS
- Clerk for authentication
- Supabase for database

### Key Features
- Course sales pages
- Course viewer
- Link-in-bio page
- Assessment tools
- Prompt library

---

## Recent Changes

| Date | Change |
|------|--------|
| 2026-12-07 | **Content Coach skill giveaway** - Added `/content-coach` (static `public/content-coach.html`, Netlify rewrite). Copies the `/claude-skill` (Outlier Tear Down) pattern: posts JSON `{ email, prompt_slug: 'content-coach' }` to the "ryans prompts" n8n webhook (ccf6e619), routed by its Switch, downloads `public/assets/content-coach.skill` right after opt-in. |
| 2026-10-31 | **Extracted Talking Head Editor** - Editor code moved to separate project `/talking-head-editor`. Removed all editor-related components, libs, and routes from this website. |

---

*Last updated: 2026-12-07*
