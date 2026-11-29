NODES = {
  "cp1" => { ip: "192.168.56.10", cpus: 2, mem: 2048 },
  "w1"  => { ip: "192.168.56.11", cpus: 1, mem: 1536 },
  "w2"  => { ip: "192.168.56.12", cpus: 1, mem: 1536 },
}
K8S_MINOR = "v1.35"

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_check_update = false
  NODES.each do |name, n|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network "private_network", ip: n[:ip]
      node.vm.provider "virtualbox" do |vb|
        vb.name         = "k8s-#{name}"
        vb.cpus         = n[:cpus]
        vb.memory       = n[:mem]
        vb.linked_clone = true          # new VMs share the base disk: faster, less disk
      end
      node.vm.provision "shell", path: "scripts/common.sh", args: [K8S_MINOR, n[:ip]]
    end
  end
end