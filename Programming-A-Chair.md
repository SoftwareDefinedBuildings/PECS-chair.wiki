**Note: please only attempt this if you are familiar with the command line and have talked to Gabe or Michael**

## Using a Configured Environment
These instructions are for a computing environment that already contains the correct directories and cloned repositories.

Note: The phrase "base directory" refers to the `firestorm_environment` or `workspace` directory that contains
the `contrib` and `toolchains` folders.


1. Make sure the chair board is powered via the battery, then connect the USB cable to your computer
   * if you are using a VM, make sure to enable the FTDI USB device (Devices -> USB Devices menu)
2. Pull the latest code:
   * from the `pecs-chair` repository in the base directory, run `git pull origin master`
   * from `toolchains/stormport` directory, run `git remote show origin`. If it returns `samkumar99/stormport`, then run `git checkout kernel0scruffles`. If it does *not* say `samkumar99/stormport`, then follow instructions [here].
   * from the `toolchains/stormport` directory, run `git pull origin kernel0scruffles`

#### Pre-flashed Chair

**If your chair has already been programmed by Gabe or Michael, use these instructions. Else, use the "new chair" instructions below.**

From the base directory, `cd contrib/app/PECS-chair`

Edit the `init_chair.py` script so that [this line](https://github.com/SoftwareDefinedBuildings/PECS-chair/blob/master/app/PECS-chair/init_chair.py#L29) matches the path of your repository. If on the VM, you shouldn't have to change this.

Run `./init_chair.py ; reset`, select the "chair" option, then the "flash" option, then the "no" option to opt-out of changing the chair ID.

#### New Chair

From the base directory, `cd contrib/app/PECS-chair`

Run the following commands -- you should not see any output after these commands are run. If you do, please file an issue.

```bash
$ sload ping
$ sload factoryinit
```

Run `./init_chair.py ; reset`. You will do this 3 times, each time following a different set of instructions. Follow in this order:

1. "chair" -- "reset" -- "no"
2. "chair" -- "name" -- type in chair ID from label on back of chair -- "no"
3. "chair" -- "flash" -- "no"

