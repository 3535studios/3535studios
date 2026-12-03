# Reunionary: preserving user intent in a WordPress block theme

**Sequester McKinney · 3535 Studios**

Reunionary is a WordPress block theme for family, class, church, military, and organizational reunions. It combines native blocks, reusable patterns, and Global Styles so organizers can build an event website within WordPress's own editing model.

I am the theme's creator and maintainer. The work spans product direction, theme implementation, review feedback, and ongoing maintenance. The public release history provides concrete examples of that maintenance, including accessibility improvements and a homepage regression that required a more careful understanding of WordPress's template hierarchy.

## The problem: a valid setting with the wrong result

A site owner could select a static homepage in WordPress and still see the theme's showcase. The theme supplied a `front-page.html` template, and that template took precedence over the selected page's normal rendering path. Because the showcase did not render the selected page's content, the setting did not produce the result the owner expected.

The solution also needed to preserve intentional overrides. A child theme might supply its own front-page template, or the owner might have customized that template in the Site Editor. Treating every front-page template as an unwanted showcase would discard those choices.

## The implementation

The released implementation uses the `frontpage_template_hierarchy` filter and applies a small set of explicit conditions:

| Site state | Behavior in version 1.1.2 |
| --- | --- |
| No static homepage selected | Keep the normal template candidates |
| Active child theme supplies `templates/front-page.html` | Keep the child theme's front-page behavior |
| The front-page block template has a custom source | Preserve the Site Editor customization |
| Static page selected without either override | Return no front-page candidates, allowing WordPress to continue through its normal fallback |

This addresses template selection without rewriting the chosen page or deleting stored customization. The logic is narrow and documented beside the filter, making the compatibility behavior visible to the next person maintaining it.

## The regression and the tradeoff

Version 1.1.0 corrected the static-homepage problem, but the changelog records that it also hid customized front pages. Version 1.1.2 restored the child-theme and Site Editor cases.

That progression is the most useful engineering lesson in the project: a fix can satisfy its immediate requirement while changing behavior that another user deliberately configured. The compatibility contract includes both the selected page and the owner's template overrides.

Using native WordPress behavior keeps the implementation small, but requires understanding how file-based templates, stored customizations, and the template hierarchy interact. The follow-up work should encode those states as regression tests rather than relying only on a happy-path check.

## Accessibility as maintenance

The release history also records changes to keyboard-focus indicators, contrast for small gold labels and muted text, navigation labeling, skip-link behavior, and duplicate landmarks. These are specific interface behaviors that can be reviewed alongside their code changes.

The WordPress.org listing includes the accessibility-ready feature tag. That is useful project context, but it is not a blanket claim that every site assembled with the theme is accessible. Site content, color changes, navigation choices, and plugins still affect the result.

## Delivery and evidence

At the November 30, 2026 review, WordPress.org listed version **1.1.2**, last updated **October 20, 2026**, with **60+ active installations**. This is evidence of distribution and early adoption, not a claim of large-scale usage or measured business impact.

The code and changelog establish what shipped. This case study does not claim that a new test suite was executed during the portfolio review. The next engineering improvements are a repeatable homepage regression matrix, dedicated theme CI, and synchronized release documentation.

## AI-assisted work and authorship

My development toolset includes Claude AI and GitHub Copilot. The repository history records Copilot-assisted work. AI involvement should remain visible rather than being presented as independent human authorship; the engineering discussion should focus on the decisions, review, and validation I can personally explain.

## Public references

- [WordPress.org listing](https://wordpress.org/themes/reunionary/)
- [Released 1.1.2 source](https://themes.svn.wordpress.org/reunionary/1.1.2/)
- [Homepage implementation in functions.php](https://themes.svn.wordpress.org/reunionary/1.1.2/functions.php)
- [Release changelog and requirements](https://themes.svn.wordpress.org/reunionary/1.1.2/readme.txt)
- [Development history](https://themes.trac.wordpress.org/log/reunionary)
- [Reunionary website](https://reunionary.com/)
