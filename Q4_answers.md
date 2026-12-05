# QUESTION 4 – Victoria University Orientation and Student Support Hub

## 4(a) Orientation website
The working page is `orientation.html`. It contains a semantic header, navigation bar, main content, five sections and footer. The five navigation links use section IDs so a student can move directly to Registration, Timetable, Fees and HESFS Loans, Free AI Training, and Student Guild and Contacts. Each section contains a heading, explanatory paragraph, list and a Back to Top link. Two images include meaningful alternative text, width and height attributes.

## 4(b) External CSS and Box Model
The external stylesheet is `orientation.css`, linked from `orientation.html` using a link element in the head. Every information section uses the CSS box model:
- **Margin:** creates space outside the card.
- **Padding:** creates space between the card border and its content.
- **Border:** outlines the card.
- **Width:** controls the horizontal size of the card.

The required CSS comment `Question 4b Box Model` is included at the top of the stylesheet.

**Why external CSS is better (under 120 words):**  
External CSS keeps the design separate from the HTML content. One stylesheet can control many pages, so the website has a consistent appearance. If the colours, spacing or fonts need to change, the developer edits one file instead of changing every page. It also makes HTML easier to read and maintain. Browsers can cache the stylesheet, which may reduce repeated downloads when users visit more than one page.

## 4(c) Hyperlinks and iframes
The working page is `campus.html`. It has three links: Free AI Training, Programmes and HESFS Loans. Each link uses `target="resourceFrame"` to open in the iframe named `resourceFrame`. A second iframe displays a Google Map for Victoria Towers, 1–13 Jinja Road, Kampala.

**Privacy and security concern (under 100 words):**  
An embedded third-party page or map may collect information such as a visitor's IP address, browser details and interaction data. The university should tell users when third-party content is embedded, use trusted providers, avoid sending unnecessary personal information, and review the provider's privacy terms. Under Uganda's Data Protection and Privacy Act, 2019, personal data should be handled lawfully, fairly and transparently, with appropriate safeguards. The map iframe uses a descriptive title and lazy loading.

## 4(d) Review of the current Victoria University website

### Simplified website tree diagram (two levels)

```text
Home
├── About VU
│   ├── Our Teams
│   ├── Governance
│   └── Collaboration & Partnerships
├── Admissions
│   ├── Undergraduate
│   ├── Postgraduate
│   ├── Academic Upgrading
│   └── Short Courses
├── Academics
│   ├── How You Will Learn
│   ├── Exemption & Credit Transfer
│   └── VClass
├── Students
│   ├── Students' Charter
│   ├── Life at VU
│   └── Get To Work
├── News & Gallery
│   ├── VU News
│   └── Photos Gallery
├── Library
│   ├── Lending Services
│   ├── Electronic Services
│   ├── FAQs
│   └── Off Campus Resources
└── Apply Now
```

### Two strengths
1. **Main areas are grouped in the navigation.** Admissions, Academics, Students, News and Library are separate headings. This helps a new student understand where information is likely to be found.
2. **Important contact and quick links are available.** The homepage provides quick links and local contact information, including the Kampala address, email and toll-free number. This gives students another way to get help if they cannot find an answer online.

### Two weaknesses and improvements
1. **The navigation contains several layers and many links.** On a phone, nested menus can require extra taps and make it harder for a new student to find a common task.  
   **Improvement:** Add a clearly labelled mobile menu and a short “New Students” section with direct links to registration, timetable, fees, loans and student support.
2. **New-student tasks are spread across different areas.** A student may need to move between Admissions, Academics, Students and external loan information to complete basic tasks.  
   **Improvement:** Provide one Orientation and Student Support Hub with a step-by-step checklist, search, contact details and links to official services.

**Review note:** The tree above is based on the navigation structure visible on the official website during this review. Mobile usability comments are recommendations based on the depth and grouping of the navigation; they should also be checked on an actual phone before final submission.

## References
- Victoria University official website: https://vu.ac.ug/
- Victoria University undergraduate programmes: https://vu.ac.ug/programmes/under-graduate
- Victoria University free AI training announcement: https://vu.ac.ug/news-blog/victoria-university-empowers-students-with-free-ai-training-1745660784188
- Uganda Ministry of Education and Sports – HESFS: https://www.education.go.ug/higher-education-students-financing-scheme/
