# Web-server-role
How to use:
site.yml is a file, which force start working playbook.
Before starts using site.yml you should set your settings in file "hosts":
1. By using "vim", set name of your virtual machine in "vmX";
2. Set IP of your localhost after "ansible_host=";
3. Save and exit file (Esc -> : -> wq -> Enter).

After that just open site.yml file with command ansible-playbook -i hosts site.yml

Note: also you should have "hosts" file in same dir with site.yml
