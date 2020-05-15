To run the compiled code quickly, Jeed loads it into the current JVM process. Since the submitted code is untrusted, Jeed takes measures to *confine* each task, securing the process and other confined tasks from it. There are three categories of concerns:

1. Confined tasks must not be able to perform privileged operations to manipulate the host machine.
2. Confined tasks must completely stop after reaching the configured timeout.
3. Confined tasks must not be able to ruin the environment for other tasks.

## Java security

TODO!

## Bytecode transformation

The Java `SecurityManager` is an excellent start, preventing untrusted threads/classes from invoking privileged methods, but unfortunately not sufficient to address all concerns.

### Try-catch instrumentation

After the timeout for a confined task expires, we call [`stop`](https://docs.oracle.com/javase/10/docs/api/java/lang/Thread.html#stop()) on all the threads in the thread group. This method is generally advised against and deprecated, but it is the only way to stop a thread without its cooperation. It works by fabricating a `ThreadDeath` error and throwing it in the target thread. There is nothing special about `ThreadDeath` as a throwable: it can be caught by catch blocks and will trigger finally blocks, so the thread is not actually immediately killed. Malicious code can simply ignore the exception and continue running. The security manager is not notified when methods catch exceptions. To gain control over them, we need the cooperation of the thread, so we have to change the bytecode, creating a new sandboxed classloader with a transformed version of every untrusted class. 

The [ASM](https://asm.ow2.io/) framework allows us to examine and manipulate classes element by element. Each visitor receives calls from upstream (the `ClassReader` for the input bytecode, or the previous visitor in the chain) and can intercept or modify aspects of the class before passing the information to the downstream visitor toward the output `ClassWriter`. Our `SandboxingMethodVisitor` is responsible for most of our transformation. Before any of the *labels* that control can be nonlinearly transferred to are visited, our visitor is notified of try-catch blocks with `visitTryCatchBlock`. Each try-catch or try-finally is represented in bytecode as a range of protected instructions, the class of exception to catch, and the *handler* position to jump to if the exception occurs. (Finally blocks are implemented as try-catch blocks without a filter, so they are entered for all exceptions so they can run the finally code before rethrowing the exception. Interestingly, each finally block appears twice in the bytecode, once for successful completion and once for if an exception is thrown.) If the exception filter is broad enough to catch an exception type the task shouldn't be allowed to survive, our visitor records the handler label as in need of rewriting. When such a label is visited with `visitLabel`, the visitor prepares to rewrite it, but does not do so until the following [`visitFrame`](https://asm.ow2.io/javadoc/org/objectweb/asm/MethodVisitor.html#visitFrame-int-int-java.lang.Object:A-int-java.lang.Object:A-). That way, it will be inside the [*stack map entry*](https://stackoverflow.com/a/25110513/2825369) for the catch/finally block where the exception was pushed onto the stack.

Immediately at the beginning of the suspicious catch/finally block, the visitor inserts a call to the `checkException` function of our `RewriteBytecode` object, passing the caught exception. That function checks whether the runtime type of the throwable should be unsurvivable. If so, it rethrows the throwable, unwinding the stack before letting the untrusted class run more code. This function also helps accelerate shutdown by always throwing if the timeout has been exhausted.

### Try-catch filtering

### Finalizer removal