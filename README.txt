BATWHEALTH WEBSITE - EDITING GUIDE (HTML + CSS only, no JavaScript)

Files:
- index.html : page content, headings, navigation links, coach profiles and sections
- style.css  : colors, layout, spacing, fonts, responsive design and animations
- image files and logo.svg : website images and logo

HOW TO EDIT:
1. Open this folder in Visual Studio Code.
2. Edit index.html for words, page sections, links and profile information.
3. Edit style.css for appearance and layout.
4. Keep all files in the same folder so the paths keep working.
5. Open index.html in a browser to preview the website.

LANGUAGE AND THEME:
- English only and Dark mode only. To change colors, edit the second ":root" block near the top of style.css.

HEARTBEAT INTRO:
- A beating heart and heartbeat line play for about 3.7 seconds, then fade smoothly into the website.
- It is skipped when a menu link opens a section in a new tab, and for visitors who turned on "reduce motion".
- To change its length: edit --intro-wait (top of style.css) and the 3.7s values in the
  "HEARTBEAT INTRO" part at the bottom of style.css.

NAVIGATION:
- HOME, ABOUT, CONTENT submenu links and CONTACT open in new tabs. Content opens its dropdown on hover or tap.
- The CONTENT dropdown has two groups: "Wellness Guide" (Pillars, Exercise, How to, Nutrition, Wellness, Habits) and
  "Our Programs" (Services, Coaches, Appointment, FAQs), separated by a divider. Edit them in index.html (ul id="content-menu").
- ABOUT (#about) and CONTACT (#contact) are two separate sections at the bottom of index.html.

APPOINTMENT FORM:
- Browser checks the required fields, then opens the visitor's email app with the details addressed to batwhealth@gmail.com.
