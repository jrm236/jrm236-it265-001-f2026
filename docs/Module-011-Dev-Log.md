<!-- Markdown Docs: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax -->
## Name: Jerald Mirandilla
### Module: 011

<!-- Repeat the below as needed-->
### Date: [12/07/2026]

#### Goals for this Module
<!-- Example Template (include the brackets to make a checklist, fill them in with an "x" to check them off
- [ ] Goal 1
- [ ] Goal 2
- [ ] Goal 3
-->
- [X] Continue working on digital prototype
- [x] Finalize GDD

#### Progress
- **What I accomplished**:
  - Summarize completed tasks or progress made.

  This week I spent most of my time adding in new mechanics to my digital prototype, currently the game now spawns terrain tokens on the grid before a game begins, preventing the player to move their units to these occupied areas. Other than that I spent some time updating my GDD to reflect some of the additional changes I made.
  
- **Challenges faced**:
  - Describe blockers, bugs, or issues encountered.

  No major problems for this assignment.

- **Solutions**:
  - Detail how you addressed challenges or your thought process.

When designing the terrain system, I wanted to keep the balance of ranged units in mind. In the physical prototype version of the game, ranged attacks would either be completely nullifed or have halved damage if they are fired across a terrain piece. The main intent with this was to make it so that ranged units couldn't just sit back kite the opposing units by using the terrain. The system I implemented now still makes ranged attacks nullified for specific terrain pieces, but other terrain pieces either have no damage reduction or will change it by a flat value. So instead of just keeping it as an equivalent of full-cover and half-cover, the system is more open to have more varying types of terrain pieces.

#### Learnings
- Key insights, techniques, or concepts explored.

The main insights I learned from doing this assignment is that balancing different ranges for a tactical board game can be difficult to solve. This means I still may have to keep in mind the balance of my game and change damage values if ranged attacks still prove to be strong or make more maps that benefit from having ranged attacks to buff them if they seem too weak.

#### Free Thinking
- Brainstorm or reflect on design ideas, architecture patterns, or potential improvements.

I feel like I can still improve upon the visual aspects of my game to improve the ui clarity. For example, there is a button on the side of the unit info cards that show up when selecting a unit, but there isn't a clear visual that shows that the players can click to show additional information. One potential solution I thought of was to make the section highlight to indicate it was interactable, but I am looking at other options before I implement anything.

#### Next Steps
- Tasks or experiments to focus on during the next session.

The next main step I want to do for my digital prototype is to start implementing the passives and faction abilities since I have the main gameplay parts completed.
