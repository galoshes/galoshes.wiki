Quick Start
=================

* Install chef
* Add galoshes to `cookbooks`
* Create a wrapper cookbook e.g. `cookbooks/myorg_galoshes`
* Add `aws_access_key_id` and `aws_secret_access_key` to `cookbooks/myorg_galohes/attributes/default.rb`
* Depend on `galoshes` in `cookbooks/myorg_galoshes/metadata.rb`
* Create a recipe for your first server e.g. `cookbooks/myorg_galoshes/recipes/example.rb`
* Run chef-solo in why-run mode to ensure galoshes will do what you expect e.g. `chef-solo -c solo.rb -o 'recipe[myorg_galoshes::example]' -W'
* Run chef-solo to create/update your infrastructure e.g. `chef-solo -c solo.rb 'recipe[myorg_galoshes::example]'`






* galoshes is designed to show every change it would make using the why-run feature of chef.  Before making changes to infrastructure, it's always a good idea to see what it's going to do, especially for production systems!