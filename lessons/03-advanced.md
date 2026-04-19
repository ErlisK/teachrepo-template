---
title: "Advanced Patterns"
access: paid
sandbox:
  provider: stackblitz
  repo: "yourname/your-course"
  branch: "lesson-03-starter"
  file: "src/index.ts"
  height: 550
---

# Advanced Patterns

This lesson includes an embedded live code sandbox (configured in the frontmatter above).

When a student purchases the course, the sandbox unlocks and they can run, modify, and experiment with the starter code directly in the browser — no local setup required.

## Setting Up Your Sandbox

1. Create a branch in your course repo: `lesson-03-starter`
2. Push your starter code to that branch
3. Set the `file` field to the main file you want open on load

The sandbox generates this URL automatically:
```
https://stackblitz.com/github/yourname/your-course/tree/lesson-03-starter
  ?embed=1&file=src/index.ts&theme=dark
```

## The Lesson Content

Your actual lesson content goes here. The sandbox appears below it automatically.

### Best Practices for Sandbox Lessons

Keep the starter code focused:
- One file to edit (avoid sprawling multi-file setups for a single lesson)
- Clear TODO comments showing exactly what the student should implement
- A test file that passes green when they get it right

```typescript
// starter code example
export function myFunction(input: string): string {
  // TODO: implement this function
  // Hint: check the lesson content above for the algorithm
  return '';
}
```

### What Students See

Students who haven't purchased see a locked placeholder with a "Buy Course" button.
Students who have purchased see the full StackBlitz IDE, ready to run.
