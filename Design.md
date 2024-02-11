## Design guidelines


> [!WARNING]  
> This following is deprecated and may be removed soon. It is only kept for as long as is needed.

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


### Design guidelines
- The people bring the color - the life - to the pages, not the platform itself. 
	- The more happens, the more vibrant it is. The community is the lifeblood
	- The platform is but the facilitator
- Researchers still like paper. So let's bring paper into the design
    - make it printable
- accessibility is part and parcel of the process. 
	- Accessibility - [Contrast](https://webaim.org/resources/contrastchecker/) - Keyboard navigation - [ARIA components](https://react-spectrum.adobe.com/react-aria/components.html) - Routes > modals

* Design should evoke ...
	* ... soothing / calm
	* ... trustworthy + reliable
	* ... 
* Design elements
	* What are the base shapes to build on?
	* Base colors
	* Simplicity over quirky/edgey
	* Colors + shapes over 
* Energy efficient
* Timeless
* Easy to print
* Achieves
	* Scalability
	* Low energy
* Lazy loading
* Design guidelines
	* Show, don't tell
	* Why, not how / direct benefit, not explainers
