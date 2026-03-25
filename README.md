**Student ID:** B23110006012
# Phase 1 — Requirements
### HCI Lab: PolyLine Editor Application
**Course:** HCI-CG 2026 | **Phase:** Requirements 

---

## 📌 Overview

This document covers **Phase 1** of the Interaction Design Process (Figure 5.1 from Chapter 5). The goal of this phase is to understand **what users want** and **what currently exists**, forming the foundation for designing and building the PolyLine Editor application.

The requirements phase involves:
- Conducting user interviews / ethnographic observation
- Identifying the gap between what exists and what is needed
- Defining clear user needs and system requirements

---

## 👥 User Interviews

Three interviews were conducted with potential users of a drawing/polyline editing tool.

---

### Interview 1 — Design Student (Age 20)

**Background:** Uses drawing tools occasionally for coursework.

**Questions & Answers:**

**Q: Have you ever used a digital drawing or sketching tool?**
> "Yes, I've used MS Paint and sometimes Canva. But they feel either too simple or too complicated."

**Q: What would you want from a shape-drawing tool?**
> "Something simple — I just want to click and draw lines. I don't need 100 features."

**Q: Would you prefer keyboard shortcuts or on-screen buttons?**
> "On-screen buttons honestly. I never remember keyboard shortcuts."

**Q: What frustrates you most about current tools?**
> "When I make a mistake, it's hard to fix just one point. I have to delete the whole thing."

**Key findings from Interview 1:**
- User wants simplicity
- Fixing individual points is a major pain point
- Prefers visual controls over keyboard shortcuts

---

### Interview 2 — Engineering Student (Age 22)

**Background:** Uses CAD tools and technical drawing software.

**Questions & Answers:**

**Q: What drawing tools do you use regularly?**
> "AutoCAD for technical stuff, but it's way too heavy for quick sketches."

**Q: What features do you find essential in a drawing tool?**
> "Precision. Being able to move or delete a single point without messing up the rest. Also saving my work."

**Q: Would keyboard shortcuts be useful for you?**
> "Absolutely — I use them all the time in CAD. B for begin, D for delete makes sense."

**Q: What is missing from basic tools like MS Paint?**
> "You can't edit individual vertices (points) of a shape. Once drawn, you're stuck."

**Key findings from Interview 2:**
- Power users appreciate keyboard shortcuts
- Vertex-level editing is critical
- Save/load functionality is essential
- AutoCAD is too heavy; Paint is too simple — gap exists in between

---

### Interview 3 — General User / Non-Technical (Age 19)

**Background:** No programming or design experience.

**Questions & Answers:**

**Q: If you wanted to sketch a simple house outline digitally, how would you do it?**
> "I'd use Paint or maybe draw it on my phone. I don't know any special tools."

**Q: If a tool let you click to place points and connect them into shapes, would that be useful?**
> "Yes! Like connecting the dots? That sounds easy."

**Q: Would you be confused if you had to press 'B' to begin drawing?**
> "A little — I'd need a label on screen telling me what to press."

**Q: What would make you stop using an app immediately?**
> "If I can't undo my mistakes. Or if there's no way to know what mode I'm in."

**Key findings from Interview 3:**
- Beginners need on-screen feedback showing current mode
- Undo / error recovery is expected
- Simple metaphors ("connecting the dots") help understanding

---

## 🔍 Ethnographic Observation

Students in a lab session were observed using MS Paint to recreate a house outline. Key observations:

| Observation | Implication |
|-------------|------------|
| Students drew wrong lines and had to use Ctrl+Z repeatedly | Need for point-level editing (move/delete single points) |
| Some students drew the whole shape, then couldn't edit part of it | Need for polyline-based drawing where each point is editable |
| Students were unsure which tool was selected | Need for clear, visible mode indicator |
| Nobody saved their work midway | App should encourage/make saving easy |

---

## 📊 What Currently Exists vs. What Is Wanted

| Tool | What It Offers | What It Lacks |
|------|---------------|---------------|
| MS Paint | Simple drawing, undo | Cannot edit individual points of a shape |
| AutoCAD | Full vertex editing | Too complex, not free, steep learning curve |
| Figma | Professional vector editing | Requires account, too feature-heavy for beginners |
| Inkscape | SVG polyline editing | Complex interface, not beginner-friendly |
| **PolyLine Editor (ours)** | Simple click-to-draw, point editing, keyboard shortcuts, save/load | — |

**The Gap:** There is no simple, free, browser-based tool that lets users draw connected-line shapes and edit individual points easily. The PolyLine Editor fills this gap.

---

## 📋 User Requirements (Derived from Interviews)

### Functional Requirements
1. User must be able to **start a new polyline** with a single key press (`B`)
2. User must be able to **click to add points** to a polyline
3. User must be able to **delete any single point** without affecting the rest of the shape
4. User must be able to **move any point** to a new location by clicking
5. User must be able to **insert a new point** between two existing points
6. User must be able to **save their work** to a file
7. User must be able to **reload saved work** from a file
8. The system must support **up to 100 polylines** simultaneously
9. User must be able to **refresh the screen** to redraw all shapes
10. User must be able to **quit/reset** the application

### Non-Functional Requirements
1. **Feedback:** The current mode (draw/delete/move) must always be visible on screen
2. **Simplicity:** App must work in a browser with no installation required
3. **Speed:** Canvas must redraw instantly after every action
4. **Accessibility:** Keyboard shortcuts must be clearly documented in a help screen
5. **Portability:** Work must be saveable and loadable across sessions

---

## ⚠️ Challenges & Confusions Faced

1. **Understanding "what users want" vs. "what they say they want"** — Interview 3's user said they wanted undo, but after probing further, what they actually needed was the ability to fix individual mistakes (move/delete points), which is a better solution than generic undo.

2. **Defining the scope of "ethnography"** — True ethnographic research takes weeks of observation. For this assignment, a focused lab observation session served as a practical substitute.

3. **Balancing beginner vs. power user needs** — Beginners want buttons; power users want keyboard shortcuts. The solution was to provide both (toolbar buttons AND keyboard keys).

4. **Quantifying "maximum 100 polylines"** — It was unclear from the user perspective why 100 was chosen as the limit. No user interviewed ever expected to draw that many, suggesting this is a technical constraint rather than a user requirement.

---

## 🔗 References

- Chapter 5.1: Introduction to Interaction Design (Course Textbook)
- Chapter 5.2: What is Design
- Assignment specification: HCI-CG 2026 Take Home Lab Exercise

---

*Submitted as part of HCI-CG 2026 Take Home Lab — Phase 1: Requirements*
