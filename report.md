Metric
Value
Total Issues Detected
44
Health Points
30.5%
Level of Compliance for WCAG
 WCAG 2.1 / 2.2 AA
Browser / Tool
Chrome / Axe Dev Tools



Critical Issues:
- Elements with an ARIA role that require child roles : In this case element with ID=nav-tab-empresa and role=tablist does not have aria child roles assigned, instead has children elements that are not allowed like “index” 

Serious Issues:
- Ensure links have discernible text: links located in the footer of the page such as the logo of the enterprise and other social media links of the enterprise does not have text visible for screen readers & no title attribute along with no aria-label attribute

Moderate Issues:
-Contrast ratio thresholds (WCAG 2 AA).
-Alt text en imágenes.
Images does not provide alt text for screen readers and persons with daltonism or visual impairment will have a poor experience to read contents of the page


The application has a health rate of 30%, mainly affected by a critical barrier in the main navigation and a general deficiency in color contrast (WCAG AA).




Metric
Value
IAM Score
2 out of 10
Tool
WAVE 



Moderate Issues: 
- Heading is empty and need an structural change to format better each news from this page
To resolve this issue is recommended to wrap each article with <a> use <span> and <h3> for the first paragraph of the news
- Broken Aria reference used in the tablist where contains all the news from the enterprise
To fix this issue is recommended to implement: <button id="nav-home-tab" role="tab">Últimas Noticias</button> to actionate this section with the aria labelled: nav-home-tab


Moderate issues: 9 form fields were found to be missing labels, which may impact users who rely on screen readers. 

Moderate issue: The "Submit" button has no accessible text. Place text content within the <button> element or provide a value attribute for the <input> element so it can be recognized by assistive technologies. 

Moderate issue: The navigation bar dropdown has a broken ARIA reference. The aria-labelledby attribute points to an element ID that does not exist in the DOM, which may prevent assistive technologies from correctly identifying the dropdown label. 

Minor issue: The navigation toggle button includes an aria-label, but the text could be more descriptive (e.g., "Toggle main menu") and should be translated to spanish since it is a web dedicated mainly for spanish native users. Additionally, the aria-expanded attribute appears to be statically set and may not reflect the actual state of the menu. 

Moderate issue: Social media icon links (e.g., Facebook, Instagram) include a title attribute but are missing alt text. The title attribute is not a reliable substitute for alternative text, which is required for screen reader accessibility. 

Moderate issue: The "Remember me" checkbox has an incorrectly associated label. This prevents the label from properly conveying its purpose and functionality to users, particularly those relying on assistive technologies, and may indicate a form labeling implementation issue. 

Moderate issue: The page is missing a first-level heading (<h1>), which can impact the document structure and make navigation more difficult for screen reader users. 

Moderate issue: Heading levels are skipped (e.g., from <h1> to <h3>), which can disrupt the logical structure of the content and make navigation more difficult for screen reader users. 

Minor issue: The "Contacto" and "Ayuda" links, as well as images such as Red Banelco and WhatsApp, contain title attributes that duplicate the visible text or alternative text. This redundancy does not provide additional value for users and may create unnecessary verbosity for assistive technologies. 

Moderate issue: No main landmark is defined on the page. The absence of a <main> element (or equivalent role="main") can hinder efficient navigation for screen reader users by not clearly identifying the primary content region. 
Testing method: Manual keyboard navigation and screen reader validation (NVDA) 

Manual accessibility checks:
Interactive controls are keyboard focusable: Pass
Interactive elements indicate their purpose and state: Pass
The page has a logical tab order: Pass
Visual order on the page follows DOM order: Pass
User focus is not accidentally trapped in a region: Pass
Custom controls have associated labels: Pass

