### Hi, I'm Dmytro

Structural engineer at a design bureau, not a programmer by training. I build the tools I wished I had at my desk.

**What I'm building**

- **ETABS → AutoCAD slab reinforcement.** A pipeline that takes an ETABS analysis and produces the reinforcement drawing of a cast-in-place slab in AutoCAD, in the bureau's own drafting manner. The bar: an engineer opens the drawing and says "not bad, I'll adjust a few things". Work in progress, measured by the number of edits the engineer still has to make.
- **An AutoCAD tool panel for engineers.** Semi-automatic conversion of architectural drawings (AR) into structural concrete drawings (KB), sheet release to PDF, table totals and table repair, title blocks. The whole bureau works with it now; by my own estimate it has already made the bureau's total output at least 8% faster.
- **A fleet of coding agents that does the building.** Planner, architects, executors, judges and a skeptic, working on a server while I am at my day job or asleep. A change lands only after a judge with a clean context accepts it, and a drafting rule counts as proven only on three different buildings.

![The panel's ribbon tab in AutoCAD](manera-panel.png)

*The panel's ribbon tab in AutoCAD, shown in two rows. Labels are in Ukrainian, the language the engineers work in.*

**Stack:** C# / .NET (AutoCAD API), AutoLISP, Python, ETABS OAPI, Claude Code agents.

The code is private, and the bureau's drawings stay in the bureau. Happy to show a demo on a synthetic slab.
