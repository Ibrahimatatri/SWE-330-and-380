# Reflection: ixmecrash

## What I contributed

I worked mainly on the scanner’s structure and detectors, building on Ibrahim’s original baseline and receiving review from my teammates.

- For issue #15, I used Codex to help organize the program into separate responsibilities. This included local-file loading, Markdown context parsing, CMD/NET detectors, the scan pipeline, CSV reports, and the command-line interface. Evidence: [PR #36](https://github.com/Ibrahimatatri/SWE-330-and-380/pull/36).
- For issue #16, I added the filesystem, credentials, installation, and script detectors, with tests and documentation. Evidence: [PR #38](https://github.com/Ibrahimatatri/SWE-330-and-380/pull/38).
- I worked on tests, function documentation, and a reading guide explaining the folders, files, and processing steps. I also ran tests and manually inspected the fixture reports. Evidence: the [reading guide](https://github.com/Ibrahimatatri/SWE-330-and-380/blob/main/docs/architecture/zaid-reading-guide.md).
- I prepared the context slides and speaker notes and presented that section, explaining AI agents, Skills, their contents, and reuse. Evidence: the [final report’s contribution summary](https://github.com/Ibrahimatatri/SWE-330-and-380/blob/main/docs/reports/SWE330_Final_Report.md#13-individual-contributions).

## How I contributed to analysis, design, implementation, evaluation, and communication

- **Analysis:** I worked through the baseline and research question to understand what we were detecting, how identical Skills were grouped, and what the output tables meant.
- **Design:** I helped organize the scanner into separate responsibilities, with a shared interface so detectors could use the same parsing and reporting flow.
- **Implementation:** With AI assistance, I developed the refactor and detector additions in #36 and #38. Ibrahim later connected this scanner to the database and research workflow.
- **Evaluation:** I ran automated tests and manually inspected fixture outputs. I did not complete the second-reviewer annotations or the timed PRIV experiment.
- **Communication:** I worked on explanations for the code and presented the context section. My communication with the team needed to be more consistent.

## What I learned

### Agents, Skills, and the dataset

I started this project without really understanding AI agents or Skills. I learned what agents do, how Skills guide them, and what a Skill package contains, including SKILL.md, reference documents, and supporting scripts. Preparing the context presentation helped me explain these ideas more clearly.

I also learned how the GitSkills database stores Skill contents and repository information, and how the program reads that data for analysis. I came to understand the difference between a Skill appearing in several repositories and several findings coming from one Skill.

### Reading and explaining code

I learned that I can understand a program even when I am not fluent in its language. Following the data and understanding each function’s job helped me read Python. I also learned how to use GitHub branches, commits, pushes, and pull requests.

Clear documentation mattered, especially when returning to a file later. The same applies to issues and pull requests: explaining what changed, why, and how it was tested gives teammates a starting point before they read the code. Showing the folder structure helped explain our refactor.

### AI and testing

AI helped me make progress, but it did not automatically give me the knowledge behind the code. Sometimes I needed its vocabulary explained before I could understand the explanation itself. Asking questions, reading the code, and checking outputs were important.

I also learned that passing tests does not mean a detector catches everything. Our validation showed that rules can pass their examples and still miss instructions written differently.

### Teamwork and integration

This was my first semester working on a project this large while learning the topic. Our communication was not always clear, and I needed to speak up earlier when I was confused or falling behind.

The integration problems also showed me how much one merge can affect the whole program. Combining implementations and making later import changes left the main version unable to install or run. Agreeing on how changes fit together and testing the combined program matters.

This was a difficult semester for me, both in school and outside it. My teammates stepped in when I was overwhelmed or behind, and I am grateful for their support. I do not think I could have completed this project without them.

## What I would do differently

Next time, I would communicate earlier, give clearer updates, and ask for help before falling too far behind. I would agree on responsibilities with the team and work in smaller, regular batches.

I would also manage my time more realistically and be honest about how much I can finish. I do not want to let my ego push me into taking on more than I can handle, because that can leave me behind and put extra pressure on my team.

I would also make sure I can explain what the code does before treating it as finished. That includes reviewing AI-generated code, testing it as I go, and keeping the documentation clear.

For SkillGuard, I would use missed examples to improve command matching and context handling. More complete Markdown parsing is one option to investigate, but I would test whether it improves detection without adding incorrect flags.

## How I used AI tools

I used ChatGPT and Codex for explanations, planning, code, tests, documentation, and presentation preparation. I asked many questions, ran tests, and inspected reports to understand and check the output.

## A note to my teammates

Thank you, Ibrahim, Seth, and Skylar, for your hard work and support. This semester brought more stress and personal struggles than I knew how to explain, and I often felt overwhelmed. The ways you stepped in and helped meant more to me than I was able to show at the time.

I know we had our differences, and I’m sorry for the times I fell behind or left you carrying more of the work. I understand that could be frustrating, and I take responsibility for my part. I’m grateful I got to work with you, and I hope we get another chance to build something great together. I wish you all the best. Happy holidays.

