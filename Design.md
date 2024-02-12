## Design guidelines

* We use the open source design tool [Penpot.app](https://penpot.app/)
* We only use modals where utterly necessary (e.g., confirmation boxes)
* Every action lives on its own route
* We believe people bring life to ResearchEquals. We maintain a monochromatic color scheme throughout. Any further color must be produced or lead to an action from a person. The more that happens, the more vibrant the platform becomes (and vice versa).
* Researchers still like paper - we include aspects from paper into the design
* We show, not tell
* Why, not how / direct benefit, not explainers
* We design for efficiency - to reduce load times, cost to run, and energy usage
  * We do not load additional fonts
* We attempt to design semi-timeless - what this means is that we do not aim to be trendy, but also not super old. We are designing to slowly evolve over time.
* Our base color palette is based on Tailwind (remember the monochromatic base colors? Based off of 50, 200, and 950 for lightmode or 950, 800, and 50 for darkmode).
* If we have to choose, we design for accessibility over aesthetics.


* Design should evoke ...
	* ... soothing / calm
	* ... trustworthy + reliable
* Design elements
	* What are the base shapes to build on?
	* Simplicity over quirky/edgey
	* Colors + shapes over 

> [!WARNING]  
> This following is deprecated and may be removed soon. It is only kept for as long as is needed.

## `z-index`

| Category                 | Element                    | Currently                  | Should be |
| ------------------------ | -------------------------- | -------------------------- | --------- |
| Modals                   | “Start collecting today”   | z-999 (not working)        | z-40      |
| Modals                   | “Confirm publication”      | z-10 — too low?            | z-40      |
| Modals                   | Detached search algolia    | z-index: 999x (set in CSS) |           |
| Slide out                | Quick draft                | z-10                       | z-30      |
| Slide out                | Author order               | (none set)                 | z-30      |
| Slide out                | Previous & Next module     | (none set)                 | z-30      |
| Profile edit modal       | settings.tsx -             | z-10                       | z-20      |
| Banners                  | “Looking for Collections?” | z-50 —it's too high        | z-10      |
| Navbar & navbar dropdown | Navbar                     | z-50 —may be too high      | z-10      |
| General content          | Other content              | 0                          | 0         |
