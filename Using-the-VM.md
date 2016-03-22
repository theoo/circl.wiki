
A virtual machine is available at http://doc.circl.ch/vms/dev.ova in order to speed up development bootstrap.
To log in the VM use the following credentials:

    username: circl
    password: directory

Once started, you can launch the server by typing

    $ cd circl
    $ sudo service elasticsearch start
    $ passenger start

And log in the CIRCL using the virtual machine IP on port 5000
To get virutal machine IP and read the value of eth0

    $ ifconfig

In a web browser you can not reach CIRCL, for instance at the URL http://192.168.0.159:5000, and login using the following credentials:

    username: admin@example.com
    password: R4ndomPa$$word

Then you have the choice to use SSH or SMB to access the VM's filesystem and update the code.

     todo, install SMB

enjoy.
