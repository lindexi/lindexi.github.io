---
title: dotnet 使用 SuppressGCTransition 提升本机调用性能原理
description: 本文介绍 dotnet 里的 SuppressGCTransition 特性，讲清它凭什么能降低短小的本机函数的调用开销、什么场合加它才安全，最后一路追到运行时源码里的实现细节
tags: dotnet
category: 
---

<!-- 发布 -->
<!-- 博客 -->

本文内容由人类主导 AI 辅助编写

`SuppressGCTransition` 是 .NET 提供给 P/Invoke 的一个特性，写在本机函数的声明上就行。它做的事情只有一件，就是让线程在进出本机函数时不在协作模式和抢占模式之间来回切换。省掉这两次切换，单次调用会便宜一点点。代价是垃圾回收需要暂停托管执行的时候，不能像普通 P/Invoke 那样直接跳过这段本机栈，只能一直等这次调用返回

## 在方法声明上加一个标记

先看最简单的用法。下面声明的是 Windows 的 GetTickCount 函数，在方法上加一个 `[SuppressGCTransition]` 就可以了

```csharp
static partial class NativeMethods
{
    [DllImport("kernel32.dll")]
    [SuppressGCTransition]
    public static extern uint GetTickCount();
}
```

标记只出现在这一行声明上，调用它的托管代码一行都不用改，`NativeMethods.GetTickCount()` 原来怎么写还是怎么写。区别发生在 JIT 生成调用指令的阶段：本来要插在本机函数前后、负责切换 GC 模式的那两段代码，不会被生成出来

如果通过函数指针调用，标记就要写进签名里

```csharp
delegate* unmanaged[Cdecl, SuppressGCTransition]<uint> getTickCount;
```

`Cdecl` 和 `SuppressGCTransition` 管的是两件不同的事。前者规定参数怎么压栈、栈由谁清理，后者表示这次调用不用做 GC 交接。两者互相替代不了，所以照上面这样一起写在方括号里

从 .NET 7 开始，官方更推荐用源生成器版本的 `LibraryImport` 代替 `DllImport`，标记照样能加在同一个方法上

```csharp
static partial class NativeMethods
{
    [LibraryImport("kernel32.dll")]
    [SuppressGCTransition]
    public static partial uint GetCurrentThreadId();
}
```

`partial` 方法的另一半由源生成器在构建时补齐，运行时不必再临时生成封送代码。dotnet 运行时仓库里的 `GetCurrentThreadId` 就是这么声明的

拿 `GetTickCount` 这类函数来说，它只是读一下内核里的计数器就返回，几条指令的事。托管代码要调到它，得先经过 P/Invoke，而 P/Invoke 的开销跟函数本身干了多少活基本无关：运行时要知道目标入口在哪个库、地址是多少，第一次调用还得把库加载进来；参数和返回值要按两边的约定对齐；线程进出本机函数的时候，还要跟垃圾回收器打一声招呼。这些动作每次调用都要重复一遍，函数越短，它们占总耗时的比例就越高

`SuppressGCTransition` 去掉的正是这一串动作里跟 GC 有关的那一段。能省下多少时间取决于调用频率：在循环里反复调用一个耗时一微秒以内的本机函数，每次省一点，累计起来看得出来；函数本身就要跑很久的，省下的这点开销在总耗时里几乎量不出来。可代价一点没少：只要这个函数卡住不返回，垃圾回收的暂停就跟着一起卡住

## 什么函数可以加这个标记

本文引用的源码来自 https://github.com/dotnet/runtime.git 的 081d220c0a773ffb7c6bea6b48727833576a65ef 提交，对应 v10.0.105 版本。文中路径都相对于仓库根目录，行号按同一份代码标注，方便你切到同一个提交核对

这个标记写下的是一份承诺，运行时按承诺办事。承诺的内容写在特性源码的注释里，`runtime/src/libraries/System.Private.CoreLib/src/System/Runtime/InteropServices/SuppressGCTransitionAttribute.cs` 第 9–20 行和第 28–58 行一共列了五条，两处要合起来看

第一，函数的每条执行路径都要在极短的时间内结束，注释给的尺度是 1 微秒以内。看的是最慢的那条路径，平均值不算数；真超过了 1 微秒，运行时也不会自动帮你把切换加回来

