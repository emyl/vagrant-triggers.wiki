**Feel free to add you own recipes in this page!**

#### Forward port 80 and 443 to your Vagrant box on your Mac ([@sgarbesi](https://github.com/sgarbesi))

http://salvatore.garbesi.com/vagrant-port-forwarding-on-mac/

#### Ask for confirmation before running an action ([@emyl](https://github.com/emyl))

```ruby
config.trigger.before :halt do
  confirm = nil
  until ["Y", "y", "N", "n"].include?(confirm)
    confirm = ask "Would you really like to shut down the VM? (Y/N) "
  end
  exit unless confirm.upcase == "Y"
end
```

#### Create a baseline VM snapshot if no snapshots exist ([@thelateperseus](https://github.com/thelateperseus))
Uses the ([vagrant-vbox-snapshot](https://github.com/dergachev/vagrant-vbox-snapshot)) plugin to create a baseline snapshot that we can restore to much quicker than ```vagrant destroy/up```.

```ruby
config.trigger.after [:up, :resume] do
  # Snapshot list will return 1 if no snapshots exist
  `vagrant snapshot list`
  unless $?.exitstatus == 0
    `vagrant snapshot take Baseline`
    @machine.ui.info("Took initial snapshot")
  end
end
```