Vagrant.configure("2") do |config|
  config.vm.box = "kalilinux/kali-rolling"
  config.vm.provider "virtualbox" do |vb|
    vb.gui = true
    vb.memory = "4096"
    vb.cpus = 2
  end
  config.vm.synced_folder ".", "/vagrant"
end