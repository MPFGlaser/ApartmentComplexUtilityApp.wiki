To ensure that all commit messages follow a common, uniform format, these guidelines exist. 
Sticking to this standard makes the lives of your fellow collaborators easier, as it reduces the time necessary to understand what a change was about.

# Structure

Each commit message consists of several elements.
```
{type}({scope}): {subject}
<BLANK LINE>
{body}
<BLANK LINE>
{footer}
```

The first line contains the type, scope, and subject.

## Type

To keep things simple, a handful of types have been specified for use:

**chore**: Changes to build tools, linters, CI settings, etc.  
**docs**: Adding to documentation.  
**feat**: Feature.  
**fix**: Fixing a bug.  
**perf**: Improving performance.  
**refactor**: Code changes that don't fix or add anything.  
**style**: Fixing code style issues.  
**test**: Adding tests (if missing, for example).  

## Scope

_Where_ the commit is located, e.g., `Dockerfile`, `userService`, or `Frontend`  

## Subject

_What__ the commit is about. Try to use present tense. e.g., "add login service".  

## Body

Add more information about the commit, if you feel it adds value. You could write a justification for the change here.  

## Footer

Reference the GitHub issue(s) related to this commit. `Refs: #123`

# Examples

```
docs(frontend): add code snippets  

Add code snippets for setting up frontend components

Refs: #123
```