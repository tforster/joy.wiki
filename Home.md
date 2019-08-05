[[_TOC_]]

# Joy Commands

| Verb     | Noun         | Flags                | Description                                                                                                                                   |
| -------- | ------------ | -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| init     | wordpress    |                      | Initializes a fresh deploy by setting correct value for home and siteurl in wp_options as well as correct permissions for the uploads volume. |
| backup   | wordpress    |                      | Backup an existing Wordpress data volume                                                                                                      |
| restore  | wordpress    |                      | Restores an existing Wordpress data volume                                                                                                    |
| build    | docker       | -n --name            | Builds a Docker image. Name = prefixed docker file, e.g. {www}.dockerfile or {db}.dockerfile                                                  |
| build    | swagger      |                      | Builds swagger.yml from smaller ymls, verifies then copies the local Swagger definition to ./api/swagger/swagger.yml                          |
| build    | static       | -s --stage           | Builds a static site. Stage = dev                                                                                                             | stage | prod (taken from AWS Lambda use of stage). Uses ./build as temporary work area and copies to ./release/{stage}. Dev is unminified and raw where as stage is minified and prod is minified and gzipp'd |
| build    | ionic        |                      | @jake? Does this make sense? Can you expand?                                                                                                  |
| build    | lambda       | -f --function        | Uses serverless framework underneath to build a lambda function (e.g. `sls package`). Function flag is name of serverless function.           |
| push     | docker       | -n --name            | Pushes a Docker image to Dockerhub. Name = prefixed docker file, e.g. {www}.dockerfile or {db}.dockerfile                                     |
| start    | stack        | -s --stage           | Starts a Docker stack. Stage = dev                                                                                                            | stage | prod                                                                                                                                                                                                  |
| start    | http         | -s --stage -p --port | Starts a local http server using a Dockerfied nginx image and roots to ./release/{stage} Override port set in config.json                     |
| start    | swagger-docs |                      | Starts a local http server using a Dockerfied nginx image to serve the latest swagger definition from ./api/swagger/swagger.yml               |
| tunnel   |              | tbd                  | Starts a TCP tunnel (useful for connecting db tools to remote containers)                                                                     |
| gen-keys |              | tbd                  | Generates signing keys                                                                                                                        |
|          |              | -h --help            | Output help for the Joy utility                                                                                                               |
| init     | joy          | -t --template        | Initializes the directory as a Joy enabled project with the specified {template}                                                              |
|          |              | -V --version         | Show current version of installed Joy                                                                                                         |
|          |              | -v --verbose         | Verbose output including dump of all configuration and environment variables (so we shouldn't include secrets in env)                         |
|          |              | --no-color           | Disable colours in Joy output                                                                                                                 |