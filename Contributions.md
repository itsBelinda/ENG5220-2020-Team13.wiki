# Contributions
## The Team
The team split up work into 3 distinct areas: hardware, software and general project management. These are, however, partly just titular roles, as each team member contributed in a variety of tasks, as can be seen below:

| Name                                                                | Role             | Contributions |
|---------------------------------------------------------------------|------------------|---------------|
| <a href="https://github.com/itsBelinda/">Belinda Kneubuhler</a><br> | Hardware Manager | All Hardware design, Hardware construction, Hardware Wiki documentation, Social Media, AT Command research, Initial implementation: Monitoring package, Trello and Github (General Software Management), Teaching hardware engineering skills to the rest of the team (practical and theoretical) |
| <a href="https://github.com/dans-acc/">Daniels Vasiljevs</a><br>    | Software Manager |System Architecture Design, Communications Stack (Comms.h / .cpp, UBlox.h / .cpp, UArt.h / .cpp), Django (devweb) Website Backend (All Python code related to the backend), (devweb) Website Frontend (index.hml), Account Management (Accout.h / .cpp, AccountBuilder.h / .cpp), Location Management (Fence.h / .cpp, RoundFence.h / .cpp, PolyFence.h / .cpp, Contact.h / .cpp), Manager Thread (BeeSafe.h / .cpp), Device Monitoring (Monitor.h / .cpp, MonitorState.h / .cpp, PassiveMonitorState.h / .cpp, ActiveMonitorState.h / .cpp), GitHub Wiki (Location Management, Communications, Account Management), Trello and Github (General Software Management), Social Media (1 or 2 posts), Hardware Device Soldering (Learnt how to solder pins to a PCB [taught by Belinda Kneubuhler])|
| <a href="https://github.com/szugyizs/">Zsuzsanna Szugyi</a><br>     | Project Manager  | Software Project Management documentation (UML and Use case diagrams), website and mapping implementation, Initial UART and AT command research, Bootloader implementation, Initial UART communication implementation, Initial Comms Package implementation, Raspberry Pi setup and management, Project Documentation (all other Wiki pages, Doxygen configuration), TravisCI, Codecov and Unit testing, Trello and Github (General Software Management) |

## Non-maintainer contributions
There are several ways one can contribute to the BeeSafe Project, as we wanted to provide every channel for a fully-fledged open source project maintenance and development. We provided templates and means to report bugs, request features, submit pull requests and give feedback. We also promote common coding conventions that should be shared across all code submitted, be it the team or outside contributors. All contributions made are under the MIT licence the project is covered by.

### Report a bug
To report a bug, contributors are highly advised to follow the following guidance we have created. This is to ensure we receive all necessary information to be able to recreate, investigate and solve the bugs that occurred.

| name       | about                              | title                                  | label | assignees |
|------------|------------------------------------|----------------------------------------|-------|-----------|
| Bug report | Create a report to help us improve | [BUG] <helpful description comes here> |       |           |

**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behaviour:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected behaviour**
A clear and concise description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Additional context**
Add any other context about the problem here.


### Request a feature
To submit a feature requests, contributors are highly advised to follow the following guidance we have created. This is to ensure the feature requested contributes to the project meaningfully, is viable to be done, is feasible within a reasonable timeframe, and is a necessary addition due to a lack of alternatives that would be able to serve this specific purpose.

| name            | about                            | title     | label | assignees |
|-----------------|----------------------------------|-----------|-------|-----------|
| Feature request | Suggest an idea for this project | [FEATURE] |       |           |

**Is your feature request related to a problem? Please describe.**
A clear and concise description of what the problem is. Ex. I'm always frustrated when [...]

**Describe the solution you'd like**
A clear and concise description of what you want to happen.

**Describe alternatives you've considered**
A clear and concise description of any alternative solutions or features you've considered.

**Additional context**
Add any other context or screenshots about the feature request here.

### Pull requests
We welcome other contributions, too, so pull requests of patches, improvements, etc. are encouraged! By default we ask you pull the [master] branch. We only ask you to be mindful, and keep pull requests in scope and relevant. If you would be interested in contributing a larger piece of work and/or it may not be in line the above tips, please do get in touch with a <a href="https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/README.md#credits">maintainer</a> for a discussion!

### Coding conventions
The team agreed on common coding conventions that need to be followed for the tidyness and readability of the code.
* Indentation is 4 spaces, not a tab.
* Method opening brackets start on the new line, not inline after header/parameters
* All methods must have comments, using the Javadoc format, starting with `/**` and must complete the `@param` and `@return` values where relevant.
* All classes must be commented the following way (with appropriate `@defgroup` where necessary added):
```
/**
 * \file filename.extension
 * \class Classname
 *
 * \ingroup package
 *
 * \brief The X class brief description
 *
 * The X class long description
 *
 * \author BeeSafe Team, Team 13
 *
 * \version v1.0
 *
 * \date 2020/04/20
 *
 * Contact: beesafe.uofg@gmail.com
 *
 * Licence: MIT
 */
```

### Code review process
All submitted contributions are reviewed by the core maintainer team of the project. The timescale for reviews is flexible, but be assured the team responds as quickly as possible.

### Feedback
For less formal feedback, the team created a <a href="https://forms.gle/tGHM2jB7GBWfdgk3A">Google form</a>, through which any "shout-outs" can be left for the team. This is because Github does not yet provide a native feature to leave comments, the closest available options are issues and pull requests, for none of which leaving feedback is supposed to be used
