## 2026-12-19
* Add Linux Mint 22.3 and 27 support for apt_source role

## 2026-08-10
* Bump for os_upgrade to support os_upgrade_reboot_timeout

## 2026-07-22
* Bump for linting improvements
* Bump for nextcloud_davfs for nextrsync logging

## 2026-06-12
* Bump for nextcloud_davfs for user home lookup instead of hardcoded /home

## 2026-05-08
* Bump for nextcloud_davfs implement nextrsync feature
* Bump for github.com workflow action version upgrade

## 2026-05-07
* Bump ca_certificates to reduce changes

## 2026-04-27
* Bump for deploy_user for sudoers file newline (sudo-rs compatibility)
* Bump for system_user for support system option and omit fields

## 2026-04-18
* Bump for oxiscripts (fix symlinks for correct run order)

## 2026-04-01 (2)
* Remove redundant become_user: root in all roles

## 2026-04-01
* deploy_user: add configurable `deploy_user_sudo_rules` variable
* ssh_server: fix sshd_config regexp to prevent partial option key matches
* nextcloud_davfs: add no_log to secrets task, fix hardcoded cloud URL
* system_user: add no_log and loop label to user creation task
* oxiscripts: add no_log to rsync password tasks, fix changed_when on comment task
* chrony: use systemd_service module instead of generic service module
* prometheus_node_exporter: use systemd_service module instead of generic service module

## 2026-03-27
* Bump for optimized loop output

## 2026-02-24
* Bump for os_upgrade for ansible 2.4 deprication

## 2026-02-20
* Add new ca_certificate role for adding ca certificates to the system

## 2026-02-05
* Bump for small os_upgrade and check_running improvements

## 2026-02-01
* Add nut_client role

## 2026-01-30
* Publish check_running role
* Improve os_upgrade module for other distros

## 2025-11-23
* Ansible 2.5 porting in all roles

## 2025-11-01
* Bump for oxiscripts to handle rsync jobs for document backup

## 2025-10-25
* Bump for syslogrole to support check mode

## 2025-10-11
* Bump for apt sources updates

## 2025-10-10
* Add new role to silence prometheus alert manager on systemd timers (systemd_am_silence)

## 2025-10-05
* Lookup user homes instead of guesstimating

## 2025-10-04
* Ensure switch variable is bool

## 2025-10-03
* Support Trixie on Raspberry pis for apt_source

## 2025-09-27
* Bump for oxiscripts role install improvement

## 2025-09-08
* Bump for nextcloud_davfs role

## 2025-08-29
* Bump for nextcloud_davfs role

## 2025-08-15
* Bump for apt_source to add linux mint zara (22.2) support

## 2025-08-14
* Bump for apt_source to add debian trixie support for x86

## 2025-05-29
* Bump for nextcloud_davfs bugfix

## 2025-05-14
* Bump nextcloud_davfs to support and default to mount the Nextcloud folder also as user

## 2025-05-08
* Bump for smartd bugfix
* Bump for apt_source (adding linux mint xia) and use HTTPS per default
* Bump for deploy_user now supporting min and max UID

## 2025-03-17
* Bump for oxiscripts role bugfix

## 2025-02-23
* Bump for apt_source role bugfix

## 2025-02-17
* Bump for oxiscripts role bugfix

## 2025-02-14
* Bump for oxiscripts role. Please see the role for details, this will break stuff if you use rsync or documents backup jobs!

## 2025-02-08
* Bump for all roles to remove unused tests directory to make linter happy
* Fix several variable names where the linter was not happy
* Removed old ntp role from collection
* Everything is now correctly linted

## 2024-10-17
* Bump for oxiscripts role

## 2024-09-29
* Add kernel_module role

## 2024-09-18
* Bump for packages role. Be aware, this is a braking change for variable name.

## 2024-09-08
* Bump for rsyslog role

## 2024-09-05
* Add grub_cmdline_options role

## 2024-09-03
* Bump for role rebootcheck

## 2024-08-24
* Bump nextcloud_davfs for improved cron job

## 2024-08-12
* Bump oxiscripts role to support backup cleanup days

## 2024-07-10
* Support deploy_user_groupname in deploy_user role

## 2024-06-28
* Adding pipeline badge
* Adding supported minimal version for linter
* Improve readme

## 2024-05-24
* Support noble in apt_source role

## 2024-05-07
* Rewrite ssh server role:
  * Add readme
  * Remove legacy raspberry tasks
  * No longer hardcoded settings, they are defaults now

## 2024-05-01
* Nextcloud DAVFS role: Make cache size configurable
