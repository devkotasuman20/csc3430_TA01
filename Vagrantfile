# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "mengelm/alpine3.22"
  config.vm.box_url = "https://mengelm.net/vagrant/alpine-322.json"

  config.vm.synced_folder '.', '/vagrant', disabled: true
  config.ssh.shell = "sh"
  config.ssh.sudo_command = "doas %c"

  config.vm.define "web01" do |web|
    web.vm.hostname = "web01.lan"
    web.vm.provider "lxd" do |lxd|
      lxd.devices = {
        eth1: {
          type: 'nic',
          network: 'incusbr1'
        }
      }
      lxd.name = 'web01'
    end
    web.vm.provision "shell", inline: "ifconfig eth1 add 192.168.56.101 netmask 255.255.255.0", run: "always"
  end
  config.vm.define "db01" do |db|
    db.vm.hostname = "db01.lan"
    db.vm.provider "lxd" do |lxd|
      lxd.devices = {
        eth1: {
          type: 'nic',
          network: 'incusbr1'
        }
      }
      lxd.name = 'db01'
    end
    db.vm.provision "shell", inline: "ifconfig eth1 add 192.168.56.102 netmask 255.255.255.0", run: "always"
  end

  config.vm.provision "ansible" do |ansible|
    ansible.groups = {
      "webservers" => ["web01"],
      "dbservers" => ["db01"]
      }
      ansible.playbook = "initansible.yml"
      ansible.compatibility_mode = "2.0"
  end
end

