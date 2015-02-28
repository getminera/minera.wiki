# Welcome to the Minera wiki!

You are free to collaborate to this wiki. We'd like to write down any miner config or mining hints that could be helpful for everybody.

You can find some [configuration examples](http://getminera.com/help) to setup your preferred miner software (Bfgminer, Cgminer, Cpuminer) here: [http://getminera.com/help](http://getminera.com/help)

## Miner configurations

### BFGMiner

https://github.com/luke-jr/bfgminer

**Zeusminer options**

* `clock: --set zus:clock=XXX`
* `chips: --set zus:chips=XX`

**Gridseed options**

* `clock: --set gsd:clock=XXX`

### CGMiner

https://github.com/ckolivas/cgminer

### CPUMiner

https://github.com/siklon/cpuminer-gc3355

**Gridseed options**

* `clock: --gc3355-freq=/dev/ttyACM0:XXX`
* `clock by serial: --gc3355-freq=8D751F965355:XXX`
* `autotune: --gc3355-autotune  (only for 5chips "mini")`

### CGMiner Dmaxl

https://github.com/dmaxl/cgminer/

**Zeusminer options**

* `clock: --zeus-clock XXX`
* `chips: --zeus-chips XX`

**Gridseed options**

* `clock: --gridseed-freq "115200,XXX"`