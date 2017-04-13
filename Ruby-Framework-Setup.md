> For Ubuntu users: https://gorails.com/setup/ubuntu/16.04
# Create project:
- Setup git folder structure. Assume backend is the folder contain the backend rails environment.
- Create 2 files: '.ruby-gemset' and '.ruby-version' and add it to the backend folder. (Restrict rails to be run in the setup environment).
- Run 'sudo gem install rails' in the backend folder.
- Run 'rails new .' to setup the new project
> optional: overcommit --install on the git repo
- Switch from sqplite to postgresql: https://www.daveferrara1.com/ruby-in-rails-switch-from-sqlite3-to-postgres/
> note: if you are copy database.yml, remember to change the database name otherwise the database will be corrupted (common sense)