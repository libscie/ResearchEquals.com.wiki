> [!WARNING]  
> This page is deprecated and may be removed soon.

## `z-index`

Category | Element | Currently | Should be
-- | -- | -- | --
Modals | “Start collecting today” | z-999 (not working) | z-40
Modals | “Confirm publication” | z-10 — too low? | z-40
Modals | Detached search algolia | z-index: 999x (set in CSS) |  
Slide out | Quick draft | z-10 | z-30
Slide out | Author order | (none set) | z-30
Slide out | Previous & Next module | (none set) | z-30
Profile edit modal | settings.tsx - | z-10 | z-20
Banners | “Looking for Collections?” | z-50 —it's too high | z-10
Navbar & navbar dropdown | Navbar | z-50 —may be too high | z-10
https://github.com/libscie/ResearchEquals.com/issues/897 |   |   |  
General content | Other content | 0 | 0


<p>(For any places where we can remove the z-index declaration, and it works, we may want to remove it…)</p>
