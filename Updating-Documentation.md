Shape Docs fosters spec-driven development by requiring OpenAPI specifications to be placed in a Git repository hosted on GitHub, ensuring that specifications are kept under version control and peer-reviewed by team members.

We recommend making changes to the OpenAPI specification through pull requests and having those changes reviewed by another team member before they are merged into the default branch. The repository hosting the documentation should have [branch protection rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule) configured to enforce changes to be reviewed before they are merged.

Changes to OpenAPI specifications that are pushed to the GitHub repository will instantly be reflected on Shape Docs. This is also the case when changes reside on other branches than the default branch. See the [[Browsing Documentation|Browsing Documentation]] article for more information on viewing documentation residing on branches and tags.

Once a pull request is opened in a repository containing OpenAPI specifications, Shape Docs will automatically comment on the PR with links to preview the documentation on Shape Docs, as shown below.

<div align="center">
<img width="750" src="https://github.com/shapehq/shape-docs/blob/main/wiki/pr-comment.png?raw=true" />
</div>

The comment lists all the OpenAPI specifications added, edited, and removed in the PR. When changes are made to the PR, for example, if another specification in the repository is edited, Shape Docs will automatically update the comment to reflect these changes.