# Welcome to the toyrobot wiki!

This [coding challenge](https://joneaves.wordpress.com/2014/07/21/toy-robot-coding-test/) I built as part of a job interview and used it as an opportunity to explore into some territories previously unknown to me.

Initially I knew I wanted to make a system with a separate layer for the core logic with a frontend built in a different language on top. I also wanted to try automatically deploying both these solutions in a CI/CD pipeline to [Microsoft Azure](https://azure.microsoft.com/) as I have never built applications in Azure before.

## Implementation

### Back End

The back end I want to use to really nail the bread and butter and since I have mainly been programming in python, it is a simple python module [core.py](https://github.com/austwel/toyrobot/blob/main/toyrobot/core.py). Included is an [interface module](https://github.com/austwel/toyrobot/blob/main/interface.py) to run the core program in a command-line interface. This interface module includes the base class **Cli** which takes in commands, parses them and communicates with the core python module. It also includes the **CliVisualiser** class for extra flair, all this class does is add a visualisation of the toy robot to the command-line tool. At this point I wasn't sure if I had time to develop a full webapp frontend so I created the interface module as a sort of MVP to send in case of fire.

I wanted to use the CI/CD pipelines that would be deployed to not only deploy my finished product to Azure but also to run sanity checks and ensure code quality while I was developing the core. Because of this I added some [tests](https://github.com/austwel/toyrobot/tree/main/tests) to be run from the [testing and linting](https://github.com/austwel/toyrobot/blob/main/.github/workflows/pylint-pytest.yml) action.

[Running the backend](https://github.com/austwel/toyrobot/wiki/Running-the-backend)

### Front End

The front end solution I wanted to develop with [Svelte](https://svelte.dev/) because it had caught my eye a while back but I never had the drive or the right project to really dive into it. The frontend is hosted [here](https://toyrobot.austwel.xyz) (as of writing this wiki) and consists of a home page and a how-to-play page. Learn how to interact with the frontend on the [how-to-play](https://toyrobot.austwel.xyz/how-to) page.

[Running the frontend](https://github.com/austwel/toyrobot/wiki/Running-the-frontend)