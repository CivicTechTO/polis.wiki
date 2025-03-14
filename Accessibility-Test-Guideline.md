If you love image and slide structure: A [Get started in Google slide](https://docs.google.com/presentation/d/16zhjkmr-Z2VHQllkTR81zHHKYfbb534xs-U9LmwGsN0)
## Get started
For team member:
1. Read the [task list](https://github.com/orgs/CivicTechTO/projects/4/views/1)
2. Find something that is not assigned to anyone
3. Click on title to read the detailed instructions
4. Set `Assignees` to yourself and change `Status` to `Todo`
5. Change `Status` to `In Progress` and start working on it
6. Finish or Pending
> If you've finished the task, change the `Status` to `Done`
> > - Share things you have done with us on Tuesday Hacknight

> Or, if you've run into issues, change the `Status` to `Pending`
> > - Raise the issue at the Tuesday meeting

For tester:
> Pages requiring testing are:
> - [home page](https://pol.is/home)
> - [open participation page](https://pol.is/4cvkai2ctw)
> - [closed participation page](https://pol.is/5esrbenwxs)
> - [report page](https://pol.is/report/r7f89nk32sjuknecjbrxp)
> - [sign in page](https://pol.is/signin)

> The testing is completed in three phrases:
> 1. Test using the automated devtool
> 2. Test manually using screen reader and keyboard navigator and try to find the behavior that does not meet [Web Content Accessibility Guidelines (WCAG) standard](https://www.w3.org/TR/WCAG21/)
> 3. Browse and review the user experience

**Phase 1 Test**:
1. Go to [Google sheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0)
2. Find a page that does not have a test report (In testing phases we also list pages that need to be tested in [task list](https://github.com/orgs/CivicTechTO/projects/4/views/1) so people can assign themselves)
3. Follow the [tutorial](#test-with-automated-accessibility-tool) to generate test results
4. Follow the [tutorial](#A-Guide-to-add-test-results) to add the test results into the Google sheet

**Phase 2 Test**:
1. Go to [Google sheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0)
2. Find a page that does not have a test report (In testing phases we also list pages that need to be tested in [task list](https://github.com/orgs/CivicTechTO/projects/4/views/1) so people can assign themselves)
3. Follow the [tutorial](#screen-reader--keyboards) to manually verify some detailed tests that the automated test tool may not notice
4. Follow the [tutorial](#A-Guide-to-add-test-results) to add the test result into the Google sheet

**Phase 3 Test**:
1. Visit [Figjam for Whiteboarding](https://www.figma.com/board/jH5Yf09FO48TKUnLmC7p6b/POLIS-AUDIT-UI%2FUX?node-id=0-1&t=1CtnkDdqgNxwaqV2-1)
2. Edit whiteboard for feedback in UX from ordinary users, and experts besides of the screenshots.
3. Follow the [guideline](#UX-Accessibility) to check the web page behavior does not jam with perception
4. Follow the [tutorial](#A-Guide-to-add-test-results) to add the test result into the Google sheet

**Phase 4**:
1. Go to [Google sheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0)
2. Follow [tutorial](#guide-to-convert-test-results) to convert all issues recorded into GitHub issues on [issue page](https://github.com/CivicTechTO/polis/issues) so developers can follow up

## Troubleshoot 🛠️ 
### Mistake in this Guideline
If you can find the edit button on this page
- Refine the guideline for performing Accessibility Testing

If you cannot edit the page
- Create a [new issue about Documentation](https://github.com/CivicTechTO/polis/issues/new?assignees=&labels=docs&projects=&template=documentation.md)
- Tell us where and what to change

### Run into trouble
1. You are working on a task
2. Things do not happen as expected
3. You are confused, looking for help
4. Raise the problem in Slack or [create GitHub issue](https://github.com/CivicTechTO/polis/issues)

## Test with Automated Accessibility Tool
`Axe DevTools` and `WAVE` are two browser extension tools we use for free automated accessibility testing.
- 🥇 Jump to [Accessibility Insights for Web](#Accessibility-Insights-for-Web)
- 🪓 Jump to [how to test with Axe DevTools](#Axe-DevTools)
- 👋 Jump to [how to test with WAVE](#WAVE)
### Accessibility Insights for Web
Follow the tutorial of Accessibility Insights for Web starting from [FastPass](https://accessibilityinsights.io/docs/web/getstarted/fastpass/) all the way down to [Assessment](https://accessibilityinsights.io/docs/web/getstarted/assessment/), it is a Axe with Wizard guiding you on every step with extra tips.
### Axe DevTools
The <strong>Axe</strong> highlights issues (broken down by categories) that do not meet <strong>WCAG guidelines</strong>, and for each issue, has a link to a standalone article dedicated to the specific issue.

<details>
  <summary>The detailed run sheet.</summary>
  
  #### Installation
To install, visit the respective link for the browser of your choice:
- [Google Chrome](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd)
- [Mozilla Firefox](https://addons.mozilla.org/en-US/firefox/addon/axe-devtools/)
- [Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/axe-devtools-web-access/kcenlimkmjjkdfcaleembgmldmnnlfkn)
#### To run a Test
To test the home page of `pol.is` for example
1. Open browser and go to [pol.is](https://pol.is/home)
2. Open your browser's developer tools (Press `ctrl` + `shift` + `i`).
3. Navigate to the `axe DevTools` tab from the more tools (`>>`) drop-down.
4. Fill out the necessary details to get started.
5. From the extension start screen, click `Full Page Scan` to run an automated scan of the entire page.
6. 🕙 Wait
#### Results
The issues overview contains the total number of issues found along with a breakdown, which act as "filters" to view specific issue types or categories:
- "Automatic Issues": Issues found during the automated scan
- "Needs Review": Potential issues in which axe-core was not able to determine with absolute certainty what were true issues. This can often occur with color contrast calculations for text over background images or complex gradients.
- "Best Practices": Issues that do not necessarily conform to WCAG success criterion but are industry accepted practices that improve the user experience

Issues are grouped by the rules that have been "violated". Each violated rule is expandable, and contains:
- the rule description
- a "Highlight" button (that toggles a highlight around the affected element)
- a "more information" link (link to the dedicated help page for the given rule)
- "Element location" (the generated CSS selector for the element with the accessibility issue)
- Remediation guidance (information on how to fix the issue)

#### To report a problem
1. Go to [Access issue log Google spreadsheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0)
2. See if the problem already exists
3. In case a problem is not recorded, refer to [the guide](#a-guide-to-add-test-results) to add the issue to the spreadsheet
4. 🎉 Thank you!
</details>

### WAVE
The <strong>WAVE</strong> browser extension is a free accessibility tool by WebAIM. <strong>WAVE</strong> provides visual feedback about accessibility by injecting icons onto the page. <strong>WAVE</strong> facilitates human evaluation and educates about accessibility issues.
<details>
  <summary>The detailed run sheet.</summary>

#### Installation
To install, visit the respective link for the browser of your choice:
- [Google Chrome](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh)
- [Mozilla Firefox](https://addons.mozilla.org/en-US/firefox/addon/wave-accessibility-tool/)
- [Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/wave-evaluation-tool/khapceneeednkiopkkbgkibbdoajpkoj)
#### To run a Test
To test the home page of `pol.is` for example
1. Open browser and go to [pol.is](https://pol.is/home)
2. Click on the WAVE icon to the right of your browser address bar, or select "WAVE this page" from the context menu.
3. 🕙 Wait
#### Results
WAVE evaluates a page by 6 categories:
- **errors** (failures to meet WCAG that will impact certain users with disabilities)
- **contrast errors** (text that does not meet WCAG contrast requirements)
- **alerts** (potential accessibility issues that requires further human evaluation)
- **features** (elements that improve accessibility when implemented correctly)
- **structural elements** (identified elements on the page that give it its structure)
- **ARIA** (use of ARIA on the page: ensure that labels are used correctly)

The Details tab gives a further breakdown of each category, allowing you to toggle the appearance of the icon types on the page. Each icon type has a reference link (`i` button) that provides useful context about the rule/guideline and recommended ways to comply. Greyed-out icons refer to elements that are in the HTML but are hidden by CSS. 

#### To report a problem
1. Go to [Access issue log Google spreadsheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0)
2. See if the problem already exists
3. In case the problem is not recorded, refer to [guide to add the issue to the spreadsheet](#A-Guide-to-add-test-results)
4. 🎉 Thank you!
</details>

## A Guide to add test results
### Axe
1. In the extension, click on the `Highlight` button, it will toggle a highlight around the affected element(s).
2. Browse through the affected elements using the `>` icon button.
3. Go to [Google sheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0)
4. Add the nature of the issue under the "Issue title" column.
5. Under the "Component/Area" section, add the title of the affected area. This will depend on the nature of the scan you perform- `Full page` or `Partial Scan`.
6. Use the remediation guidance to describe the issue details under the Comments column.
7. Select from the drop-down the "source" of the test.
8. Enter the name of the affected component under the "Affected element" column.
9. Lastly, enter your name under the "Identified by" column.
10. And wait to get credited 🎉 

## Guide to convert test results
1. Go to [Access issue log Google spreadsheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0) and download the document.
2. Remove problems that are already listed in the [GitHub issues](https://github.com/CivicTechTO/polis/issues)
3. Share the document with Gemini (Google's powerful AI) and ask it to write issue statement for each of the problem for our GitHub repository with a `title` and a `Statement`.
4. Copy each of the issues
5. 🎉 Thank you!

<details>
    <summary>Example prompt for Gemini</summary>

```
The attached file contains a list of accessibility problem we found in our test. Now we need to convert it into GitHub issues and report to developers. Your job is to format the issue statement according to following example.
---
**Description:**

The group and statement selection buttons on the participation page should have the `tablist` role to ensure keyboard navigability.  Currently, they are not properly structured for keyboard users.

**Steps to Reproduce:**

1. Navigate to the participation page (e.g. `https://pol.is/4cvkai2ctw`)
2. Attempt to navigate the button groups using only the keyboard.

**Expected Behavior:**

The button groups should be keyboard navigable.

**Actual Behavior:**

The button groups are not properly structured for keyboard navigation.

**Component/Area:** Participation page

**Source:** Other

**Affected Elements:** button groups
```

</details>

## screen reader & keyboards
ℹ️ If you are using Mac, try your screen reader tutorial and then use a screen reader to access a website (e.g. Canadian Tire) to understand how the software is used. This will be helpful for you to identify accessibility issues using screen read and keyboard navigation tools.

**Tools:**
* [NVDA](https://www.nvaccess.org/download/) (recommended) - Free
* [JAWS](https://support.freedomscientific.com/Downloads/JAWS) (if available) - USD$85/home license
* Browser Developer Tools (for inspecting elements and focus)
* Automated Accessibility Testing Tools ([Axe](https://www.deque.com/axe-devtools-accessibility-testing/), [WAVE](https://wave.webaim.org), [Lighthouse](https://chromewebstore.google.com/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk) - Note limitations)

> **Testing Focus:** Keyboard Navigation and Screen Reader Compatibility

<details>
  <summary>The Test Cases.</summary>

### 1. Keyboard Navigation:

* **Tab Navigation:**
    * Verify all interactive elements (buttons, links, form fields, etc.) are reachable using the Tab key.  Follow visual sequence where possible. Note any discrepancies.
    * Confirm the presence of a clear focus indicator ([WCAG 2.4.7](https://www.digitala11y.com/focus-visible-understanding-sc-2-4-7/)) on each element as it receives focus. The indicator should have sufficient contrast (3:1 or higher).  Note any missing or insufficient focus indicators.
    * Check for any elements skipped during tab navigation (e.g., `<a>` tags without `href` attributes).
    * Verify tabbing order aligns with logical reading order.
* **Spacebar and Arrow Keys:** Test functionality of Spacebar and Arrow keys where appropriate (e.g., navigating within menus, selecting radio buttons/checkboxes).
* **Enter Key:** Verify Enter key activates interactive elements (buttons, links, form submissions).

### 2. Screen Reader Compatibility (using NVDA primarily):

* **Headings:**
    * Ensure all headings (`<h1>` to `<h6>`) are used [semantically ](https://web.dev/learn/html/semantic-html)and reflect the page structure.
    * Verify screen reader announces headings correctly and in a logical order.
    * Check for any non-heading elements incorrectly identified as headings by the screen reader.
* **Links and Buttons:**
    * Confirm screen reader announces links and buttons with descriptive text.
    * Verify `<a>` tags used for navigation have `href` attributes; use `<button>` elements for interactive actions within the page.  Confirm consistent usage.
* **Form Fields:**
    * Ensure all form fields have associated `<label>` elements for clear identification.
    * Verify screen reader announces labels and input field types correctly.
    * Test error handling with screen reader to ensure error messages are conveyed accessibly.
    * Confirm character limits on text inputs are announced to screen reader users.  Test character limit warnings are accessible.
    * Placeholder text should not be used as a replacement for labels.
* **Images and Graphics:**
    * Verify all informative images have appropriate alternative text (`alt` attribute) conveying their meaning.  Decorative images should have empty `alt` attributes (`alt=""`).
    * Test complex graphics (charts, diagrams) for screen reader accessibility (refer to previous meeting notes with Solomon).
* **Dynamic Content:**
    * Ensure all changes to the page content (e.g., loading new information, form validation errors) are announced to screen reader users.
    * Verify screen reader announces relevant information when focus changes (e.g., input field descriptions).
* **Voice Recognition:** Test page functionality using voice recognition software to ensure compatibility and identify potential breakpoints.

### 3. Visual Checks:

* **Color Contrast:** Check for sufficient color contrast between text and background elements, especially for interactive elements and important information. Consider users with low vision.
* **Visual Cues:** Ensure interactive elements have clear visual cues (e.g., hover effects, focus indicators) to indicate their interactivity.

### 4. General Usability:

* **Error Handling:** Test error messages for clarity and accessibility.
* **Cognitive Load:** Consider users who may be easily distracted. Ensure clear and concise language, consistent navigation, and helpful cues to prevent users from getting lost.

### To report a problem
1. Go to [Access issue log Google spreadsheet](https://docs.google.com/spreadsheets/d/176knLyqkJ0vxFMH-qtWi9J17-oJ3-ChdLQkISd59oOY/edit?gid=0#gid=0)
2. See if the problem already exists
3. In case the problem is not recorded, refer to [guide to add the issue to the spreadsheet](#A-Guide-to-add-test-results)
4. 🎉 Thank you!
</details>

## UX Accessibility
> ℹ️ All content should be easy to understand.

To enable testers of different level in participating the UX Accessibility evaluation, we uses a whiteboard to collect opinions from users and experts.
1. A whiteboard containing screen shots of the pages of our latest polis version should be provided.
    [Figjam for Whiteboarding](https://www.figma.com/board/jH5Yf09FO48TKUnLmC7p6b/POLIS-AUDIT-UI%2FUX?node-id=0-1&t=1CtnkDdqgNxwaqV2-1)
2. Edit whiteboard for feedback in UX from ordinary users, and experts besides of the screenshots.
3. Analysis and organize the notes in the whiteboard and build tickets/GitHub issues for development.
    Analysis will occur as a group and the notes will be synthesized.

🔑 If you are not familier with UX Accessibility evaluation, here are some [key criteria](https://docs.google.com/document/d/1xWT8x7S0LaMmsxgZrNjOk789VwW353JG/edit?usp=drive_link&ouid=109692055720292476690&rtpof=true&sd=true)

## Resources

Introduction to Web Accessibility:

* [Introduction by Google developers](https://web.dev/accessibility#new-to-accessibility)
* [Introduction by WebAIM organization](https://webaim.org/intro/)
* [Over-simplified checklist for accessibility](https://www.w3.org/WAI/test-evaluate/preliminary/)
* [a11y community resource center]https://www.a11yproject.com/)
* [Guides by UK government](https://design-system.service.gov.uk/get-started/)

This section provides links to valuable resources for web accessibility:

* **WebAIM Tutorial and Examples:** [https://webaim.org/resources/quickref/](https://webaim.org/resources/quickref/) - Examples and tutorials on web accessibility best practices.
* **Accessible Website Gallery:** [AAA11Y.com](https://www.aaa11y.com/en/) - A gallery site introducing wonderfully designed websites that support web accessibility.
* **Chartability:** [https://chartability.github.io/POUR-CAF/](https://chartability.github.io/POUR-CAF/) - A workflow and framework for evaluating the accessibility of data visualizations, systems, and interfaces.
* **WCAG Success Criteria (AA/AAA):**  [https://www.w3.org/TR/WCAG21/](https://www.w3.org/TR/WCAG21/) - The Web Content Accessibility Guidelines; defines success criteria for accessible web content.
* **Mozilla Developer Network (MDN) - Web Accessibility:** [https://developer.mozilla.org/en-US/docs/Web/Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility) - Comprehensive documentation on web accessibility from Mozilla.
* **Highcharts:** [http://highcharts.com](http://highcharts.com) - A charting library with built-in accessibility features, including keyboard navigation, screen reader support, and options for high contrast themes.

Resources for how to... UX review:

* **Screen reader best practice**: [Screen reader user experience best practices](https://www.komododigital.co.uk/insights/screen-reader-user-experience-best-practices/)
* **Color blindness in user interface**: [https://uxdesign.cc/color-blindness-in-user-interfaces-66c27331b858](https://uxdesign.cc/color-blindness-in-user-interfaces-66c27331b858)
    * Color contrast check on Adobe Photoshop accessibility
    * More contrast on design
* **Testing voice over on different devices**: [Assistive technology](https://bbc.github.io/accessibility-news-and-you/assistive-technology/testing.html#how-to-test-with-at)
* **WCAG checker**: [Generic WCAG Testing Free Site Scan](https://www.audioeye.com/lp/wcag-web-compliance/?utm_adgroup=WCAG-Accessibility-Check&utm_source=google&utm_medium=paidsearch&utm_campaign=Generic-WCAG-Testing-Free-Site-Scan-97F&utm_term=w3c%20accessibility%20checker&utm_content=scanner-audioeye&hsa_acc=3628656526&hsa_cam=20558467141&hsa_grp=153731295779&hsa_ad=674017683507&hsa_src=g&hsa_tgt=kwd-298247978085&hsa_kw=w3c%20accessibility%20checker&hsa_mt=b&hsa_net=adwords&hsa_ver=3&gad_source=1&gclid=Cj0KCQjwgrO4BhC2ARIsAKQ7zUn4UF2aXRmDQZPsM7ZDcJlhD8Sqxw9pPM3ZRXevoMuBwVirV8_QpeYaArw4EALw_wc)
* **A11y on Apple**: [https://support.apple.com/en-gb/accessibility](https://support.apple.com/en-gb/accessibility)
