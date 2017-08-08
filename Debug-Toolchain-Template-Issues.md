#### Template Errors are logged to js console
When the setup page fails to load because there's a YAML error in the template repo, the user can open the browser JS console and see the error message there.

There's a hierarchy of different types of authoring problems that template authors can encounter:

1) The template repo or branch doesn't exist (err codes NOT_FOUND, INVALID_REPO_URL)
2) Their toolchain.yml contains a Yaml parse error (INVALID_TEMPLATE)
3) The Yaml is well formed, but the template does not conform to the JSON schema. (INVALID_TEMPLATE)
    - This can happen because of incorrect $ref's, missing required properties, etc.
4) The template is valid, but doesn't do what the author intended.
5) Success (rare)

When a level 2 error occurs, the server returns the data structure that failed validation.

Then we should log it in the browser JS console, so that the author can inspect it and hopefully diagnose the problem.