第二，本机函数里不能有会等待的调用。读一个变量、取一次线程 ID、查一次计数，都属于前一类；等 I/O 完成、等另一个线程放锁就不行，因为进去之后什么时候回来不由运行时决定

第三，本机函数不能回调托管代码。从本机进入托管叫反向 P/Invoke，它走的是单独的入口，那个入口对线程状态有要求，省掉切换的调用满足不了。具体代码在后面的源码部分能看到

第四，本机函数不能抛异常。跨这条边界的异常传播要靠正常的交接流程撑着，交接省掉以后就不能再指望它

第五，本机函数不获取锁，也不做其他线程同步。平时总能马上拿到锁，不代表有争用的时候还能马上拿到

这五条有个共同点：都得靠熟悉被调用函数实现的人来判断，托管侧的方法签名提供不了这些信息。`int F()` 可能只是读一块内存，也可能在第一次调用时初始化一堆东西、抢锁，甚至去问系统服务，光看声明完全看不出来。运行时读到的只是开发者写下的承诺，不是它对实现做分析得出的结论

另外几件事容易误会，一并说清楚：这个特性不影响参数转换，该封送的照旧封送；不改变调用约定，`Cdecl` 还是 `Cdecl`；不固定托管对象的地址；也跟 `GC.TryStartNoGCRegion` 没有关系

源码注释还提了两项跟性能无关的影响。调试方面，混合模式调试器不能按普通 P/Invoke 的方式单步进入这个调用，也不能在调用中间设断点，想看内部行为得换用本机调试，直接在本机函数上下断点。加载时机方面，本机库可能在真正执行到这行代码之前就已经被加载，所以「这一行还没跑到」推不出「库还没加载」

五条里只要有一条不成立，就不该加这个标记，性能上的讨论也就没有意义了。判断时先看本机实现的每条路径能不能及时返回，再看这次调用是否频繁到值得优化

## 为什么本机函数要和垃圾回收器打招呼

垃圾回收器要判断一个对象能不能回收，先得知道还有没有人在用它。引用可能放在对象的字段里，也可能压在某个线程的调用栈上，或者待在 CPU 寄存器里。线程停在什么位置，决定了运行时能不能认出栈上和寄存器里的这些引用

能安全认出这些引用的位置叫 GC 安全点。JIT 把 IL 编译成机器指令时，会顺手生成一份表，记录每个安全点上寄存器和栈槽里放的是引用还是普通数值。GC 扫描栈的时候读的就是这份表

本机函数的代码不是 JIT 生成的，它可能由 C 或 C++ 编译出来，也可能来自 Rust，或者由别的工具提前编译好。栈里怎么摆数据由生成它的那套工具决定，运行时手里没有对应的引用表。既然没法扫，运行时就干脆不扫，让执行本机函数的线程进入一个 GC 不用管它的模式

CoreCLR 给每个线程维护一个 GC 状态，取值只有两种。一种是协作模式，线程可能读写托管引用，GC 要等它先走到能安全扫描栈的位置才能继续往下做。另一种是抢占模式，线程不碰托管引用，运行时已经记下它的托管调用栈，GC 直接跳过这段本机栈就行，不必等本机函数返回

「抢占」这个词容易让人联想到操作系统的线程调度，这里说的其实是运行时的约定：同一个系统线程自己从协作模式标成抢占模式，回来再标回协作模式。系统线程始终没换，变的是运行时能对它的栈做出的假设

这部分设计在 `runtime/docs/design/coreclr/botr/threading.md` 第 55–86 行和 `runtime/src/coreclr/vm/threads.h` 第 35–68 行有说明

## 加上标记以后的调用过程

普通 P/Invoke 在进入本机函数之前，会先把线程从协作模式标成抢占模式，同时记下返回位置，告诉 GC 这段栈属于本机调用，扫描时可以直接跳过。本机函数返回以后，再把线程标回协作模式，顺便看一眼有没有 GC 在等它：有就先去等待，没有就接着执行后面的托管代码

这套动作的用意是让 GC 不必等本机函数：线程已经标成抢占模式，GC 该回收就回收，等线程回来再处理它的栈。所以一个卡在磁盘 I/O 上几十毫秒的本机函数，不会让 GC 跟着卡上几十毫秒

