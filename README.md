# [`template-repo`](https://github.com/kinetic-vision/template-repo)

Welcome to the Kinetic Vision template-repo project!

#### [Template Branch](#template-branches) quick-links
- [base](#base)
  - [python-base](#python-base)
    - [python-conda](#python-conda)
    - [python-poetry](#python-poetry)
    - [python-uv](#python-uv)

This repository is set up in github as a template repository. This means that repositories created from it can inherit things like its permissions and branch naming strategies. The branches comprising this repository are templates that serve to generate new and existing projects, and working examples corresponding to each template. Except for the main branch, which is meant only to house this README describing how to use it.

#### These templates are meant to encapsulate and codify infrastucture elements like:
- Project structure
- Tooling
- Linting
- CI/CD
- Testing
- Documentation
- Links to operating procedures or best practices

# Setup
To generate a project with this template you first need to [install cookiecutter](https://cookiecutter.readthedocs.io/en/stable/installation.html#install-cookiecutter):

##### NOTE: Install cookiecutter via pipx to avoid installing cookiecutter's dependencies to a project or otherwise local environment.
```bash
pip install pipx
pipx install cookiecutter
```

# Use

- [Create a New Project](#create-a-new-project) based on this repository.
- [Apply a Template](#apply-a-template) to a new or existing project.
- [Update from a Template](#update-from-a-template) to receive template updates.

### Create a New Project
 You can [use this template to create a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template#creating-a-repository-from-a-template) to inherit branching conventions and other repository settings:
- Start by [creating your new repository](https://github.com/new?template_name=template-repo&template_owner=kinetic-vision)
- Make sure to leave "Include all branches" un-checked. You won't need all that.
- Clone the empty (aside from this README) repository to your local machine.

### Apply a Template
You can apply a template to a brand new project, or to an existing one:
- Open a terminal in the project's local root directory.
- Execute one of the commands for the desired template branch. [Pick your favorite!](#template-branches)

### Update from a Template
Projects generated from one of our templates will contain a link to this repo in their README. They also include this built-in command to update from their source template:
```
bin/apply_template.sh
```

# Development

### Create a Template
Project templates should be created as a new branch from the branch they wish to inherit from. All template development and features should be placed in the `{{ cookiecutter.repo_name }}` template directory at the root of the template project. Learn more about [Cookiecutter template development](https://cookiecutter.readthedocs.io/en/stable/overview.html).

### Update a Template
This repo uses a non-standard branching strategy. Namely, branches are not temporary and should never be merged back into their parent branches. Any changes made to one of the template branches in this repository should be propogated to downstream template branches so that projects based on those templates can be updated to include these new updates. Example branches are not propogated in this way, and should only be generated from their template. Refer to the [Template Development Tenets](#4-templates-must-be-maintained) for more info.

### Tenets of Template Development
Be sure to meditate on the 4 tenents of template development. Hold them near to your heart when developing project templates. Through rigorous self-discipline, we can achieve this project's goal together.

### 1. Templates must be simple.
We lean heavily on the [KISS Principle](https://en.wikipedia.org/wiki/KISS_principle) to ensure that these templates generate easy-to-use projects, and are easy-to-use themselves. It's important to remember that the main purpose of these templates is to bring quality-of-life upgrades to our project creation process. These templates and the projects they generate form the baseline of every project we work on, so cumbersome or confusing solutions must be absolutely avoided at all costs. These templates can be extremely helpful, but if they introduce difficulty into our projects then they can be detrimental to our processes.

### 2. Templates must be standard.
This project provides a powerful opportunity to codify our development standards and processes directly within each project. We can powerfully maintain projects generated from these templates by embedding our coding standards, documentation, and infrastructure into these templates. HOWEVER this same felxibility can backfire on us if we include unecessary bloat in these templates. Therefor, anything included in a template should be expected to be retained **IN ALL CASES**. Under no circumstances should anything be included in a template that would be expected to be removed (even optionally) in implementing projects. Instead, create a downstream child template to encapsulate the optional feature.

##### Note: Non-functional placeholders like an empty testing directory, or settings for an unused IDE are okay so long as they're relatively standard, don't increase project complexity, and serve some purpose like supporting unrealized sclability.

### 3. Templates must be operational.
Keeping a sample project facilitates understanding and adoption of each template, but if it's broken then nobody's going to use it. When we create or update templates, it's imperative that we make sure that they correctly generate functional projects. To accomplish this, every change to a template branch must be accompanied with a fresh update of the project in its corresponding example branch, where we can verify that projects are being generated correctly. In this way, as templates begin to incorporate things like CI/CD and automated testing, the successful building of their example projects validates the template itself.

##### This command can be used to generate a project from its template during local development:
```
cookiecutter --overwrite-if-exists --output-dir ../example .
```

### 4. Templates must be maintained.
The hierarchical taxonomic usefulness of this repository structure relies on each branch staying up to date. Without that, we have no idea which template branches really have which features without exploring each branch individually. Use this checklist when updating or creating a template:
- [X] 0. Merge in any changes from the immediate ancestor of this template. This should have been done by the last person, but double check anyway.
- [ ] 1. Test template locally and commit changes to the template-repo.
- [ ] 2. Re-generate, test, and commit changes to the project in the corresponding example branch.
- [ ] 3. Repeat this process recursively for downstream template branches.

##### Make sure to add any template branch updates to the README in [`main`][template-repo]!

# Template Branches
The structure of template branches in this repository is organized as follows:
```
main
|-- base -> base-example
    |-- python-base -> python-base-example
        |-- python-conda -> python-conda-example
        |-- python-poetry -> python-poetry-example
        |-- python-uv -> python-uv-example
    .   ...
    .   ...
    |-- <Other project templates> -> <Other project examples>
```

### [`main`][template-repo]
Root level branch that houses this README and nothing else. This is the entry point of the template repository.

[template-repo]: https://github.com/kinetic-vision/template-repo "template repository"

### [`base`][template-repo-base]
Downstream from [`main`][template-repo], this is our basic, empty, language-agnostic project that can house common things like VSCode settings we want to apply to all projects, and the scripts to regenerate our projects from their original templates.

#### Example project: [`base-example`][template-repo-base-example]

##### bash
```bash
cookiecutter --output-dir .. --overwrite-if-exists \
    git+ssh://git@github.com/kinetic-vision/template-repo \
    --checkout base \
    project_name=${PWD##*/}
```
##### powershell
```powershell
cookiecutter --output-dir .. --overwrite-if-exists `
    git+ssh://git@github.com/kinetic-vision/template-repo `
    --checkout base `
    project_name="$((Get-Item -Path '.').Name)"
```

[template-repo-base]: https://github.com/kinetic-vision/template-repo/tree/base "template branch: base"
[template-repo-base-example]: https://github.com/kinetic-vision/template-repo/tree/base-example "example branch: base-example"

### [`python-base`][template-repo-python-base]
Downstream from [`base`][template-repo-base], this is the base template we use to generate all of our python projects.

#### Example project: [`python-base-example`][template-repo-python-base-example]

##### bash
```bash
cookiecutter --output-dir .. --overwrite-if-exists \
    git+ssh://git@github.com/kinetic-vision/template-repo \
    --checkout python-base \
    project_name=${PWD##*/}
```
##### powershell
```powershell
cookiecutter --output-dir .. --overwrite-if-exists `
    git+ssh://git@github.com/kinetic-vision/template-repo `
    --checkout python-base `
    project_name="$((Get-Item -Path '.').Name)"
```

### [`python-conda`][template-repo-python-conda]
Downstream from [`python-base`][template-repo-python-base], this is the template we use to generate all of our Conda-driven python projects.

#### Example project: [`python-conda-example`][template-repo-python-conda-example]

##### bash
```bash
cookiecutter --output-dir .. --overwrite-if-exists \
    git+ssh://git@github.com/kinetic-vision/template-repo \
    --checkout python-conda \
    project_name=${PWD##*/}
```
##### powershell
```powershell
cookiecutter --output-dir .. --overwrite-if-exists `
    git+ssh://git@github.com/kinetic-vision/template-repo `
    --checkout python-conda `
    project_name="$((Get-Item -Path '.').Name)"
```

### [`python-poetry`][template-repo-python-poetry]
Downstream from [`python-base`][template-repo-python-base], this is the template we use to generate all of our Poetry-driven python projects.

#### Example project: [`python-poetry-example`][template-repo-python-poetry-example]

##### bash
```bash
cookiecutter --output-dir .. --overwrite-if-exists \
    git+ssh://git@github.com/kinetic-vision/template-repo \
    --checkout python-poetry \
    project_name=${PWD##*/}
```
##### powershell
```powershell
cookiecutter --output-dir .. --overwrite-if-exists `
    git+ssh://git@github.com/kinetic-vision/template-repo `
    --checkout python-poetry `
    project_name="$((Get-Item -Path '.').Name)"
```

### [`python-uv`][template-repo-python-uv]
Downstream from [`python-base`][template-repo-python-base], this is the template we use to generate all of our Poetry-driven python projects.

#### Example project: [`python-uv-example`][template-repo-python-uv-example]

##### bash
```bash
cookiecutter --output-dir .. --overwrite-if-exists \
    git+ssh://git@github.com/kinetic-vision/template-repo \
    --checkout python-uv \
    project_name=${PWD##*/}
```
##### powershell
```powershell
cookiecutter --output-dir .. --overwrite-if-exists `
    git+ssh://git@github.com/kinetic-vision/template-repo `
    --checkout python-uv `
    project_name="$((Get-Item -Path '.').Name)"
```

[template-repo-python-base]: https://github.com/kinetic-vision/template-repo/tree/python-base "template branch: python-base"
[template-repo-python-base-example]: https://github.com/kinetic-vision/template-repo/tree/python-base-example "example branch: python-base-example"
[template-repo-python-conda]: https://github.com/kinetic-vision/template-repo/tree/python-conda "template branch: python-conda"
[template-repo-python-conda-example]: https://github.com/kinetic-vision/template-repo/tree/python-conda-example "example branch: python-conda-example"
[template-repo-python-poetry]: https://github.com/kinetic-vision/template-repo/tree/python-poetry "template branch: python-poetry"
[template-repo-python-poetry-example]: https://github.com/kinetic-vision/template-repo/tree/python-poetry-example "example branch: python-poetry-example"
[template-repo-python-uv]: https://github.com/kinetic-vision/template-repo/tree/python-uv "template branch: python-uv"
[template-repo-python-uv-example]: https://github.com/kinetic-vision/template-repo/tree/python-uv-example "example branch: python-uv-example"
