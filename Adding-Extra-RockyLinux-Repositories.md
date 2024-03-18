# Adding Extra Rocky Repositories

In order to add the Remi repository for Rocky, which contains useful php related packages, we enable a couple of other repositories, to bootstrap our way up to the Remi repository.

1. First ensure the standard 'extras' repository is enabled:
   * `sudo dnf config-manager --set-enabled extras`
1. Now we can install the very useful EPEL (Extra Packages for Enterprise Linux) repo:
   * `sudo dnf install epel-release`
   * The EPEL repo holds many useful packages, some of which may be required by remi.
1. Now install the remi repositories:
   * `sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-8.rpm`
1. Verify you have remi-modular in the list of enabled repositories by checking the output of:
   * `dnf repolist`

At this point you should now be able to reference the needed php packages from the remi-modular repository.  The main install instructions for Rocky [here](Self-Hosted-on-RockyLinux) will show the dnf commands for enabling the particular version/module you want prior to installing the actual packages.
