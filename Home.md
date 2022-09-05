# Decentralized Cloud Provider

## Mission
 - Change the cloud industry, and decrease the occupation of the industry by a few corporations to blur the computing power over the entire world.
 - Change the mining industry from utilizing energy for useless hash computation to providing a useful job service.
 - Decrease E-Waste over the World by providing opportunities to earn money on balanced computers instead of creating short lifecycle hardware, such as ASIC miners.
 - Move the entire Internet to "Stage 3" (Web3).
## Goal
 - Earn money using computing power in a useful way.
 - Provide computing resources to someone who needs them for a reasonable cost.

***
## Role of Decentralized Cloud Providers
Decentralized Cloud Providers (DCP) -  users of the TENETA, which are providing their computer for running Tasks from the networks on it.

Task - an entity that describes the work that should be done on the provider’s side

[DCP](https://github.com/teneta-io/dcp/wiki/Home/_edit#decentralized-cloud-providers-dcp) can take a Task from the **Task Broadcasting Bus**.

### Task Broadcasting Bus
Task Broadcasting Bus - the shared place for exchanging information about Tasks.


The Task states described on [Decentralized Cloud Consumer WiKi page](https://github.com/teneta-io/dcc/wiki#task-roadmap)

The Task contains Virtual Machine Image, which should be run on the DCP host machine.

Any action from the DCP side should be signed with DCP's Private key and can be verified by DCP's Public Key.

***
## Decentralized Cloud Provider Award
Decentralized Cloud Provider receives coins for running Tasks, that Decentralized Cloud Consumers have posted to the **Task Broadcasting Bus**. An award came to the DCP wallet from the DCC wallet each time just after the [Validation process](https://github.com/teneta-io/dcpv/wiki#validation-process) is done. All wallet transactions are performed by [DCPV](https://github.com/teneta-io/dcpv/wiki#decentralized-cloud-provider-validator).

The trustless mechanism between Consumer and Provider is realized by the third role - [DCPV](https://github.com/teneta-io/dcpv/wiki#decentralized-cloud-provider-validator). [DCPV](https://github.com/teneta-io/dcpv/wiki#decentralized-cloud-provider-validator) periodically checks the [Healthcheker service](https://github.com/teneta-io/healthchecker/wiki#healthchecker) and compares the benchmark result provided by Healthchecker with defined requirements in the Task. If the benchmark result satisfies the requirements, [DCPV](https://github.com/teneta-io/dcpv/wiki#decentralized-cloud-provider-validator) creates a transaction from the DCC wallet to the DCP wallet for a certain amount of coins (following the Task definition). If the benchmark result does not satisfy the defined requirements in the Task - DCPV creates a penalty for DCP and compensation for the DCC. The mechanism is described in the [DCPV WiKi](https://github.com/teneta-io/dcpv/wiki#decentralized-cloud-provider-validator).
***
## DCP role - to host VMs
DCP also is listening to the endpoint on the host machine and receiving messages from VMs [healthchecker service](https://github.com/teneta-io/healthchecker/wiki#how-healthchecker-acts) with information about their Public Key.
DCP is a manager of the hypervisor on a hosted OS of the computer. DCP starts Virtual Machines on the host but can not manipulate the data inside the VMs. To prevent DCP to hack the benchmark results from the VM, Healthcheker signs the result with a Private Key.
***

[DCP](https://github.com/teneta-io/dcp/wiki/Home/_edit#decentralized-cloud-providers-dcp) also can be a candidate to be a [Decentralized Cloud Provider Validator (DCPV)](https://github.com/teneta-io/dcpv/wiki#decentralized-cloud-provider-validator).

[DCP](https://github.com/teneta-io/dcp/wiki/Home/_edit#decentralized-cloud-providers-dcp) should successfully pass [DCPV Election Mechanism](https://github.com/teneta-io/dcpv/wiki#dcpv-election-mechanism) to become [DCPV](https://github.com/teneta-io/dcpv/wiki#decentralized-cloud-provider-validator).

***

