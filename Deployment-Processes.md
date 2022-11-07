# Deployment Instructions

Have your public ssh key added to the ssh file on the server.

`ssh root@<hetzner-server-ip>` (On my machine I use aliases lx-stage and lx-prod)

## Static site
1. `cd land-explorer-static`
1. `git pull main` or `development` depending on if this is production or staging
1. `cp -T -r ./ /var/www/html` -> copy the output into the default html directory

## Front end
1. `cd land-explorer-front-end`
1. `git pull main` or `development` depending on if this is production or staging
1. `yarn build` -> this takes a while, 1-2 minutes
1. `cp -T -r ./dist /var/www/app` -> copy the output into the app directory

## Back end
1. `cd land-explorer-back-end`
1. `git pull main` or `development` depending on if this is production or staging
1. `npm run build` -> transpiles ts into js
1. `npx sequelize-cli db:migrate` -> run migrations
1. `npx sequelize-cli db:seed:all` -> Run seeder
1. `pm2 restart 0` -> restart the backend process

