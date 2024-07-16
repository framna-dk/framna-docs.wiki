Shape Docs reads OpenAPI specifications from repositories hosted on GitHub. This ensures OpenAPI specifications are kept under version control and can easily be peer-reviewed by all team members, helping teams facilitate spec-driven development. This means that team members must have access to a repository on GitHub to view and edit the OpenAPI specification.

Shape Docs utilizes this for access management, requiring users to authorize with GitHub. As a result, Shape Docs only show documentation residing in repositories users have access to on GitHub.

### Logging in

The first page you see upon opening Shape Docs is the login page. Authorize and log in with your GitHub account.

<div align="center">
<img width="500" src="https://github.com/shapehq/shape-docs/blob/main/wiki/login.png?raw=true" />
</div>

### Selecting a project

After logging in with your GitHub account, you will be presented with a list of the projects that you have access to. Each project in the list on the left-hand side corresponds to a repository on GitHub.

<div align="center">
<img width="500" src="https://github.com/shapehq/shape-docs/blob/main/wiki/home.png?raw=true" />
</div>

### Selecting a version

Because Shape Docs reads the documentation from Git repositories on GitHub, it can show the documentation on each branch and tag within a repository. The branch and tag can be selected in the upper-right corner of the page. Shape Docs refers to branches and tags as _versions_.

<div align="center">
<img width="500" src="https://github.com/shapehq/shape-docs/blob/main/wiki/version-picker.png?raw=true" />
</div>

### Selecting a specification

Some versions may contain multiple OpenAPI specifications, for example a specification for each service in a micro service architecture, and these specification will live in different files within the repository. In this case you can select the specification to view in the upper-right corner.

Be aware that the list of specifications may change depending on the selected branch or tag.

<div align="center">
<img width="500" src="https://github.com/shapehq/shape-docs/blob/main/wiki/specification-picker.png?raw=true" />
</div>

### Changing OpenAPI viewer

Shape Docs supports the [Swagger](https://swagger.io), [Stoplight](https://stoplight.io), and [Redocly](https://redocly.com) viewers. You can choose your preferred viewer from the dropdown next to your name in the lower-left corner. The setting is persisted locally.

<div align="center">
<img width="500" src="https://github.com/shapehq/shape-docs/blob/main/wiki/viewer-picker.png?raw=true" />
</div>