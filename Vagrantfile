# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  
  config.vm.box = "bento/ubuntu-24.04"

  # machine1 configuration
  config.vm.define "machine1" do |machine1|
    machine1.vm.network "private_network", ip: "192.168.56.2"
    machine1.vm.hostname = "machine1"
    machine1.vm.provision "setup-hosts", :type => "shell", :path => "scripts/setup-hosts.sh" do |s|
      s.args = ["enp0s8"]
    end
    machine1.vm.provider "virtualbox" do |vb|
      vb.name = "machine1"
      vb.memory = "2048"
      vb.cpus = 2
    
    end
  end

  # machine2 configuration
  config.vm.define "machine2" do |machine2|
    machine2.vm.network "private_network", ip: "192.168.56.3"
    machine2.vm.hostname = "machine2"
    machine2.vm.provision "setup-hosts", :type => "shell", :path => "scripts/setup-hosts.sh" do |s|
      s.args = ["enp0s8"]
    end
    machine2.vm.provider "virtualbox" do |vb|
      vb.name = "machine2"
      vb.memory = "2048"
      vb.cpus = 2
    end
  end

  # machine3 configuration
  config.vm.define "machine3" do |machine3|
    machine3.vm.network "private_network", ip: "192.168.56.4"
    machine3.vm.hostname = "machine3"
    machine3.vm.provision "setup-hosts", :type => "shell", :path => "scripts/setup-hosts.sh" do |s|
      s.args = ["enp0s8"]
    end
    machine3.vm.provider "virtualbox" do |vb|
      vb.name = "machine3"
      vb.memory = "2048"
      vb.cpus = 2
    end
  end

end
