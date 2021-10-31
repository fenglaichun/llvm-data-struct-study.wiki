## Create the Pass
###  define the pass class
llvm-project\llvm\lib\Transforms\IPO\SCCP.cpp  
```
class IPSCCPLegacyPass : public ModulePass {
public:
  // register the pass
  // *PassRegistry::getPassRegistry() return the global variable.
  IPSCCPLegacyPass() : ModulePass(ID) {
    initializeIPSCCPLegacyPassPass(*PassRegistry::getPassRegistry());
  }
  bool runOnModule(Module &M) override {
    // Get the Analysis Result from the analysis pass. 
    DominatorTree &DT =
          this->getAnalysis<DominatorTreeWrapperPass>(F).getDomTree(); 
  }
// set which analysis pass it will use
  void getAnalysisUsage(AnalysisUsage &AU) const override {
    AU.addRequired<AssumptionCacheTracker>();
    AU.addRequired<DominatorTreeWrapperPass>();
    AU.addRequired<TargetLibraryInfoWrapperPass>();
  }
  
}

// create the initialized function
INITIALIZE_PASS_BEGIN(IPSCCPLegacyPass, "ipsccp",
                      "Interprocedural Sparse Conditional Constant Propagation",
                      false, false)
INITIALIZE_PASS_DEPENDENCY(AssumptionCacheTracker)
INITIALIZE_PASS_DEPENDENCY(DominatorTreeWrapperPass)
INITIALIZE_PASS_DEPENDENCY(TargetLibraryInfoWrapperPass)
INITIALIZE_PASS_END(IPSCCPLegacyPass, "ipsccp",
                    "Interprocedural Sparse Conditional Constant Propagation",
                    false, false)
This macro will be expanded into the function call, such as:
INITIALIZE_PASS_END will create 
initializeIPSCCPLegacyPassPass(PassRegistry &Registry)
```
### decalare the initialized function.  
llvm-project\llvm\include\llvm\InitializePasses.h  
because the definition place of initializeIPSCCPLegacyPassPass is after the use place, so llvm
will declare the function as follows:  
```
namespace llvm {
  xxx;
  void initializeIPSCCPLegacyPassPass(PassRegistry&);
  xxx;
}
```
2. class 