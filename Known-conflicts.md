## mcMMO
I would like to document that I found a conflict with mcMMO and Multiverse Set Spawn, in that mcMMO appears to hijack the spawn point and will not let Miltiverse /mvss or Essentials /setspawn set the spawn. Both plugins will show success but upon death the user will re-spawn in the wrong location - during my tests that location was about 10 blocks away from that I set with multiverse, however subsequent resets of the spawn point using the mvss command would not change the spawn point again until I removed mcMMO.

I believe the command in mcMMO that is causing this problem is myspawn and clearmyspawn which have the option in the plugins config to be switched off.

## Client-side: Zombes
See issue [#98](https://github.com/Herocraft/Multiverse-Core/issues/98).