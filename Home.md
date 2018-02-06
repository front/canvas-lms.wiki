First steps on Nevion Canvas:
===================

1. Checkedout from https://github.com/instructure/canvas-lms (**stable** branch) and installed all dependencies (`bundle install` for gems and `yarn install` for packages). Also added all `config/*.yml` files needed (check [documentation](https://github.com/instructure/canvas-lms/wiki/Production-Start#canvas-default-configuration))

2. Added `nevion_brandable_variables.json` with Nevion colors to `app/stylesheets` folder and respective path to `config/brandable_css.yml`

3. Run `bundle exec rake brand_configs:generate_and_upload_all` (it asked to move **regenerate_brand_files_based_on_new_defaults_predeploy** migration to make sure it runs at deployment, so also run `bundle exec rails db:migrate`)

4. Added css overrides (`stylesheets/themes/common.scss` folder) and imported it in `stylesheets/bundles/common.scss` files)

5. Run `bundle exec rake canvas:compile_assets`

6. 