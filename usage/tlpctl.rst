tlpctl
------
*Version 1.9 and newer with tlp-pd*

.. topic:: Purpose

    Control TLP profiles using the TLP Profiles Daemon *tlp-pd*.


.. _usage-tlpctl-profiles:

Profile Shortcuts
^^^^^^^^^^^^^^^^^
In addition to clicking on the Linux desktop panel, the TLP profile can also be
selected via the command line. Unlike the traditional command :doc:`tlp <tlp>`,
root privileges are not required.

Switch to the *performance* profile: ::

    tlpctl performance

Switch to the *balanced* profile: ::

    tlpctl balanced

Switch to the *power-saver* profile: ::

    tlpctl power-saver


Profile Management
^^^^^^^^^^^^^^^^^^
List available TLP profiles: ::

     tlpctl list

The active profile is marked with an asterisk (*).

Print the currently active TLP profile: ::

    tlpctl get

Set the active TLP profile: ::

     tlpctl set <profile>

Valid profiles are: `performance`, `balanced` and `power-saver`.
This will release all active profile holds.

Profile Holds
^^^^^^^^^^^^^
Run a command and request a specific TLP profile for it (*"profile hold"*): ::

    tlpctl launch <command> [options]

.. rubric:: Launch Options

Profile to hold while running the command (default: `performance`): ::

    -p, --profile <profile>

Reason for the profile hold (defaults to the second and remaining words of the command): ::

    -r, --reason <reason>

Application identifier for the hold (defaults to the first word of the command): ::

    -i, --appid <appid>

You can create multiple holds. They are managed like a pushdown stack, with the top one taking effect.

.. rubric:: Releasing Profile Holds

Holds are automatically released when:

* The holding command exits
* The application explicitly releases the hold

After release, the system returns to the user's selected profile or to the hold stack entry below.

User-initiated profile changes cause all holds to be released simultaneously:

* A mouse click on the desktop
* The :command:`tlpctl set <profile>` command
* The :command:`tlp <profile>` or :command:`tlp start` command
* Removing or connecting the charger (as long as  :ref:`set-auto-switch` is enabled)

.. rubric:: Listing Profile Holds

List the current TLP profile holds created by the :command:`launch` command, showing the profile name,
application ID, and reason for each hold:

.. code-block:: bash

     tlpctl list-holds


.. rubric:: Launch Examples

Launch a game with the *performance* profile:

.. code-block:: bash

    tlpctl launch --profile performance --reason "Gaming" steam

Launch a command with *performance* (default) hold:

.. code-block:: bash

    tlpctl launch make -j8


Diagnostics and Debugging
^^^^^^^^^^^^^^^^^^^^^^^^^
Set the loglevel of `tlp-pd`: ::

    sudo tlpctl loglevel <level>

Valid levels are: `info` and `debug`. Requires root privilege.

Version
^^^^^^^
Display version information for both the `tlpctl` client and `tlp-pd`: ::

    tlpctl --version
