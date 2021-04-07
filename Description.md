OCCAM is a LLVM-based whole-program partial evaluator that aims at
pruning large applications and their dependencies. 

The main idea behind _partial evaluation_ is to take a program `P` and
a subset of inputs `I` (called _deployment context_) and produce a new
_specialized_ program `P'` (called  _residual_ program) such that
`P' = P(I)` where `P'` is typically faster or smaller than the
original program `P`.

OCCAM has the following unique combination of features:

- Specializes an application and libraries by applying inter-modular
  specialization. This allows libraries to be specialized with respect
  to a particular application but still being reusable for other
  similar applications. 

- Deployment context can be partially provided allowing users to
  select the level of specialization.

- Correctness guarantee: original and residual programs are equivalent
  (i.e., they have same execution traces) when the original program is
  executed under the particular deployment context.


OCCAM assumes a _closed-world_ view when reasoning about libraries
meaning that if a library function cannot be called from the
application or the other provided libraries then the function cannot
be called except by other functions defined in the same library code.


The architecture of OCCAM is shown in this picture.

![OCCAM architecture](https://github.com/SRI-CSL/OCCAM/blob/master/OCCAM-arch.jpg)

The user must provide two different kind of inputs:

1. LLVM bitcode for the application and optionally, a set of bitcode
   files for all libraries to be specialized. We strongly recommend to
   use [gllvm](https://github.com/SRI-CSL/gllvm) to easily generate
   bitcode from existing projects without modifying existing
   makefiles.

2. The deployment context of the application. This includes:
   configuration files, input parameters (`argv` variable),
   environment variables, information about the particular
   architecture, etc. All this information is provided via a JSON file
   called the *Manifest*.

The output of OCCAM is the set of specialized LLVM modules for both
the application and the set of libraries.


OCCAM implements the following high-level algorithm described in
this
[paper](http://www.csl.sri.com/users/gehani/papers/SAC-2015.Winnow.pdf):


```
1. perform configuration priming on the LLVM module that contains main
2. compute interfaces for each LLVM module
3. seal (internalize) functions based on interfaces
4. while change on any LLVM module
5.    intra-module specialization of each LLVM module
6.    inter-module specialization 
7.    update interfaces of each LLVM module and sealing more functions
8. return specialized LLVM modules
```

We now describe each step in more detail.

## Configuration Priming ##

The goal is to transfer the deployment context information from the
Manifest file into the actual bitcode so that the rest of the partial
evaluation process can benefit from it. For instance, if the values of
some input parameters are provided in the Manifest, OCCAM first
transforms the `main` function so that known `argv` values are stored
in special global variables and then the code is modified accordingly
to access to those special variables instead of the original `argv`
variable.

OCCAM relies on the insight that most applications consist of two
parts: one that processes the deployment context and populates
internal program datastructures and decision variables and the rest
that performs the actual computation. For instance, the following is a
common pattern:

```
void parse_input(int argc,  char *argv[],  struct Config *config){
        while ((int c = getopt(argc, argv, "pd")) != -1){
                switch (c){
                     case'p’: 
                             config->enable_plugins = false; 
                             break;
                     case'd’: 
                             config->enable_debug = false; 
                             break;
                 }
	   }
}

int main(int argc, char**argv) {
  struct Config *config = ...;
  parse_input(argc, argv, config);
  ...
  // main code using config
  //
  // 
}
```

OCCAM relies heavily
on
[Abstract Interpretation](https://en.wikipedia.org/wiki/Abstract_interpretation)-based
static analysis techniques for optimizing and specializing
programs. Unfortunately, these techniques struggle with code that
processes inputs (see `parse_input` above) since it typically consists
of complex loops for which precise, non-disjunctive loop invariants do
not exist and requires complex string reasoning among other
challenges. The solution adopted in OCCAM to mitigate these problems
is to combine static analysis with dynamic analysis while keeping its
soundness guarantees.

OCCAM relies on a modified version of the LLVM
interpreter [`lli`](https://llvm.org/docs/CommandGuide/lli.html) to
execute the program while the execution is fully deterministic.  Since
the deployment context can be _partially_ provided, the program
execution will eventually get stuck because some memory data is
unknown (that is, it can only be known at runtime once the specialized
application runs). Even with that, OCCAM can often execute hundreds of
LLVM instructions before the execution gets stuck. Once the execution
is stopped, OCCAM transfers the known memory contents from the partial
execution to the LLVM bitcode whenever it is sound to do so.

In general, this process can be seen as starting the static analysis
of the application with much stronger preconditions obtained from the
dynamic analysis of the inputs processing part (`parse_input` in our
example).


## Generation of Interfaces and Sealing ##

OCCAM records, among other information, for each LLVM module all the
entry points (functions that can be called from other modules) as well
as all references to external symbols and external calls. This
information is stored in the _module interface_. Then, the module
interfaces are shared between all modules so that OCCAM can soundly
infer which functions are internal. A function defined in module `M`
is _internal_ if it can only be called from other functions in `M`.
Then, the sealing part consists of marking a function as internal so
that the optimization phase can remove the function if it is not used
inside its module. Note that this is correct because of our
closed-world assumption.

OCCAM relies on [sea-dsa](https://github.com/seahorn/sea-dsa) to
compute precise call graphs for each module. sea-dsa is a context-,
field-sensitive pointer analysis for LLVM bitcode. sea-dsa infers
statically all possible callees of each indirect call. This is key to
generate more precise module interfaces.


## Intra-module Specialization ##

This component performs partial evaluation of each module
separately. It consists of two main parts:

- Optimization: simplify and remove dead code. This step relies
  heavily on LLVM transformations and the abstract
  interpreter [clam](https://github.com/seahorn/crab-llvm).

- Specialization: replace functions with specialized versions if
  constant values are known for parameters. This step can create new
  optimization opportunities but it is applied selectively to avoid
  code bloat. OCCAM provides several _specialization policies_ that
  can be chosen by the user.

## Inter-module Specialization ##

This step is similar to the intra-module specialization step but
across modules. 
