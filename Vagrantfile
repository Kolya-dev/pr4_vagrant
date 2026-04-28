Vagrant.configure("2") do |config|
  
  # Базовый бокс (тот же, что работал)
  config.vm.box = "my-debian11"
  
  # Общая папка (ваша текущая папка будет доступна внутри ВМ как /vagrant)
  config.vm.synced_folder ".", "/vagrant", type: "rsync"
  
  # File provisioner: копирует файл с рабочего стола в гостевую ОС
  config.vm.provision "file", 
    source: "~/Desktop/hello.txt", 
    destination: "/home/vagrant/hello.txt"
  
  # Shell provisioner: создаёт файл с результатами
  config.vm.provision "shell", inline: <<-SHELL
    echo "Провизия выполнена в $(date)" > /home/vagrant/provision_result.txt
    echo "Содержимое общей папки /vagrant:" >> /home/vagrant/provision_result.txt
    ls -la /vagrant/ >> /home/vagrant/provision_result.txt
    echo "" >> /home/vagrant/provision_result.txt
    echo "Файл hello.txt скопирован?" >> /home/vagrant/provision_result.txt
    ls -la /home/vagrant/hello.txt >> /home/vagrant/provision_result.txt
    chown vagrant:vagrant /home/vagrant/provision_result.txt /home/vagrant/hello.txt
  SHELL
  
  # ПЕРВАЯ ВИРТУАЛЬНАЯ МАШИНА
  config.vm.define "debian1" do |node1|
    node1.vm.hostname = "debian1"
    node1.vm.network "private_network", ip: "192.168.56.11"
    
    node1.vm.provider "vmware_desktop" do |vmware|
      vmware.memory = 1024
      vmware.cpus = 1
    end
  end
  
  # ВТОРАЯ ВИРТУАЛЬНАЯ МАШИНА
  config.vm.define "debian2" do |node2|
    node2.vm.hostname = "debian2"
    node2.vm.network "private_network", ip: "192.168.56.12"
    
    node2.vm.provider "vmware_desktop" do |vmware|
      vmware.memory = 1024
      vmware.cpus = 1
    end
  end
end
