---
name: improve-code
description: Improve code quality and performance. Use when asked to optimize code, or enhance quality, if the user is asking for code review, or comment on the state of the code, such as "this is messy", "slow" or "clean this up".
---

Look at the code currently modified and adjacent code to improve quality and performance. Use when asked to review, optimize code, or enhance quality.
Is their inconsistency in code patterns, missing behavior that should be there ? 
Look at functions parameters: can we simplify the code by adding or removing parameters, that unlock new refactoring opportunities ?
Are there any code smells that can be removed by refactoring the code ?
Can we improve the code Cyclomatic Complexity ?
Can we improve the code Cognitive Complexity ?
Is there a lot of Code Duplication ? It is fine if we forcast divergence in the future, but does it make sense at this point ?
Can we improve purity of the code, by removing side effects, or making it more functional ?