加上 `SuppressGCTransition` 以后，进出时的这两次标记都不做了，线程站在本机函数里时仍然算在托管代码这一边。参数照传，返回值照收，本机函数照常执行，省掉的只是前后那两次状态切换。不过协作模式下的线程要定期检查有没有暂停请求，所以 JIT 会在调用附近放一次轻量检查：读一个全局标志，是零就直接过，不是零才走慢路径

这次检查只能覆盖托管代码跑到检查点的那一刻。线程一旦进入本机函数并在里面等着，检查就帮不上忙了，因为检查代码在托管这一边，不在本机函数内部

举个两边对照的场景。线程 A 正在调用本机函数，线程 B 触发了需要暂停托管执行的 GC。走普通 P/Invoke 时，A 已经标成抢占模式，B 可以继续往下走，等 A 返回时再处理。省掉切换以后，A 还留在协作模式里，如果本机函数正在等一把锁或者等一次 I/O，B 就只能等 A 回来。一次本机调用里的等待，就这样变成了整个进程的暂停时间

所以它省下来的是每次调用的固定开销，付出的代价是 GC 暂停的时长跟着本机函数走：函数什么时候返回，暂停就什么时候结束

原理部分讲到这里。接下来的部分从 C# 上的标记开始，一路追到 JIT 生成机器指令的过程，看看这个标记在运行时里到底改了什么。下半部分贴的代码比较多，读起来会比上面枯燥一些

## 从特性到调用标记

先看特性本身

`runtime/src/libraries/System.Private.CoreLib/src/System/Runtime/InteropServices/SuppressGCTransitionAttribute.cs`，第 60–71 行

```csharp
sealed class SuppressGCTransitionAttribute : Attribute
{
    public SuppressGCTransitionAttribute()
    {
    }
}
```

这个类是空的，构造函数什么也不做，运行时也不会去执行它。真正起作用的是编译器写进程序集的那条元数据记录，它记着某个方法应用了这个特性。CoreCLR 在准备这次 P/Invoke 的时候读这条记录，读到以后改变自己的行为，让调用前后不做 GC 模式切换。特性本身只是个记号，改行为的是运行时

读取发生在 CoreCLR 为 P/Invoke 整理调用信息的时候，代码在 `runtime/src/coreclr/vm/dllimport.cpp` 第 2972–2981 行

```cpp
HRESULT hr = pMD->GetCustomAttribute(
    WellKnownAttribute::SuppressGCTransition,
    nullptr,
    nullptr);
return hr == S_OK;
```

`pMD` 是运行时描述这个方法的数据结构，`S_OK` 表示找到了这条记录。结果随后写进 `suppressGCTransition`，交给后面的流程使用。同一段逻辑还处理另一种写法：把 `CallConvSuppressGCTransition` 放进 `[UnmanagedCallConv]` 的 `CallConvs` 里

读特性的顺序上有个细节：这段代码先读独立的 `[SuppressGCTransition]`；如果 P/Invoke 元数据里已经指定了基本调用约定，它可能在读 `[UnmanagedCallConv]` 之前就返回了。所以别指望两个地方都写就一定会合并

读取顺序在 `runtime/src/coreclr/vm/dllimport.cpp` 第 3046–3115 行，基本调用约定和附加标记的分开定义在 `runtime/src/coreclr/vm/callconvbuilder.cpp` 第 49–61 行，两种写法的并列示例在 `runtime/src/tests/Interop/UnmanagedCallConv/PInvokesCS.cs` 第 121–150 行

到了 JIT 这一层，结果变成调用记录上的一位标志。`runtime/src/coreclr/jit/importercalls.cpp`，第 6683–6719 行

```cpp
if (suppressGCTransition)
{
    call->gtCallMoreFlags |= GTF_CALL_M_SUPPRESS_GC_TRANSITION;
}
```

JIT 读入 IL 之后，用内部结构表示每一次调用，这里设置的就是这次调用记录上的一位标志。标志的来源有两条路。一条是调用一个有声明的方法，JIT 把目标方法交给运行时，由运行时去读这个方法上的元数据，普通托管方法走到这条分支时直接跳过。另一条是通过 `delegate* unmanaged[Cdecl, SuppressGCTransition]<…>` 这样的函数指针调用，此时没有静态确定的目标方法，运行时改读调用点签名上的附加标记

