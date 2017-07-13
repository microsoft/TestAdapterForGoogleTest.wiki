Please refer to [Development Knowledge Base](https://github.com/csoltenborn/GoogleTestAdapter/wiki/Development-Knowledge-Base) in [csoltenborn/GoogleTestAdapter ](https://github.com/csoltenborn/GoogleTestAdapter) repo for the baseline description. This page describes only the differences present in this fork.

## Initial setup 

To build the test adapter the following one-time setup steps need to be taken: 
1) Ensure `TestAdapterFlavor.props` is set to the desired value. 
2) In Visual Studio's "Developer Command Prompt" execute `msbuild ResolveTTs.proj`. 
3) Follow additional instructions in `GoogleTestAdapter\DiaResolver\README.md`. 