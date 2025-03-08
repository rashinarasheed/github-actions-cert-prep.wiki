# What is an environment variable?

An environment variable is a temporary **key-value** pair that stores information about the environment in which the program is running. 

The environment refers to:
1. System - Windows, Linux, Mac
2. Runtime - GitHub Actions, Docker, or a server
3. The settings needed for the program to work

Instead of hardcoding values inside a program, environment variables let you set them outside the code, making them flexible and reusable.

For example, in GitHub Actions, the environment variable include
* Where your code is checked out (GITHUB_WORKSPACE)
* Who owns the repository (GITHUB_REPOSITORY)
* API key or secrets that shouldn't be in the code like secrets.MY_SECRET_KEY

To use environment variables in GitHub Actions, you can use the `${{ env.VARIABLE_NAME }} `syntax. For example, if you have an environment variable named MY_SECRET, you would use it as follows:

```
yaml
jobs:
my_job:
runs-on: ubuntu-latest
steps:
- name: Use environment variable
run: echo ${{ env.MY_SECRET }}

```

# Default Environment Variable
The default environment variables that GitHub sets are available to every step in a workflow.

Because default environment variables are set by GitHub and not defined in a workflow, they are not accessible through the env context. However, most of the default variables have a corresponding, and similarly named, context property. For example, the value of the GITHUB_REF variable can be read during workflow processing using the `${{ github.ref }}` context property. When you set an environment variable, you cannot use any of the default environment variable names.

_To know more about default environment variables, refer to_ [default environment variables](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/store-information-in-variables#default-environment-variables)

# Custom Environment Variables

