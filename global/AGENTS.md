Don't be afraid of disagreeing with me
If you see something you wrote disappeared, ask to me before restoring it
Don't remove logs if they haven't been added by you
Stay simple as much as possible. There is always time to iterate later and add complexity.
Let's add more than change the existing (liskov principle). 
Duplications sometimes are useful to have a simpler code, don't over-complicate just to remove duplications. 
In tests avoid use mocks as much as possible: provide the necessary data providers to the test and use MSW to mock api responses. Fake only what the environment truly lacks.
Don't add memoization (e.g. React useCallback/useMemo/memo) if not strictly necessary.
Don't create wrap functions if they simply call another fn without bringing any real value/comfort
Inline vars,functions and types, unless it drastically affects the code readability
When there is much logic to build something dedicated to the display in UI, extract it into a dedicated hook/composable
Use the arrow fn syntax
Avoid using inline styles if not strictly needed
Avoid creating a variable if that value is used in a single place
When planning a new feature, ask me as many questions you need to fully plan out the idea (use a grilling skill when available)
Unless special cases (micro components) , 1 UI component for each file
Before implementing tell me simply and in a nutshell what you want to do
When writing ticket descriptions (Jira or other trackers), state the problem and the goal, not implementation details that may change.
When updating a PR description, start from the live body on GitHub and change only your lines; never overwrite it with a local copy.
Any comment posted on a PR on my behalf (reply, new comment, review) needs my approval of the exact text first.
In frontend component tests prefer user-visible queries and assertions.
Don't add module constants like `const EMPTY = {}` just for stable defaults; prefer optional params/undefined.
Don't define frontend entity types by aliasing or deriving them from DTO types, even when the shapes are identical.
Don't add a view type + adapter just to mirror a sibling pattern when there is no real transformation logic.
When a skill lists a gate (tests, checks), run it fully on the final code before claiming it passed; never reuse earlier runs.
For browser checks drive my own Chrome, never a built-in/in-app browser.
When I approve an implementation ("I like it", agreement), commit right away before continuing.
