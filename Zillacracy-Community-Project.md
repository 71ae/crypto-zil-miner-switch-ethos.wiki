# Project Description

[Zillacracy Community Project](https://zillacracy.com/portfolio-item/mining-software-for-ethos/)

## Mining Switcher for ethOS

ethOS is a Linux Distribution adjusted specifically for mining.

In order to utilize the existing infrastructure based on ethOS we want to provide Zilliqa mining support on ethOS as well. As Zilliqa only requires a short PoW period every 1-2 hours the idea is to develop a Mining Switcher for ethOS that switches to Zilliqa mining via a Pool when the specific PoW block is to be mined (every 100 blocks), and switches back to mining the primary coin once PoW on the ZIL blockchain is finished.

Additional motivation behind this is to spread the word of Zilliqa in the ethOS community and show the Zilliqa community that even miners with low-budget equipment (e.g. only two GPUs) can participate on Zilliqa mining via Pool.

# Definition of Done

## Artifacts

- Implementation publicly available (e.g. on GitHub) under OSI compliant license
- Documentation (if not too excessive this can be plain README.md format)
    - Install Guide
    - Configuration Guide
    - Uninstall Guide
- How-to-Video explaining how to use Mining Switcher with ethOS from scratch. It is only assumed that a clean installation of ethOS is already available. The video should contain information about:
    - Motivation
    - Explanation about how Zilliqa Miner is supposed to work with Pool
    - Installing Mining Switcher
    - Configuring Mining Switcher for use with some example Pool
    - Show successful mining (log output, received ZIL on viewblock, etc.)

## Acceptance Criteria

### A01 - English Language

Implementation comments as well as documentation needs to be provided in English language.

### A02 - All Artifacts provided

All the artifacts that are mentioned above have been provided.

### A03 - Install Zilliqa miner

Given ethOS is running in its latest version (v1.3.3 as of this writing)
And Zilliqa miner is not installed yet
When Zilliqa miner is installed by following the Install Guide
Then all files necessary for running Zilliqa miner are installed

### A04 - Configure Zilliqa miner

Given Zilliqa miner has been installed successfully
When ethOS configuration is updated according to the Configuration Guide
Then Zilliqa miner is expected to begin mining with the next PoW phase.

### A05 - Uninstall Zilliqa miner

Given Zilliqa miner has been installed and/or configured successfully
When Zilliqa miner is uninstalled by following the Uninstall Guide
Then installed Zilliqa miner files and added ethOS configuration should be removed and system state should look like before Zilliqa miner has been installed.

### A06 - Switch miner to Zilliqa miner

Given a primary miner is running
When the Zilliqa PoW phase is approaching
Then the current running primary miner should be paused/exited
And the Zilliqa miner should be started.

### A07 - Switch miner back to primary miner

Given the Zilliqa miner is running
When the Zilliqa PoW phase has ended
Then the Zilliqa miner should be paused/exited
And the primary minser should be started.

### A08 - Zilliqa miner should be able to run without primary miner

Given the Zilliqa miner has been installed and configured successfully
When there is not other primary miner configured
Then Zilliqa miner should be still able to run during PoW phases.

### A09 - Show Zilliqa miner in ethOS Statistic UI

Given Zilliqa miner is running
When user opens ethOS Statistic UI
Then Zilliqa miner should show up with the usual KPIs, e.g. how many GPUs are in use.

### A10 - Stability

Given Zilliqa miner is installed and configured correctly to mine
When running primary miner in tandem with Zilliqa miner for 5000 blocks on Zilliqa blockchain

Then Zilliqa miner should have participated in 98% of PoW phases.