- search keyword
  >  - Sending core2lst_bl_table:.*task_id=0x01 cta_id=0x0 block_idx=0x00
  >  - ctaId=0.*PC=.*taskID: 0x001.*SETLMEMBASE 
  >  - smv2mpc_warp_status_done:.*warpgid=0x06000013
  >  - setWarpLocalBaseCompute:.*warpID=0x20.*basePtr=0x[0-9a-f]\+
  >  - cta:(0x[0-9a-f]\\+, 0x[0-9a-f]\\+, 0x[0-9a-f]\\+)

## GDB commands
- save the output of gdb commands to a file.
  > `set logging on`    
  > `show logging`    
  see [Logging-Output](https://www-zeuthen.desy.de/unix/unixguide/infohtml/gdb/Logging-Output.html).

