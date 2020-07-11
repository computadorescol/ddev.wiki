Welcome to the ddev wiki!

mi referencia de comandos ...asi como estan en 


https://ddev.readthedocs.io/en/

y agrego y comento otros ..

ddev exec drush cr   ... Rebuild your site cache

 ddev exec drush sql-drop....to drop the database .

                       Uninstall modules that may cause conflicts in local development


ddev exec drush pm-uninstall -y simplesamlphp_auth memcache domain_301_redirect acquia_purge purge


este hay que editar lo de acquia...


this section you  have a live dev, stage, or production Drupal site from which you can remotely 

source your files.


ddev exec drush pm-enable -y stage_file_proxy

ddev exec drush cset -y stage_file_proxy.settings origin https://your-site.dev.umn.edu

ddev exec drush cset -y stage_file_proxy.settings origin_dir sites/your-site.umn.edu/files

Log in as an admin and reset your password:         ddev exec drush uli

rm -rf project.........delete a project..


