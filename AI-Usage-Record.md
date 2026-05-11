## AI Usage Record
This project is a software engineering assignment for the COMP2850 group at the University of Leeds. This assignment has been rated **amber** for use of generative AI. (allowing the use of AI in **auxiliary roles**, and **a declaration must be made**).

> Reference: Section 7 of the COMP2850 assignment - "Academic Misconduct and Plagiarism / Generative AI". 

>The assignment explicitly permits the use of AI for: 
>- Proofread and translate text.
>- Generate spoof data for testing.
>- Summarise and explain parts of the specification for your own >clarity.
>- Support you with debugging (suggesting where you may have made a mistake in your code, or deciphering an error message)
>- Supporting you with understanding a concept or piece of code which you are struggling with.
>- Support you in developing front-end code



## Tool List

| Tool | Model | Member |
|------|------|----------|
| Claude Code | Claude Sonnet 4.6 | Haoyan Xing |

---

## AI contributions recorded by tools

**Tool：Claude Code**
**User:** Haoyan Xing

#### Contributions 1: Front-end code generation for the entire site + color iteration modification

- **Affected Files**:
  - `static/css/styles.css` (approximately 511 lines)
  - `static/js/app.js` (all front-end interaction logic)
  - `static/index.html` (all page templates)
  - `static/icons/*.svg` (all 23 icons' files)

- **What the AI did (Phase 1 - Initial Draft)**:
  - Generated a complete CSS styling system, JS interactions, and HTML structure based on project requirements.

- **Issues Found by Manual Review**:
  - Insufficient color contrast (e.g., light green button is failed with the WACG test )

- **What the AI did (Phase 2 - Color Correction)**:
  - Received manual instructions: "Change some buttons' color to black background + white text, change some buttons' color to dark green background + white text, maintaining WCAG contrast standards"

- **Manual Verification**:
  - Check each page's new colors in Edge, using DevTools to verify contrast (text ≥ 4.5:1)
  - Confirm no console errors and that all interactions (theme switching, mobile menu, search modal box) functions are normal

#### Contributions 2: Wiki system architecture detailed analysis
- **Affected Files**: High-Level Architecture Overview, Layer Breakdown
- **What the AI did**: Analyzed codebase, generated architecture description and module breakdown
- **Manual Verification**:
  - Cross-checked each module name and dependency against actual project structure
  - Verified that described layers (Routes → Service → Repository) match real call chains

#### Contribution 3: Write code comments
- **Affected Files**: 
  - `static/css/styles.css`
  - `static/js/app.js`
  - `static/index.html`
  - `static/games/gomoku.html`
  - `main/kotlin/com.obg/...`

- **What the AI did**: Added comments explaining parameters and function behavior
- **Manual Verification**:
  - Read comment line to confirm parameter types and descriptions match actual implementation

