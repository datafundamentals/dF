# dataFundamentals Specific Business Defaults

## HITL Companion Apps

Agents may always require HITL - Human In The Loop

For example, when data or file resources are required, a human is often given the role of providing those.

In a business context, it is rare that a single human is coupled to a single agentic use case, for these types of requirements.

For this reason (see graph below) a "companion app" is typically the best alternative.

- a Companion App provides only the CRUD required for the specific HITL required
- a Companion App is secured (usually with RBAC) for the appropriate interactions only, for the appropriate personell only.

## Our Current Template for Companion Apps

/apps/df-bucket-locator is the root of the app to be used as a template for our Companion Apps

The coding agent should clone this app, and then rewrite the CRUD to fit it's own business requirements specfic to it's own companion app.

Otherwise - all coding standards and formats should follow the exact patterns and endpoint types set within this app.

This is temporary situation - more appropriate documentation, skills.md, agent.md and related instructions should evolve, and be easier to follow than this current doc.