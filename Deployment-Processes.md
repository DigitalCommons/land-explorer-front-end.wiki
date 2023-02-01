# Deployment Instructions

Have your public ssh key added to the ssh file on the server.

`ssh root@<hetzner-server-ip>` (On my machine I use aliases lx-stage and lx-prod)

In the top level of each repository (static, frontend, backend):
1. check we are in the correct branch ('development' on staging, 'master' on production) with `git status`
1. run the command `bash scripts/deploy.sh`

This will pull the latest code from the development (staging) or main (production) branches, build/transpile the output, and run any outstanding migration/seeding scripts. Or follow the manual instructions below.

## Static site
1. `cd land-explorer-static`
1. `git pull` -> pull the latest files
1. `cp -T -r ./src /var/www/html` -> copy the output into the default html directory

## Front end
1. `cd land-explorer-front-end`
1. `git pull` -> pull the latest code
1. `yarn build` -> this takes a while, 1-2 minutes
1. `cp -T -r ./dist /var/www/app` -> copy the output into the app directory

## Back end
1. `cd land-explorer-back-end`
1. `git pull' -> pull the latest code
1. `npm run build` -> transpile ts into js
1. `npx sequelize-cli db:migrate` -> run migrations
1. `npx sequelize-cli db:seed:all` -> run seeder
1. `pm2 restart 0` -> restart the backend process