第二种情况值得留意。同一个本机地址可以用不同签名调用，抑制与否属于签名，不属于地址。签名解析在 `runtime/src/coreclr/vm/jitinterface.cpp` 第 9837–9853 行，方法和签名两路分发在同一个文件第 9912–9937 行。函数指针的写法示例在 `runtime/src/tests/Interop/SuppressGCTransition/SuppressGCTransitionTest.cs` 第 76–86 行

还有一层要注意：设了这位标志，并不代表这次调用一定会在当前方法里直接生成。JIT 仍要判断签名是否需要参数或返回值转换，以及调用点是否适合直接发出本机调用。源码把能直接生成的这种情况叫 inline P/Invoke，意思不是把 C 函数体复制进 C# 方法，而是让当前方法直接发出一条跨边界的调用，不必先绕到一个单独的包装方法里。相关判断在 `runtime/src/coreclr/jit/importercalls.cpp` 第 6750–6794 行

## 代码生成阶段跳过交接

先看普通调用多做的那部分。CoreCLR 有一条直接生成路径：调用前把线程的 GC 状态写成 `0`，也就是抢占模式；调用后写回 `1`，也就是协作模式，然后插入返回检查。这条路径还会按需要设置或清理用于定位托管调用栈的记录。另一条路径则调用运行时辅助函数来完成同样的工作

这两条路径的代码分别在 `runtime/src/coreclr/jit/lower.cpp` 第 6709–6744 行和第 6759–6817 行。Windows x64 上辅助函数的实际指令在 `runtime/src/coreclr/vm/amd64/PInvokeStubs.asm` 第 148–195 行，从汇编里能看清它先记录调用栈边界，再写两个状态值，最后检查暂停标志

抑制发生在两个条件分支上。调用前，`runtime/src/coreclr/jit/lower.cpp` 第 6887–6902 行

```cpp
bool addPInvokePrologEpilog = !call->IsSuppressGCTransition();
if (addPInvokePrologEpilog)
{
    InsertPInvokeCallProlog(call);
}
```

调用后，同一个文件第 6962–6965 行

```cpp
if (addPInvokePrologEpilog)
{
    InsertPInvokeCallEpilog(call);
}
```

也就是说，并不是运行到调用处再查一次特性、然后决定要不要切换：JIT 在生成指令之前就算出了这个布尔值，两段交接代码根本不会出现在输出里。目标地址仍然要取，本机函数仍然要调，省掉的只是前后那两段

这里有个容易混淆的地方：调用附近会无条件插入 `GT_PINVOKE_PROLOG`，那是给代码生成器的内部标记，用来告诉它后面这段是什么；真正做状态交接的，是上面两个受条件控制的函数

## 参数转换时包装方法仍然保留

托管 `bool` 和某些本机布尔值的表示不一定一样，字符串要换成指针，结构体布局也可能不同。签名需要转换时，CoreCLR 会生成一个 IL stub，也就是用 IL 写成的包装方法，整理参数、调用本机目标、处理返回值、做必要的清理都由它完成

`SuppressGCTransition` 并不删除这些工作，它影响的是包装方法里那条真正跨到本机的调用。抑制要求会从导入方法传进包装方法的生成标记，再写进内部本机调用的签名，这样 JIT 即使只看到一条通过地址调用的 `calli`，也能顺着签名把要求读回来

`runtime/src/coreclr/vm/stubgen.cpp`，第 2454–2459 行

```cpp
if ((flags & ILSTUB_LINKER_FLAG_SUPPRESSGCTRANSITION) != 0)
{
    m_nativeFnSigBuilder.AddCallConvModOpt(GetToken(CoreLibBinder::GetClass(CLASS__CALLCONV_SUPPRESSGCTRANSITION)));
    m_nativeFnSigBuilder.SetCallingConv(IMAGE_CEE_CS_CALLCONV_UNMANAGED);
}
```

`ModOpt` 是挂在签名上的附加类型标记，不改变用户传进来的实参。标记的传递过程在 `runtime/src/coreclr/vm/dllimport.cpp` 第 1389–1433 行和第 1591–1598 行

包装方法的缓存也要区分这个标记，原因很直接：两个导入声明可以参数完全一样，甚至指向同一个本机入口，但其中一个要求省掉切换。如果它们错误地共用同一个包装方法，另一个声明就会拿到错误的 GC 行为。源码把 `m_dwStubFlags` 写进缓存键，比较缓存键时逐字节比较，见 `runtime/src/coreclr/vm/dllimport.cpp` 第 4079–4087 行和 `runtime/src/coreclr/vm/ilstubcache.cpp` 第 626–650 行

