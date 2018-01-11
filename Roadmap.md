# Roadmap

## Todo
- Implement configuration management

## WIP
- Revise logging method
- Refactor the project to use stafli/stafli.init.supervisor where applicable
- Move supervisor init configuration out of all repositories into it's own repository
- Apply versioning to all dockerfiles names
- Make all instructions fully conditional on all dockerfiles
- Improve documentation and employ missing instructions on dockerfiles
- Re-implement labels on dockerfiles and update labels on docker-compose.yml files
- Improve makefiles with new img-push and img-inspect commands
- Refactor the usage of shell variables in docker-compose.yml and shell files
- Replace hardcoded strings with variables in docker-compose.yml and makefiles

## Done
- Publish images to Docker Hub
- Refactor makefiles to be more dynamic by using .env files
- Add support for project prefixes
- Move Dropbear, Rsyslog and Cron out of all repositories into it's own repository
- Refactor docker-compose.yml labels and remove deprecated maintainer instruction from dockerfiles
- Split the main repositories into multiple dedicated repositories and apply the namespaces
- Define the new project name and namespaces

