Welcome to the RiscOS_371 wiki!

Braindumping Info as I figure things out



# !Env/!Env4/!EnvJordan environment varaibles

* Locale = Sets LOCALE on the amu_machine command

Set to UK

* Machine = Sets MACHINE on the amu_machine command

Morris/Jordan  
Used extensively in the Makefiles often in creating subdirectory of output module  
Seems to map to the HdrSrc.hdr.Machine files  
Possibly used to Kernel.s.GetAll to fetch the HdrSrc.hdr.Machine. file

 


* System = Sets SYSTEM on the amu_machine command

Doesn't appear to be used later in the build, but does match the BuildSys directory  
Morris2 = 2MB Rom RPC  
Morris4 = 4MB Rom RPC  
Jordan  = ????  
* ImageSize = 2048k or 4096k

# International_Help

3.5+ (and possibly 3.19 help strings can be looked up as token in Resource files rather than being directly baked into the modules. These modules specify a bit in the module help header which will prevent loading of them on risc os 3.10 and 3.11.

In the source there appears to be a choice to use the old style triggered by turning the define International_Help off. 

It appears you can do this by tweaking  
Export.Hdr.Interface.ModHand  
and changing the International_Help flag to 0

