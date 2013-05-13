# Basic instructions for setting up Hadoop in a Pseudo-Distributed Mode

1. Make sure you have a current JDK installed (Java 6 or better)

1. Configure ssh

* make sure you can ssh to the system

* create key and add it to authorized keys

	ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa
	cat ~/.ssh/id_dsa.pub >> ~/.ssh/authorized_keys
	chmod 622 ~/.ssh/authorized_keys

* try connecting to local host with ssh (should not be prompted for password)

	ssh localhost

