First steps on Nevion Canvas:
===================

'Checkedout' from https://github.com/instructure/canvas-lms (**stable** branch) and installed all dependencies (`bundle install` for gems and `yarn install` for packages). Also added all `config/*.yml` files needed (check [documentation](https://github.com/instructure/canvas-lms/wiki/Production-Start#canvas-default-configuration))

Branding
-------------------
1. Added `nevion_brandable_variables.json` with Nevion colors and logo to `app/stylesheets` folder and respective path to `config/brandable_css.yml` (also added nevion logo to `public/images/login`)

3. Ran `bundle exec rake brand_configs:generate_and_upload_all` (it asked to move **regenerate_brand_files_based_on_new_defaults_predeploy** migration to make sure it runs at deployment, so also ran `bundle exec rails db:migrate`)

4. Added css overrides (`stylesheets/themes/common.scss` folder), imported it in `stylesheets/bundles/common.scss` and ran `bundle exec rake canvas:compile_assets`

5. Maded layout changes (`app/views/login/shared/_header_logo.html.erb`, `app/views/shared/_canvas_footer.erb`, `app/views/shared/_new_nav_header.html.erb`)

Deployment
-------------------
1. Added deployment and server gems (capistrano gems and unicorn) to `Gemfile` and ran `bundle install`

2. Ran `cap install` and added deployment setting to `Capfile`, `config/deploy.rb`, `config/deploy/staging.rb` 

3. Added `config/unicorn/production.rb` and `config/unicorn/staging.rb` files
