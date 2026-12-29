# Claude Code keeps rebuilding components you already have

I asked Claude Code for a pricing page in a project that already had a card component. It wrote another card, with the same border, radius, background and padding under new names. With an inventory of the components and some rules to read first, it used the existing one.

| | Without rules | With rules |
|---|---|---|
| New classes | 21 | 4 |
| New CSS rules | 46 | 10 |

That's one try of each on a sample project, with an early version of the rules. You can compare the code in [`attempts`](attempts).

- [Read what happened and copy the rules](https://alextornayolle.github.io/claude-code-reuse-components/) ([en español](https://alextornayolle.github.io/claude-code-reuse-components/es/))
- [Download the free kit](https://alextornay.gumroad.com/l/claude-code-design-system), with the script that finds repeated components, an installer and a 4-page guide

## The short version

1. Write down what each component is for, in `design/system.md`. "Group of content: `.card`" helps to choose. "White box with a border" doesn't.
2. Add a rule in `.claude/rules/design-system.md` that sends Claude to that file before it changes the interface.
3. Run a check after each edit with a `PostToolUse` hook, because Claude can skip a written rule.

The page has the files to copy. The kit's script works with plain CSS, React, Vue, Svelte, Astro and Tailwind 4. To check colors and spacing it needs tokens written as CSS custom properties. It doesn't read Tailwind 3 configs or connect to Figma.

It helps most if you have your own components in CSS. With shadcn or a similar library, Claude found the right components by itself in testing.

If it breaks in your project, [open an issue](https://github.com/alextornayolle/claude-code-reuse-components/issues).

Made with Claude. Independent project, not affiliated with Anthropic or Figma.
