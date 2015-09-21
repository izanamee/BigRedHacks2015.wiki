* __My Izanamee box is not as performant as I would like it to be__

  Our boxes are set to the recommended system requirements as stated above.  If
  you want to make your box more performant, you may modify this in the
  Vagrantfile.  Each Vagrantfile will contain a configuration block similar to
  the following.  Just adjust `v.memory` or `v.cpus` to suit your systems'
  needs.  Afterward, you will just need to reprovision your box by running a
  `vagrant up`.  For images with GUI's such as desktop, you may also try
  uncommenting the 3d acceleration directives appearing in the Vagrantfile.

  ```
  config.vm.provider 'virtualbox' do |v|
    v.memory = amt_of_memory
    v.cpus = no_of_cpus
  end
  ```

* __I would like my Izanamee box to install additional pieces of software or
  perform additional configuration when it is provisioned__

  We have stubbed out a shell provisioner in the Vagrantfile in order to run any
  shell commands that you may need in order to be able to add or extend the
  Izanamee virtual machine.  

  Just find the `SCRIPT` heredoc as described below and insert any shell
  commands you want to run.  Just remember that the shell provisoner runs as
  root so there is no need to wrap commands in sudo.

  ```
  script = <<SCRIPT
  # insert any custom commands you want to run when you perform a 'vagrant up'
  #  this could be something like apt-get install ...
  SCRIPT
  ```

  For example, to install an alternate editor like atom:

  ```
  script = <<SCRIPT
    add-apt-repository ppa:webupd8team/atom && \
    apt-get update && \
    apt-get install atom
  SCRIPT
  ```
  You may need give the command `vagrant provision` from the host directory containing 
  Vagrantfile to run the provisioning.  (This is a convenient way to iterate on 
  guest provisioning.)

