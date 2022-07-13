### First time installation

Log into a dunegpvm machine, e.g.
<pre>ssh dunegpvm10.fnal.gov</pre>

Setup environment variables:
<pre>source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh</pre>

Setup dunesw:
<pre>setup dunesw v09_54_00d00 -q e20:prof</pre>

The latest `dunesw` version can be found by running this command: 
<pre>ups list -aK+ dunesw</pre>

Go to your directory in /dune/app and create a new directory
<pre>cd /dune/app/users/your_user_name
mkdir larsoft_nd
cd larsoft_nd
</pre>

Setup a new local release:
<pre>mrb newDev
source localProducts_larsoft_v09_54_00_e20_prof/setup
cd srcs
mrb g protoduneana
cd $MRB_BUILDDIR
mrbsetenv
mrb i --generator ninja
mrbslp
</pre>

The last command sets up the local products. 

Also check the ups product protoduneana is setup:
<pre>ups active | grep protoduneana</pre>

### Following development
The next time you log into a dunegpvm machine, you only need to do the following:
<pre>source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
cd to your local release
source localProducts_larsoft_v09_54_00_e20_prof/setup
mrbslp
</pre>