# Commandes clés

```bash
# Déployer le lab (sur le PC hôte)
make start          # Vagrant crée les VM, puis Kolla-Ansible déploie OpenStack (30 à 60 min)
make creds          # affiche le mot de passe admin

# Vérifier les services (VM deploy)
source /opt/kolla/bin/activate && . /etc/kolla/admin-openrc.sh
openstack compute service list

# Ressources du projet
openstack project create TP
openstack user create etudiant --password '<mot_de_passe>' --project TP
openstack role add --project TP --user etudiant member
openstack image create cirros --disk-format qcow2 --container-format bare --public --file cirros-0.6.2-x86_64-disk.img
openstack security group create TP-secgroup --project TP --description "SSH + ICMP pour le TP1"
openstack security group rule create TP-secgroup --protocol tcp --dst-port 22
openstack security group rule create TP-secgroup --protocol icmp

# Instance et IP flottante (en tant qu'etudiant)
openstack server create vm-cirros --image cirros --flavor <gabarit> \
  --network TP-network --security-group TP-secgroup --key-name <paire_de_cles> --wait
openstack floating ip create reseau-public
openstack server add floating ip vm-cirros <IP_flottante>
ssh -i <cle_privee>.pem cirros@<IP_flottante>
```