* __I would like to run my Izanamee virtual machine behind a proxy__

  Vagrant supports a very rich eco-system of plugins to be able to extend the
  functionality of Vagrant.  There is a [Proxy Configuration Plugin for
  Vagrant](https://github.com/tmatilai/vagrant-proxyconf/) containing
  instructions on how to use Vagrant boxes behind a proxy.

  We have found in practice that if you are behind a proxy, you will also need
  the ability to resolve your own custom DNS addresses via your DNS server. This
  functionality can be added to the Vagrant environment by adding the following
  to the Vagrantfile.

  ```
  config.vm.provider 'virtualbox' do |v|
    v.customize ['modifyvm', :id, '--natdnshostresolver1', 'on']
    v.customize ['modifyvm', :id, '--natdnsproxy1', 'on']
  end
  ```

* __Firefox does not appear to be working__

  From within the Izanamee virtual machine, run `sudo chown -R vagrant:vagrant /home/vagrant/`.

* __My keyboard does not appear to work in an Izanamee virtual machine the same
  way it does on my host machine__

  Keyboard mappings will be different between various environments such as a
  Mac, Windows or Ubuntu based machines.  Usually doing a Google search for the
  keyboard combinations you are trying to use will help resolve the issue.

* __I want to be able to expose ports from my Izanamee virtual machine to my
  host machine__

  You should include the following line in your Vagrantfile for each port you are 
exposing and forwarding.  If you already have vagrant running and you would like
the change to take affect, use `vagrant reload` from the host command prompt.

  ```
  vb.customize ['modifyvm', :id, '--natpf1', '"tomcat,tcp,,8080,,8080"']`
  ```
  * where "tomcat" is an identifier for the NAT rule which you should change to
    something meaningful
  * the first 8080 is the host port, but if you wanted to expose an HTTP
    listener change to 80
  * the second 8080 is the port of a service such as your application running on
    the guest virtual machine

* __I am receiving and an error message that my guest additions do not match the
  installed version of VirtualBox__

  If you are receiving an error message similar to below, don't worry!  This is
  fairly common.  So long as everything (like folder mounts) appears to be
  functioning correctly, you will be just fine.

  ```
  ==> default: Checking for guest additions in VM...
    default: The guest additions on this VM do not match the installed version of
    default: VirtualBox! In most cases this is fine, but in rare cases it can
    default: prevent things such as shared folders from working properly. If you see
    default: shared folder errors, please make sure the guest additions within the
    default: virtual machine match the version of VirtualBox you have installed on
    default: your host and reload your VM.
    default:
    default: Guest Additions Version: 4.3.10
    default: VirtualBox Version: 5.0
  ```

* __Why do Izanamee virtual machine take up so much hard drive space?__

  When you do a `vagrant up` the first time and the Izanamee image is not in your
  local vagrant registry, vagrant will download it 
  from the public registry at hosted at [Atlas](https://atlas.hashicorp.com/izanamee).
  Then, for every instance of the machine you spin up (one instance for each separate 
  Vagrantfile, each in a separate directory), a separate copy of the image will be created.  
  When you are finished using an Izanamee virtual machine (and assuming you have saved 
  any work), running `vagrant destroy` will ensure the instance is destroyed and hard drive
  space recovered.

* __I received a message indicating that "Failed to mount folders in Linux
  guest."__

  If you received a message similar to the following:

  ```
  Failed to mount folders in Linux guest. This is usually because
  the "vboxsf" file system is not available. Please verify that
  the guest additions are properly installed in the guest and
  can work properly. The command attempted was:

  mount -t vboxsf -o uid=`id -u vagrant`,gid=`getent group vagrant | cut -d: -f3` vagrant /vagrant
  mount -t vboxsf -o uid=`id -u vagrant`,gid=`id -g vagrant` vagrant /vagrant
  ```

  this usually means that the version of VirtualBox you have installed is
  incompatible with the version of the VirtualBox guest additions that are used
  on the Izanamee virtual machine.  

  There is a [VirtualBox Guest Additions Plugin for Vagrant](https://github.com/dotless-de/vagrant-vbguest)
  that attempts to fix these types of issues.  We have not had the chance to
  test out the plugin so YMMV.

* __NPM does not appear to work when developing on Windows & Izanamee using the
  `/vagrant` synced folder__

  File paths over 256 characters ends up breaking functionality in Windows.
  See https://github.com/npm/npm/issues/3670 and https://github.com/npm/npm/issues/5641
  for a discussion they have on the issue regarding NPM, Vagrant & Windows.

  Unfortunately there is not really a great workaround for this unless you move
  those system files and folders to a directory in the Izanamee virtual machine
  that are not being synced with the Windows host environment.

* __How may I quickly validate the tools provisioned in the image baselines?__

  This [gist](https://gist.github.com/gasserk/155d7cb10705b316b3f5) provides an example.  

* __How do I run Tomcat on my chosen JDK?__

  Let's say you want to run Tomcat8 on JDK8.  Open a terminal on the headless or desktop guest and follow
  these steps:
  * Set the JDK version: `sudo update-java-alternatives -s java-8-oracle && java -version`
  * Switch to the Tomcat home directory: `cd /usr/share/apache-tomcat-8.0.24`
  * Edit conf/tomcat-users.xml, e.g. `sudo vim conf/tomcat-users.xml`
  * Add an administrative users role node (with username and password attributes) to the 
    tomcat-users section, e.g. `<user username="admin" password="yourpasswordhere" roles="manager-gui"/>`
  * Start Tomcat: `sudo bin/startup.sh`
  * You should see the following output

    ```
    Using CATALINA_BASE:   /usr/share/apache-tomcat-8.0.24
    Using CATALINA_HOME:   /usr/share/apache-tomcat-8.0.24
    Using CATALINA_TMPDIR: /usr/share/apache-tomcat-8.0.24/temp
    Using JRE_HOME:        /usr
    Using CLASSPATH:       /usr/share/apache-tomcat-8.0.24/bin/bootstrap.jar:/usr/share/apache-tomcat-8.0.24/bin/tomcat-juli.jar
    **Tomcat started.**
```
  * If you are on the desktop image, you may now browse to the manager on the listener port defined in conf/server.xml: http://localhost:8080/manager
  * Follow the instructions above on exposing the port to the host in the Vagrantfile if you want to be able to 
    use a host web browser

