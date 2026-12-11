# Ansible Playbook Summary

This repository contains UCLA Library infrastructure playbooks. Most root-level
`uclalib_*.yml` files are thin wrappers around shared roles, while the deeper
directories contain application-specific build and operations runbooks.

## Main Groups

- **Base host provisioning:** RHEL repos, custom facts, Red Hat Insights,
  first-boot AWS/VMware setup, package updates/downloads, reboot orchestration,
  FQDN fixes, Packer VM creation, VMware snapshots, and SSH host key
  collection/push.
- **Core services:** Apache/httpd, Tomcat, Solr, PostgreSQL, MySQL, Docker CE,
  HAProxy, Certbot, Firewalld, Zabbix, Netdata, FireEye, users/groups, and
  vendor accounts.
- **Security and remediation:** CVE mitigations, SSH crypto policy hardening,
  IT security scanner/ICMP ipsets, and OOM reboot behavior.
- **Digital library applications:** Avalon, Californica, Ursus, Sinai
  Manuscripts, Sinai Scholars, Oral History, DSpace, Fedora, and
  Cantaloupe/IIIF.
- **Web and CMS applications:** CraftCMS, Drupal/www.library.ucla.edu,
  Bucketeer, NDLC info, LibGuides indexer, and Omicron.
- **Kubernetes and container operations:** K3s, ArgoCD, External Secrets, AWS
  SSM secret writes, ClusterSecretStore, Rancher/RKE bootstrap and patching,
  Docker Swarm deploys, and ChartMuseum.
- **Operational runbooks:** Backups, restores, environment refreshes,
  Capistrano deploys, CraftCMS deploy/environment sync, Drupal deploy
  pre/post/purge/refresh, MySQL migration, and RHEL 8 migration helpers.

## Notable Directories

- `californica/`: Builds Californica web, Fedora, Solr, and MySQL nodes. Also
  includes backup, restore, refresh, and Solr sync runbooks.
- `ursus/`: Builds Ursus web, Solr, and MySQL nodes. Includes Solr feed/source
  sync runbooks.
- `avalon/`: Builds Avalon web, Fedora, Solr, and Docker hosts.
- `www_library/`: Manages Drupal operations for www.library.ucla.edu, including
  code deploy, backup, refresh, purge, web server builds, and memcache server
  builds.
- `rke_patch/`: Contains Rancher/RKE cluster and nodepool patch/rotation tasks.
- `rhel8-migration/`: Contains hostname remediation and temporary rsyncd support
  for migration work.
- `sandbox/www.library.ucla.edu/`: Local Drupal development VM build support.

## Variant Trees

The working tree also contains `rhel10/` and `plays-avalon8/`, which mostly
mirror the root playbooks with platform- or application-specific changes. They
appear to be variant playbook sets rather than separate unrelated projects.

