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

### Explaination of initialization macro
#### INITIALIZE_PASS
```
#define INITIALIZE_PASS(passName, arg, name, cfg, analysis)                    \
  static void *initialize##passName##PassOnce(PassRegistry &Registry) {        \
    PassInfo *PI = new PassInfo(                                               \
        name, arg, &passName::ID,                                              \
        PassInfo::NormalCtor_t(callDefaultCtor<passName>), cfg, analysis);     \
    Registry.registerPass(*PI, true);                                          \
    return PI;                                                                 \
  }                                                                            \
  static llvm::once_flag Initialize##passName##PassFlag;                       \
  void llvm::initialize##passName##Pass(PassRegistry &Registry) {              \
    llvm::call_once(Initialize##passName##PassFlag,                            \
                    initialize##passName##PassOnce, std::ref(Registry));       \
  }

```
define one function to create the pass information and insert this passinfo into a map in Registry.  
initialize##passName##Pass actually call a function that will call the above function one time(use
 call_once to make sure it will be called one time.)  
#### INITIALIZE_PASS_BEGIN / INITIALIZE_PASS_DEPENDENCY / INITIALIZE_AG_DEPENDENCY / INITIALIZE_PASS_END
```
#define INITIALIZE_PASS_BEGIN(passName, arg, name, cfg, analysis)              \
  static void *initialize##passName##PassOnce(PassRegistry &Registry) {

#define INITIALIZE_PASS_DEPENDENCY(depName) initialize##depName##Pass(Registry);
#define INITIALIZE_AG_DEPENDENCY(depName)                                      \
  initialize##depName##AnalysisGroup(Registry);

#define INITIALIZE_PASS_END(passName, arg, name, cfg, analysis)                \
  PassInfo *PI = new PassInfo(                                                 \
      name, arg, &passName::ID,                                                \
      PassInfo::NormalCtor_t(callDefaultCtor<passName>), cfg, analysis);       \
  Registry.registerPass(*PI, true);                                            \
  return PI;                                                                   \
  }                                                                            \
  static llvm::once_flag Initialize##passName##PassFlag;                       \
  void llvm::initialize##passName##Pass(PassRegistry &Registry) {              \
    llvm::call_once(Initialize##passName##PassFlag,                            \
                    initialize##passName##PassOnce, std::ref(Registry));       \
  }
```
It defines one function that will call all the initialization function that current pass depands on.
Then insert PassInfo into the registry, at last it use call once to make sure this function only be
executed once.  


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
### declare and define the helper function to create the pass
```
// createIPSCCPPass - This is the public interface to this file.
ModulePass *llvm::createIPSCCPPass() { return new IPSCCPLegacyPass(); }
```

## PassManager
LLVM use passmanger to manage pass, and it requires that each pass is created by new and don't free itself. It includes
PassManager to manage module pass and FunctionPassManager to manage FunctionPasses.
### PassManager
llvm-project\llvm\include\llvm\IR\LegacyPassManager.h  
```
class PassManager : public PassManagerBase {
public:

  PassManager();
  ~PassManager() override;

  void add(Pass *P) override;

  /// run - Execute all of the passes scheduled for execution.  Keep track of
  /// whether any of the passes modifies the module, and if so, return true.
  bool run(Module &M);

private:
  /// PassManagerImpl_New is the actual class. PassManager is just the
  /// wraper to publish simple pass manager interface
  PassManagerImpl *PM;
};

```

