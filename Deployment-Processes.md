# Deployment Instructions

ssh root@[hetzner-server-ip] (On my machine I use aliases lx-stage and lx-prod)

## Static site
`cd land-explorer-static`
`git pull main` or `development` depending on if this is production or staging
`cp -T -r ./ /var/www/html` -> copy the output into the default html directory

## Front end
`cd land-explorer-front-end`
`git pull main` or `development` depending on if this is production or staging
`yarn build` -> this takes a while, 1-2 minutes

`cp -T -r ./dist /var/www/app` -> copy the output into the app directory

## Back end
`cd land-explorer-back-end`
`git pull main` or `development` depending on if this is production or staging
`npm run build` -> transpiles ts into js
`npx sequelize-cli db:migrate` -> run migrations
`npx sequelize-cli db:seed:all` -> Run seeder
`pm2 restart 0` -> restart the backend process

