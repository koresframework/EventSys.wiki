# EventGeneratorOptions

## ENABLE_SUPPRESSION
Enable suppression of all warnings logged by the EventSys class checker (such as Abstract method warnings).

## LAZY_EVENT_GENERATION_MODE
Mode of generation of [@LazyGeneration](https://github.com/ProjectSandstone/EventSys/wiki/LazyGeneration), either *Reflectively* or through *MethodHandle*.

## ENABLE_BRIDGE
Enables generation of bridge methods for generic methods to avoid abstract method errors (Controled by EventSys and not by CodeAPI-BytecodeWriter).

## USE_METHOD_HANDLE_LISTENER (*not recommended*)
Uses MethodHandle in function listeners instead of direct invocation.