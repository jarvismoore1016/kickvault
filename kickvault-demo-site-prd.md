# **Requirements Document: KickVault Demo Website**

## **Overview**

KickVault is a deliberately flawed shoe collection and care tracking website built as the primary demo artifact for the IxDF Master Class on AI and Design Systems. The site must look like a real product built quickly by someone without a design system — not cartoonishly broken, but with enough systemic issues that an AI-powered audit surfaces meaningful findings across visual consistency, accessibility, and component reuse.

## **Purpose**

This site serves three functions during the master class:

1. **Demo 1 (Audit):** AI scans the site and produces a structured report identifying all baked-in shortfalls  
2. **Demo 2 (Design System Creation):** AI uses audit findings to extract tokens and build reusable components, replacing the inconsistent implementations  
3. **Demo 3 (Documentation):** AI generates component documentation, usage guidelines, and a token reference from the newly created design system

## **Site Structure**

The site consists of four pages:

**1\. Landing Page (index.html)** A hero section promoting KickVault with a tagline, a call-to-action button, and a featured shoes section showing three to four shoe cards. Includes a top navigation bar and a footer.

**2\. Collection Page (collection.html)** A grid of shoe cards showing the user's collection. Each card has a shoe image, name, brand, condition status indicator, and last worn date. Includes filtering or sorting UI that doesn't need to be functional — just visually present.

**3\. Shoe Detail Page (detail.html)** A single shoe view with a larger image, shoe information (brand, model, purchase date, times worn), a condition status, and a care tips section with maintenance recommendations. Includes a back button and edit action.

**4\. Add Shoe Form (add.html)** A form for adding a new shoe to the collection. Fields include shoe name, brand, model, purchase date, color, condition, and image upload. Includes a submit button and cancel action.

## **Deliberate Shortfalls**

### **Visual Consistency Issues**

**Colors (no shared palette):**

* Hero section uses `#2563EB` for the primary button  
* Navigation links use `#3B82F6` for hover state  
* Collection page card buttons use `#2980B9`  
* Detail page action button uses `#1E90FF`  
* Form submit button uses `#4A90D9`  
* Body text alternates between `#333333`, `#444444`, and `#4A4A4A` across pages  
* Gray backgrounds shift between `#F5F5F5`, `#FAFAFA`, `#F0F0F0`, and `#F8F8F8`

**Spacing (no grid, arbitrary values):**

* Landing page hero padding: 45px top, 30px bottom  
* Card padding varies: 16px on landing page, 20px on collection page, 14px on detail page  
* Navigation padding: 13px vertical  
* Form field spacing: 18px between some fields, 25px between others, 12px between label and input in some places, 8px in others  
* Section spacing: 50px on landing, 35px on collection, 60px on detail  
* Grid gap between cards: 15px on landing, 22px on collection

**Typography (no scale):**

* Hero heading: 42px  
* Section headings shift between 28px, 24px, and 26px across pages  
* Body text: 16px on some pages, 15px on others, 14px on the form  
* Card titles: 18px on landing, 17px on collection  
* Mixed font families: the hero uses one Google Font, body uses another, form labels use a third  
* Font weights used inconsistently: some headings are 600, others 700, some bold tags used instead of weight

**Border Radius:**

* Cards on landing: 12px  
* Cards on collection: 8px  
* Buttons: some at 4px, some at 6px, the hero CTA at 24px (pill shape)  
* Form inputs: 4px on some, 0 on others  
* Image containers: some rounded, some not

**Shadows:**

* Landing page cards: 0 2px 8px rgba(0,0,0,0.1)  
* Collection cards: 0 1px 4px rgba(0,0,0,0.15)  
* Detail page card: 0 4px 16px rgba(0,0,0,0.08)  
* Some elements have box-shadow, others use border for similar visual effect

### **Accessibility Issues**

**Contrast:**

* Subtitle text on the landing hero: light gray (`#999999`) on white background — fails WCAG AA  
* Card metadata text (last worn date): `#AAAAAA` on `#F5F5F5` — fails WCAG AA  
* Placeholder text in form: `#CCCCCC` — fails WCAG AA  
* Disabled button state: barely distinguishable from background

**Labels and ARIA:**

* Form inputs use placeholder text as the only label — no visible label elements  
* Search/filter input on collection page has no label  
* Icon-only buttons (edit, delete, back arrow) have no aria-label  
* Shoe images missing meaningful alt text — either empty alt or no alt attribute  
* Condition status shown as colored dots only (green, yellow, red) with no text label

**Focus and Keyboard:**

* CSS includes outline: none on interactive elements with no replacement focus style  
* Tab order is not logical on the detail page  
* Modal or overlay for delete confirmation (if included) has no focus trap

**Touch Targets:**

* Some icon buttons are smaller than 44x44px  
* Close/dismiss elements are small and hard to tap  
* Filter chips or tags have tight spacing and small hit areas

### **Component Reuse Issues**

**Buttons:**

* Landing page hero button is styled completely differently from card buttons  
* Collection page uses a different button implementation than the form page  
* At least three different approaches to button styling: inline styles on one page, a .btn class on another with different properties, and a styled button element on a third  
* No consistent height scale — buttons range from 32px to 48px with no pattern

**Cards:**

* Landing page featured shoe cards and collection page shoe cards are built with different HTML structures  
* Landing cards use a different class naming scheme than collection cards  
* Padding, image treatment, and content layout differ between the two  
* Both could clearly be the same component

**Navigation:**

* Navigation is coded separately on each page rather than being a shared component or include  
* Active state styling differs between pages  
* Mobile behavior (if any) is inconsistent

**Form Elements:**

* No shared input styling — each form field styled individually  
* Select dropdowns styled differently from text inputs  
* No consistent error state pattern

**No Shared Styles:**

* No CSS custom properties or variables  
* No shared utility classes  
* Heavy use of element-specific or page-specific selectors  
* Some inline styles mixed with external CSS

### **Documentation Gaps**

* No README explaining the project  
* No style guide or design documentation  
* No component inventory  
* No token reference  
* No accessibility statement  
* Code comments are sparse and inconsistent

## **Technical Requirements**

* Built with plain HTML, CSS, and minimal JavaScript (no frameworks)  
* Each page is a separate HTML file  
* CSS can be a mix of a shared stylesheet with page-specific overrides and some inline styles (this inconsistency is intentional)  
* Images can use placeholder services or simple colored rectangles  
* Interactive behavior (filtering, form validation) does not need to work — the visual layer is what matters for the demos  
* The site should be viewable by opening HTML files directly in a browser — no build step required

## **Success Criteria**

The site is successful if:

1. It looks like a plausible real product at first glance — not obviously broken  
2. An AI audit reliably surfaces findings across all four categories (visual consistency, accessibility, component reuse, design system readiness)  
3. The issues are clear enough that a master class audience can understand them when pointed out  
4. The codebase is simple enough that AI can generate a design system from it within a 15-minute demo window  
5. The resulting design system and documentation are visibly better than the original — the before and after tells a compelling story

