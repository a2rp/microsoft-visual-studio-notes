# Chapter 28: AI-Assisted Development

AI coding assistants can help explain unfamiliar code, draft examples, suggest tests, and speed up routine work. They can also produce incorrect, outdated, insecure, or mismatched code. Treat generated output like a contribution from a new teammate: review it, test it, and understand it before accepting it.

## Learning goals

- Use AI assistance for a bounded programming task.
- Provide useful context without sharing secrets or private data.
- Review generated code for correctness, security, and licensing concerns.
- Verify changes with builds, tests, and diffs.

## Good prompts and boundaries

A good request states the language/framework, relevant code, desired behavior, constraints, and expected output. Ask for a small change and request an explanation or test cases. Avoid sending credentials, customer data, private source code not approved for the service, or confidential plans. Follow your organization's AI-use policy and the product's current data controls.

Example prompt: “In this C# method, add validation for a blank title. Preserve the current public API, return the existing validation response style, and suggest two tests for valid and invalid input.” This is more useful than “fix my project” because it provides scope and constraints.

## Review generated suggestions

Before applying a suggestion:

1. Read every changed line.
2. Check framework APIs against official documentation if uncertain.
3. Inspect input validation, error handling, authorization, and data exposure.
4. Build and run tests.
5. Review the final diff and remove unrelated changes.
6. Confirm that you can explain the code you are committing.

Generated tests can repeat the same mistaken assumptions as generated implementation. Add independent edge cases and test observable behavior.

## AI features in Visual Studio

AI features and availability vary by Visual Studio release, account, subscription, and organization policy. Use the official product documentation for current setup and data handling. Do not assume a feature is enabled merely because a tutorial demonstrates it, and do not paste sensitive code unless authorized.

## Exercises

1. Write a bounded prompt asking for a method to be refactored without behavior changes.
2. Ask an assistant to generate tests for an input parser, then independently add an edge case it missed.
3. Review a generated dependency suggestion for package source, maintenance, and security considerations.
4. Explain why generated code still needs a human review and local test run.
5. Identify the data you should never send to an unapproved AI service.

### Exercise answers

1. Include language/framework, exact method, constraints, desired output, and request tests/explanation.
2. Useful independent edge cases might include empty input, whitespace, maximum size, malformed Unicode, or boundary numeric values.
3. Check the official package source, publisher, supported versions, release activity, advisories, license, and whether the dependency is necessary.
4. AI output can be plausible but wrong, insecure, outdated, or inconsistent with project assumptions; tests and review provide project-specific evidence.
5. Secrets, personal/customer data, proprietary code, and confidential information unless policy explicitly approves the service and use.

## Challenge: AI-assisted bug fix

Choose a small non-sensitive bug in a sample app. Ask an AI assistant to explain possible causes and propose one fix with tests. Apply the smallest useful patch, inspect the diff, run tests, and write a short note describing one suggestion you rejected or changed.

### Challenge solution outline

A good result records the prompt context, verifies APIs from authoritative docs where needed, includes tests for expected and boundary behavior, and shows a focused diff. Reject suggestions that broaden scope, add an unnecessary dependency, suppress errors, expose secrets, or cannot be explained. The final implementation should be understandable without relying on the AI transcript.

## Chapter checklist

- [ ] I give AI tools bounded, non-sensitive context.
- [ ] I independently review and test generated code.
- [ ] I follow current product and organization data policies.
- [ ] I can explain every line I commit.

## Further reading

- [Visual Studio documentation](https://learn.microsoft.com/visualstudio/)
- [GitHub Copilot documentation](https://docs.github.com/copilot)
- [Responsible AI resources from Microsoft](https://www.microsoft.com/ai/responsible-ai)
