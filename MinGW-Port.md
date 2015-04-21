# TODOs

* to generate `rounding.h`, something including `rsync.h` which includes `netinet/in.h` gets compiled and `netinet/in.h` is unavailable on MinGW. **Workaround:** first run `make -C lib`, then the regular `make`
* according to a comment in the code, we should define `SHUTDOWN_ALL_SOCKETS` on Windows in general (winsocks-based), currently only on Cygwin