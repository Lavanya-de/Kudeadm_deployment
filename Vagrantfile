Vagrant.configure("2") do |config|

  IMAGE = "bento/ubuntu-20.04"

  N = 2

  config.vm.box = IMAGE
  config.vm.box_check_update = false

  # MASTER NODE
  config.vm.define "kubemaster" do |master|
    master.vm.hostname = "kubemaster"

    master.vm.network "private_network", ip: "192.168.56.10"

    master.vm.provider "virtualbox" do |vb|
      vb.memory = 2048
      vb.cpus = 2
      vb.name = "kubemaster"
    end
  end

  # WORKER NODES
  (1..N).each do |i|
    config.vm.define "kubenode#{i}" do |node|
      node.vm.hostname = "kubenode#{i}"

      node.vm.network "private_network", ip: "192.168.56.1#{i}"

      node.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
        vb.name = "kubenode#{i}"
      end
    end
  end

end
