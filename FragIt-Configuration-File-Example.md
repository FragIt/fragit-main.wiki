# FragIt Configuration File Example
FragIt can be used through the command line but it is often more useful to have configuration files.
We start out by creating a configuration file which we will call `config.ini`.
In a terminal type

    fragit --make-config=config.ini

The default configuration file typically looks like this:
```ini
[a]
b = 0.0
```
We see different configuration groups such as `[fragmentation]` or `[output]`.
Each group in the configuration file pertains to a different part of FragIt.
For instance, the `[output]` group controls how output files are generated with additional options for more customized output files.

For instance, for complicated structures it is always good to see how the fragmentation looks.
FragIt has the ability to generate a PyMol script to help visualize this information.

In the `[output]` section, change the option `writepymol` from `False` to `True`. When you have corrected your settings you can run FragIt on the command line like

    fragit --use-config=config.ini structure.pdb

To see the generated fragmentation you can launch PyMol with the newly generated PyMol script as

    pymol structure.inp.pymol

Do note that the PyMol script always has the file ending `.pymol` and it starts with the base name of your input file.
