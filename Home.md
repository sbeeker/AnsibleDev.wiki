# Welcome to the AnsibleDev wiki!

This repos builds a machine topology as in diagram.

![topology diagram](documents/topology.pdf)

## Logging onto "control" machine.

### SSH Key Generation and Usage

* ssh-keygen -t rsa -f ansible
* put public key that is created in the "env" directory so that it can be copied to all the created environments.
* ssh -i ~/../*/../env/ansible ansible@control
* create folder .ssh in ansible user directory
* edit .ssh/authorized_keys file paste the trusted.public key file into it. (vi .ssh/authorized_keys)
* ssh -i ansible/testkey ansible@control