`[LibraryImport]` 走的是另一条路：它在构建时生成 C# 导入代码。不需要转换时，可以直接给同一个 `partial` 方法生成 `DllImport` 声明；需要转换时，生成一个托管包装方法，并把抑制特性转交给内部的 `__PInvoke` 声明。这就是为什么特性注释上写的是配合 `DllImport` 使用，而仓库里 `GetCurrentThreadId` 却能把 `[LibraryImport]` 和 `[SuppressGCTransition]` 写在一起

相关代码在 `runtime/src/libraries/System.Runtime.InteropServices/gen/LibraryImportGenerator/LibraryImportGenerator.cs` 第 112–121 行和第 348–379 行，实际用法在 `runtime/src/libraries/Common/src/Interop/Windows/Kernel32/Interop.GetCurrentThreadId.cs` 第 9–14 行

## 省掉交接以后怎么检查 GC 请求

一段托管代码如果在循环里反复调用省掉交接的本机函数，就不能再指望普通 P/Invoke 返回时的那次检查。CoreCLR 的做法是把包含这类调用的基本块记下来。基本块是一小段顺序执行的代码，只有到了分支、返回或抛异常的位置才会改变执行流向

`runtime/src/coreclr/jit/morph.cpp`，第 6415–6422 行

```cpp
if (fgGlobalMorph && call->IsUnmanaged() && call->IsSuppressGCTransition())
{
    compCurBB->SetFlags(BBF_HAS_SUPPRESSGC_CALL | BBF_GC_SAFE_POINT);
    optMethodFlags |= OMF_NEEDS_GCPOLLS;
}
```

这里只是先打标记，具体位置后面再定。开启优化时，JIT 还会重新扫一遍基本块，因为调用可能已经被移动过；如果同一个块里已经有普通本机调用能承担检查，就不一定再加一份。这部分在 `runtime/src/coreclr/jit/flowgraph.cpp` 第 27–58 行和第 89–108 行

实际插入时有两种形式：一是调用一个小辅助函数，二是在生成的机器代码里直接读 `g_TrapReturningThreads`，等于 `0` 就跳过，不为 `0` 才进入慢路径。构造与放置辅助调用在第 179–217 行，拆分基本块在第 289–307 行，比较标志并决定跳过在第 311–346 行。Windows x64 的小辅助函数在 `runtime/src/coreclr/vm/amd64/AsmHelpers.asm` 第 422–429 行，标志为零时立即返回

这个检查只是在每次调用后可能执行一次读内存和跳转，既不是完整的 GC 切换，也不会触发垃圾回收

有一个细节能说明设计意图：确实需要配合暂停时，托管侧的辅助方法最后执行的是一次普通 P/Invoke，而那个被调用的本机函数体是空的。`runtime/src/coreclr/System.Private.CoreLib/src/System/Threading/Thread.CoreCLR.cs` 第 499–514 行调用到 `runtime/src/coreclr/vm/comsynchronizable.cpp` 第 859–863 行

```cpp
extern "C" void QCALLTYPE ThreadNative_PollGC()
{
    // This is an intentional no-op.  The call is made to ensure that the thread goes through a GC transition
    // and is thus marked as a GC safe point, and that the p/invoke rare path will kick in
}
```

正常路径省掉每次都要做的交接，真需要暂停时借一次普通交接来配合。这也从侧面说明了它救不了阻塞的本机函数：配合发生在运行时可控制的代码里，不在那个正在等待的本机函数内部

## 提前解析目标地址和违规回调

还有两个边界情况在源码里写得很清楚

第一个是提前解析。JIT 为直接 P/Invoke 取目标地址时会调用 `TryGetResolvedPInvokeTarget`：目标已经解析过就直接用；还没解析、又要求抑制时，可以当场调用 `ResolveAndSetPInvokeTarget`，不必等到执行这次调用。这条路径会走到本机库的加载和入口查找，所以「提前加载库」不是每次都会发生，但也别以为只有在执行到那一行时才发生

JIT 取地址在 `runtime/src/coreclr/vm/jitinterface.cpp` 第 10055–10082 行，尚未解析时的立即解析在 `runtime/src/coreclr/vm/method.cpp` 第 3259–3302 行，加载库和查找入口在 `runtime/src/coreclr/vm/dllimport.cpp` 第 5508–5528 行

