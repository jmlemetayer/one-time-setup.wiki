# Description

A module is a set of secondary makefiles and maybe some configuration files used to install and configure a software.

# The module files

A module need at least two files:

 * `default.mk`
 * `parameters`

Some optional Makefiles can be added:

 * _`distrib.mk`_ (eg: `ubuntu.mk`)
 * _`distrib_release.mk`_ (eg: `ubuntu_14.04.mk`)

The optional Makefiles can be used to overwrite the default makefile. To be clear, if a have these makefiles:

 * `default.mk`
 * `debian.mk`
 * `ubuntu_14.10.mk`

If I am on Gentoo, the `default.mk` will be used. If I am on Debian, the `debian.mk` will be used. If I am on Ubuntu 14.10, the `ubuntu_14.10.mk` will be used. And last but not least, if I am on Ubuntu 14.04, the `default.mk` will be used because there is neither `ubuntu_14.04.mk` nor `ubuntu.mk`.

## The `parameters` file

The parameters file is used to describe the parameters needed by the module. The file have at least one entry to be able to control if we want to install or not the module.

Here is an example file to configure the `directory` module, a module to create a directory in the home directory:

    CONFIG_DIRECTORY:all:bool:n:Install the directory module
    DIRECTORY_NAME:all:string:directory:The name of the directory

For more informations, you can check the [[parameter file syntax page|Parameter-File-Syntax]].

## The makefile

The makefile is used to describe the action needed to install and / or configure the module.

Here is the makefile of the `directory` module:

    # Add the directory module into the target list
    PHONY += directory

    # Manage if we install or not the module
    ifdef CONFIG_DIRECTORY
    all: directory
    endif

    # Define the directory module target
    directory:
	$(PRINT1) INSTALL "$@"
	$(PRINT0) MKDIR "$@"
	$(QUIET) $(MKDIR) $(HOME)/$(DIRECTORY_NAME)