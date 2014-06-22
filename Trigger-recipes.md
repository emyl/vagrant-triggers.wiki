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