第二个是违规回调。本机函数如果在同一个线程上回调一个标了 `[UnmanagedCallersOnly]` 的托管入口，CoreCLR 的反向入口期望线程不在协作模式，而省掉正向切换正好破坏了这条假设。`runtime/src/coreclr/vm/jithelpers.cpp`，第 2305–2318 行

```cpp
if (thread->PreemptiveGCDisabled())
    ReversePInvokeBadTransition();
```

`runtime/src/coreclr/vm/dllimportcallback.cpp` 第 167–179 行显示，`ReversePInvokeBadTransition()` 报的是运行时致命错误，不是 C# 里能用 `try/catch` 接住的普通异常。这条也解释了为什么一个看起来无害的场景照样违规，比如回调只把参数原样返回

## 其他运行时的实现

其他运行时的路径目的相同，具体动作各不相同，按运行时分别说

- NativeAOT 在发布时提前生成本机代码。编译器类型系统把特性记为 `IsSuppressGcTransition`，作为布尔值交给代码生成器。运行时另有自己的 GC 检查路径，`RhpGcPoll2` 会调用 `RhpWaitForGC2`。见 `runtime/src/coreclr/tools/Common/TypeSystem/Interop/UnmanagedCallingConventions.cs` 第 103–135 行、`runtime/src/coreclr/tools/Common/JitInterface/CorInfoImpl.cs` 第 1643–1656 行、`runtime/src/coreclr/nativeaot/Runtime/thread.cpp` 第 1039–1048 行

- ReadyToRun 提前编译后由 CoreCLR 加载。取本机目标地址时，编译器按抑制标记选择不同的入口地址引用。即时编译那套地址解析细节在这里不能直接套用。见 `runtime/src/coreclr/tools/aot/ILCompiler.ReadyToRun/JitInterface/CorInfoImpl.ReadyToRun.cs` 第 3028–3047 行

- Mono 读到特性后设置 `skip_gc_trans`，传给本机调用包装代码生成器；生成器只在没要求跳过时才准备 GC 状态切换。见 `runtime/src/mono/mono/metadata/marshal.c` 第 3681–3697 行和第 3747–3752 行，以及 `runtime/src/mono/mono/metadata/marshal-lightweight.c` 第 799–826 行

- CoreCLR 解释器根据调用标记决定是否进入抢占模式，但前后的 `InlinedCallFrame.Push()` 和 `Pop()` 仍然存在。省掉模式切换和所有路径都省掉同样的调用记录是两件事。见 `runtime/src/coreclr/vm/interpexec.cpp` 第 1905–1923 行

回头看这个特性，它做的事很小，就是把一次本机调用前后的 GC 模式切换去掉。要不要用，只看一个问题：这个本机函数有没有可能在里面卡住。会卡住的函数，平时跑得再快，加上标记也会让整个进程陪着等；不会卡住的短函数，加上它只是省了一点开销

## 背景

写这篇文章的背景是看了 hez 佬的几篇博客，发现他提到了这个我不认识的特性，在他博客里面只说了一句“进一步我们还可以指定 SuppressGCTransition 来取消做互操作时 GC 上下文的切换来提高性能。当然这是危险的，只有当被调用的函数能够非常快完成时才能使用”，于是我就去深入了解，最后编写了本文

博客如下：

- [.NET 零开销抽象指南 - hez2010 - 博客园](https://www.cnblogs.com/hez2010/p/dotnet-zero-abstraction.html )
- [用 .NET NativeAOT 构建完全 distroless 的静态链接应用 - hez2010 - 博客园](https://www.cnblogs.com/hez2010/p/18813775/dotnet-nativeaot-distroless-statically-linked-app )

## 参考文档

参考文档：

-  [SuppressGCTransition](https://minidump.net/suppressgctransition-b9a8a774edbd/#top )

- [SuppressGCTransitionAttribute Class (System.Runtime.InteropServices) - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.suppressgctransitionattribute?view=net-10.0 )

- [SuppressGCTransition. Deep-dive into the SuppressGCTransition… - by Kevin Gosse - Medium](https://kevingosse.medium.com/suppressgctransition-b9a8a774edbd )

更多技术博客，请参阅 [博客导航](https://blog.lindexi.com/post/%E5%8D%9A%E5%AE%A2%E5%AF%BC%E8%88%AA.html )
