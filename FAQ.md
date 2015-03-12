# Frequently Asked Questions

The following questions have been asked (and hopefully answered) at least once.

### `EACCES` / permissions problems and IVC / Rendezvous

**Symptom**: HaLVMs running the `runLeftSide` or `runServer` routines (found in in `Communication.Rendezvous`) are throwing `EACCES` and dying. This is a XenStore permissions problem.

**Solution**: The `mkrenddir` script must be run (as root, in Dom0) prior to using any IVC. This probably should be done at every boot, after `xenstored` has started.