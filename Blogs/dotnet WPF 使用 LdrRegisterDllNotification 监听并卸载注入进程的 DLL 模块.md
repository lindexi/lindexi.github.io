---
title: dotnet WPF 使用 LdrRegisterDllNotification 监听并卸载注入进程的 DLL 模块
description: 本文将介绍如何在一个 .NET 的 WPF 应用里用 `LdrRegisterDllNotification` 监听当前进程的 DLL 加载通知，并在发现不期望的 DLL 被加载到进程时，把它从进程里卸载出去，从而避免一些注入导致的崩溃问题
tags: WPF,dotnet
category: 
---

<!-- CreateTime:2026/12/30 07:29:25 -->

<!-- 发布 -->
<!-- 博客 -->

本文内容由人类主导 AI 辅助编写

## 背景

在开学季的时候，我经常收到老师反馈，说我所在团队的应用总有崩溃。于是我尝试做了埋点收集，收集了近五百万台设备的信息，发现其中被注入而导致的崩溃占比很高。很多教室的设备、老师办公设备上总有一些奇怪的广告软件，这些软件粗制滥造且喜欢注入。于是我就期望能够后台下发一个黑名单，遇到胆敢注入到我进程的 DLL，要么给提示，要么快速弹出

后面和产品大佬聊了一下，说弹出提示可能不佳，免得存在一些商务的问题，但是把 DLL 给他弹出去就非常好了

本文将给出整个方案，期望大家读完能够有以下收获：一是知道 Windows 上还有 `LdrRegisterDllNotification` 这样一条路可以拿到进程的模块加载通知，二是知道加载器锁里能做什么、不能做什么，三是知道用什么样的方式可以将一些注入的模块给弹出。如果觉得本文太长，也可以让 AI 读一遍，你只要知道有这样的技术，可以把注入到进程里面的 DLL 卸出去，避免被注入软件拖垮就够了

## 为什么需要一个 Native AOT 共享库

先说明整个方案的架构，我把它拆成了两块：一块是使用 WPF 的 .NET 10 桌面应用，它继续走 JIT 模式运行，负责界面、日志和规则；另一块是独立的一个 Native AOT 共享库，它负责注册、接收通知、和推送通知到业务代码

之所以要单独拆一个 AOT 库出来，是因为 `LdrRegisterDllNotification` 的回调是在加载 DLL 的过程中被调用的。Windows 在调用这个回调时，当前线程可能仍持有加载器锁（Loader Lock），这个限制具体有两条：

- 回调内触发 DLL 加载或运行时初始化：回调里如果让某些代码再去加载一个 DLL，或者触发运行时的初始化，而这些动作本身也需要拿到加载器锁，当前线程又已经持有着它，就会自己把自己卡住

- 回调内等待另一条线程：如果回调里等待另一条线程，而那条线程正准备加载 DLL、正在等加载器锁，两边就互相等下去，整个进程的 DLL 加载乃至进程都会被卡住

也就是说，这两条限制的后果都是"就可能卡住整个进程"，而不只是让回调慢一点。因此 Native AOT 解决的问题是：Windows 首次调用回调时，不需要临时 JIT 编译回调方，不会在加载器锁里第一次碰托管运行时；并且 AOT 库做的事情被压缩到极少，只负责注册、缓存、读取和注销当前进程的 DLL 通知

具体到回调内部，它只向预分配的有界队列复制事件类型、模块基址、名称和路径，不等待、不记录日志，也不调用 `SetEvent`。名称和路径必须在回调期间就复制出来，否则等到稍后去读，引用的可能是加载器的临时缓冲区，或者用可能已被复用的基址查询到另一个模块。队列满时丢弃新通知并计数，而不是覆盖未读记录，所有一切目的都是为了服务 `LdrRegisterDllNotification` 这个回调不被拖住

## 原生库的项目和它的导出函数

原生库的 csproj 很短，关键的就是那几行属性

```xml
<PropertyGroup>
  <TargetFramework>net10.0-windows</TargetFramework>
  <PublishAot>true</PublishAot>
  <SelfContained>true</SelfContained>
  <RuntimeIdentifiers>win-x64;win-arm64</RuntimeIdentifiers>
  <NativeLib>Shared</NativeLib>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  <OptimizationPreference>Speed</OptimizationPreference>
</PropertyGroup>
```

这里 `PublishAot` 和 `NativeLib` 是重点。`PublishAot` 表示走 Native AOT 发布，而 Native AOT 既可以发布一个 App 可执行文件，也可以发布一个 Lib 库，`NativeLib` 设置为 `Shared` 就是后者，产出的是一个普通的 `.dll`，可以被任何非 .NET 的程序调用。`OptimizationPreference` 设置为 `Speed` 是为了让代码偏向速度优化，毕竟这段代码的运行时机很敏感

需要说清楚的是，虽然这是一个原生 DLL，但它里面导出的函数最终也是给 C# dotnet 代码调用的，在这里就是给 WPF 应用调用的。之所以要绕一圈做成 AOT 库，只是为了做 AOT 去满足 `LdrRegisterDllNotification` 的限制而已，不是要给别的语言用。明白了这一点之后，两边对接的方式就很自然了：托管侧用 `DllImport` 调用，原生侧用 `[UnmanagedCallersOnly]` 导出

```csharp
[UnmanagedCallersOnly(EntryPoint = "DllNotifications_Start", CallConvs = [typeof(CallConvCdecl)])]
internal static int Start(State** handle)
```

`EntryPoint` 就是导出名，`CallConvs` 指定导出的调用约定是 Cdecl，托管侧对应的 `DllImport` 也要声明 `CallingConvention.Cdecl`，两边对不上会导致调用时寄存器错乱。这里导出的是 `Start`、`Stop`、`TryRead`、`GetDroppedCount` 四个函数，四个函数的返回值统一用 NTSTATUS 或 0/1 表示

唯一一个不带 `EntryPoint` 的 `[UnmanagedCallersOnly]` 是通知回调，它不是给托管代码调的，而是给 ntdll 调的，因此调用约定是 Stdcall

```csharp
[UnmanagedCallersOnly(CallConvs = [typeof(CallConvStdcall)])]
private static void OnNotification(uint reason, NotificationData* data, State* state)
```

在声明 `LdrRegisterDllNotification` 时，回调参数的类型也要对上，即 `delegate* unmanaged[Stdcall]<...>`，这样两边才是同一个约定

## 状态结构和环形缓冲区

原生侧的状态和队列都是一个结构体

```csharp
internal struct State
{
    internal nint Cookie;
    internal volatile int Read;
    internal volatile int Write;
    internal volatile int Dropped;
}
```

`Cookie` 是注册得到的凭据，注销的时候要还回去。`Read`、`Write`、`Dropped` 都加上了 `volatile`，因为这三个字段一条线程写、另一条线程读，不能假定它们能被编译器或 CPU 重排到别的地方去

队列的记录结构定义在 `NativeNotification.cs` 里

```csharp
internal unsafe struct NativeNotification
{
    internal const int PathCapacity = 4096;
    internal const int NameCapacity = 260;

    internal nint Address;
    internal uint Reason;
    internal uint Size;
    internal int PathLength;
    internal int NameLength;
    internal int CompletePath;
    internal fixed char Path[PathCapacity];
    internal fixed char Name[NameCapacity];
}
```

每条记录都是固定大小的，容量为 4096 个字符的单位路径、260 个字符的单位模块名，远超出真实需要的长度。为什么要浪费这些空间？因为回调里不能做内存分配，只能在预分配的缓冲上写，固定大小才能把队列一次性分配出来。`CompletePath` 这个字段是给上层用的，它标记这条记录的路径是否被截断了，如果截断了就说明这条路径不可信，后面的自动释放规则不能拿它去匹配文件

内部存放记录直接用指针偏移，不经过任何集合

```csharp
var slot = (NativeNotification*)(state + 1) + write;
```

`state + 1` 就是 `State` 结构体后面紧跟着的数组首地址。这也就解释了注册时的分配方式

```csharp
var state = (State*)LocalAlloc(ZeroInit, (nuint)(sizeof(State) + sizeof(NativeNotification) * Capacity));
```

`State` 和 256 条记录的队列用一次 `LocalAlloc` 一起分配出来，既不需要第二次分配，也不会在加载器锁里出现内存分配带来的额外风险。`ZeroInit` 让返回的内存全部是 0，那么 `Read`、`Write`、`Dropped` 初始值就是 0，不需要额外初始化

## 注册、注销和读取

注册函数只做三件事：分配、注册、判断结果

```csharp
nint cookie;
var status = LdrRegisterDllNotification(0, &OnNotification, state, &cookie);
if (status < 0)
    LocalFree(state);
else
{
    state->Cookie = cookie;
    *handle = state;
}
return status;
```

`&OnNotification` 把函数指针直接传给 ntdll，第三个参数是传给回调的上下文，也就是这份 `State`。如果注册失败，立即把刚分配的内存释放掉，避免泄漏。返回的 `status` 是 NTSTATUS，用 `< 0` 判断失败，托管侧再根据这个值决定要不要启动失败

注销函数短，但注释比代码更重要

```csharp
// Failed unregistration can leave the callback active; keep its state alive in that case.
var status = LdrUnregisterDllNotification(state->Cookie);
if (status >= 0)
    LocalFree(state);
```

只有注销成功才能释放内存。如果注销失败了，回调仍然可能被 ntdll 调用，这时候把 `State` 和队列放掉，等下次有 DLL 加载时回调就会写到已经释放的内存里。宁可泄漏这块只有几百 KB 的内存，也不能让回调野着跑

读取就是标准的单生产者单消费者环形缓冲区读法

```csharp
var read = state->Read;
if (read == state->Write)
    return 0;

*notification = *((NativeNotification*)(state + 1) + read);
state->Read = (read + 1) & (Capacity - 1);
return 1;
```

`read == write` 表示队列空，返回 0；否则把记录整体拷出去，再把 `Read` 往后移一位。这里用的是 `& (Capacity - 1)` 而不是 `% Capacity`，这就是要求容量必须是 2 的幂的原因，位运算比取模快，而且在这样的低级代码里也更好读

## 通知回调里做了什么

回调的代码不长，但每一句都是在规避加载器锁下的坑。首先是把无关的通知过滤掉

```csharp
if ((reason != Loaded && reason != Unloaded) || data == null || data->DllBase == 0)
    return;
```

只关心加载和卸载两种事件，基址为 0 的记录没有任何用处。尽早返回，让绝大多数无关通知在几纳秒内就结束

接着判断队列是否已经满了

```csharp
var write = state->Write;
var next = (write + 1) & (Capacity - 1);
if (next == state->Read)
{
    state->Dropped++;
    return;
}
```

`next == read` 表示这一格如果写下去就会盖到还没被读走的数据，于是把这个新通知丢掉，只把丢弃计数加一。选择丢新而不是覆盖旧的原因很直接：旧的记录是上层还没来得及处的，被覆盖掉就永远丢了，而上层后面可以通过丢弃计数知道"我漏了通知"，从而在界面上给出提示

然后是写入记录的各个字段，其中长度要截断到缓冲区容量

```csharp
slot->CompletePath = pathLength > 0 && pathLength <= NativeNotification.PathCapacity ? 1 : 0;
slot->PathLength = pathLength > NativeNotification.PathCapacity ? NativeNotification.PathCapacity : pathLength;
slot->NameLength = nameLength > NativeNotification.NameCapacity ? NativeNotification.NameCapacity : nameLength;
for (var i = 0; i < slot->PathLength; i++)
    slot->Path[i] = path->Buffer[i];
for (var i = 0; i < slot->NameLength; i++)
    slot->Name[i] = name->Buffer[i];
```

`path->Length` 的单位是字节，所以要除以 `sizeof(char)` 得到字符数。超长的路径会被截断到容量上限，同时把 `CompletePath` 置为 0，让上层知道这条路径不能用来做文件比对。名字和路径都必须在这时候就复制出来，因为 `data->FullDllName` 这个 `UNICODE_STRING` 的缓冲区归加载器所有，回调返回之后就可能被改写

最后一步才是发布写入位置

```csharp
state->Write = next;
```

读的一方用 `Read == Write` 判断队列是否为空，所以只要 `Write` 还没更新，这条记录就等于还不存在。把所有字段依次写完，再更新 `Write`，读者就能保证拿到的一定是一条完整记录。这也是注释里"publish the index only after the slot is complete"的意思。另外加载器本身会把通知回调串行化，所以这里不需要额外的锁，也无从加锁

托管侧再把记录变成字符串

```csharp
notification = new ModuleNotification(record.Reason == 1, record.Address, record.Size,
    new string(record.Name, 0, record.NameLength), new string(record.Path, 0, record.PathLength), record.CompletePath != 0);
```

这里用 `fixed char` 缓冲区的地址直接构造 `string`，而不是把整个结构体当作字符串封送。`NativeNotification` 里面有 4356 个 `char`，如果交给默认封送处理，每一次读取都会产生大量临时拷贝和封送代码，而通知是可能很密集的。手动按长度构造，既快，也能精确控制只有 `NameLength` 和 `PathLength` 长度的部分有效

## 把 AOT 库接入 WPF 项目

WPF 项目本身不需要做 AOT，只需要引用那个 `.dll`。但它不写了 `ProjectReference`，而是通过一个 targets 文件把原生库的构建过程挂进来

```xml
<ItemGroup>
  <ProjectReference Include="$(NativeNotificationProject)" ReferenceOutputAssembly="false" />
  <Compile Include="$(MSBuildThisFileDirectory)NativeNotification.cs" Link="Interop/NativeNotification.cs" />
  <None Include="$(NativeNotificationPublishDir)DllNotificationNative.dll" Link="DllNotificationNative.dll"
        CopyToOutputDirectory="PreserveNewest" CopyToPublishDirectory="PreserveNewest" ExcludeFromSingleFile="true" />
</ItemGroup>
```

第一行的 `ReferenceOutputAssembly` 设置为 false，是因为这两个项目之间没有托管引用关系，只是为了建立"先构建原生库"的依赖顺序。第二行把 `NativeNotification.cs` 以链接的方式共享进 WPF 项目，这样托管侧和原生侧用的是同一份结构体定义，不会出现两边字段顺序对不上、读出来的路径是乱码这种问题。第三行才是真正把编译产物复制到输出目录和发布目录

`ExcludeFromSingleFile` 这个属性值得单独说，它让原生 DLL 在发布单文件时不被塞进单文件包里，而是平铺在可执行文件旁边。这是必须的，因为 `DllImport` 加载原生 DLL 走的是 Windows 的加载器，加载器只会看磁盘上真实的文件，不会去看单文件包里塞了什么

Maven 一样的属性污染问题也在这里被处理了

```xml
<Target Name="PublishNativeNotifications" BeforeTargets="PrepareForBuild" Condition="'$(DesignTimeBuild)' != 'true'">
  <MSBuild Projects="$(NativeNotificationProject)" Targets="Publish"
           Properties="Configuration=$(Configuration);RuntimeIdentifier=$(RuntimeIdentifier)"
           RemoveProperties="SelfContained;PublishAot;PublishSingleFile;PublishDir;OutDir;OutputPath" />
</Target>
```

外层 WPF 项目将来如果打开了 `PublishSingleFile` 或者 AOT 之类的开关，这些属性会沿着 `MSBuild` 调用一路传进去，把里面那个原生库的发布玩坏。`RemoveProperties` 就是把这些属性从内层任务里摘掉，让原生库始终按自己的 csproj 里的属性独立发布。`BeforeTargets` 选的是 `PrepareForBuild`，并且排除设计时构建，避免在 Visual Studio 里打开解决方案就为了刷一下设计器而编译原生库

## 托管侧的对接和生命周期

`DllMonitor` 是对原生库的托管封装，它的 P/Invoke 声明上都加了同一个属性

```csharp
[DllImport(NativeLibraryName, EntryPoint = "DllNotifications_Start", ExactSpelling = true, CallingConvention = CallingConvention.Cdecl)]
[DefaultDllImportSearchPaths(DllImportSearchPath.ApplicationDirectory)]
private static extern int Start(out nint handle);
```

`DefaultDllImportSearchPaths` 指定只从应用程序目录加载这个原生库。这个属性对于本方案的场景来说尤其重要，因为本方案就是要防止加载不期望的 DLL，如果自己的原生库被当前工作目录或者 PATH 里的同名 DLL 劫持了，那这套防护就是个笑话

启动失败的时候要区分两种错误

```csharp
catch (SystemException ex) when (ex is DllNotFoundException or EntryPointNotFoundException or BadImageFormatException)
{
    instance.Dispose();
    throw;
}
```

`DllNotFoundException`、`EntryPointNotFoundException`、`BadImageFormatException` 这三个异常都属于部署问题，例如忘了复制 DLL，或者进程架构和 DLL 架构不一致。这种事不能当成"注册失败返回 false"来静默处理，而是继续往上层抛，让界面弹一个明确的错误出来。而 `Start` 返回了失败的 NTSTATUS，才当成普通的注册失败

注销则在 `Dispose` 里检查结果

```csharp
var status = Stop();
_ready.Dispose();
if (status < 0)
    throw new InvalidOperationException($"取消注册 DLL 通知失败：NTSTATUS 0x{status:X8}");
```

注销失败要抛异常，而且 `_handle` 只在成功时才清除，这样才不能重复地拿同一个 cookie 去注销。上层在 `OnClosed` 里捕获这个异常并写日志，因为这时候窗口已经在关了，能做的也只有记下来

在 WPF 应用启动时，注册通知的时机要尽可能早

```csharp
if (!DllMonitor.TryStart(out monitor, out var status))
{
    ShowStartupError($"注册 DLL 通知失败：NTSTATUS 0x{status:X8}");
    return;
}

base.OnStartup(e);
MainWindow = new MainWindow(monitor);
MainWindow.Show();
```

在窗口创建之前就把通知注册好，这样在 WPF 自己加载一些组件的时候，也能收到通知。如果注册失败，就直接提示并退出，因为监听不到通知的应用即使跑起来也没有任何防护作用

## 工作线程和界面线程

通知的处理放在一条独立的后台工作线程上，界面只负责显示

```csharp
_worker = new Thread(ProcessNotifications)
{
    IsBackground = true,
    Name = "DLL notification worker"
};
```

界面这边用 `DispatcherTimer` 每隔 75 毫秒去把队列里积攒的结果批量搬到 `ObservableCollection` 里，每次最多搬 256 条

```csharp
for (var i = 0; i < 256 && _display.TryDequeue(out var item); i++)
```

为什么要有这个上限，因为进程启动时可能一口气加载几十上百个 DLL，通知也就跟着刷出来一批。如果来一条就往 `ObservableCollection` 里加一条，`DataGrid` 会跟着刷新几十上百次，界面会卡住，而界面卡住的时候，工作线程还在被通知追着跑，两边的差距只会越来越大。有上限地批量搬，就把界面刷新和通知洪峰解耦开了

工作线程的主体是一个双重循环

```csharp
while (!_closed && _monitor.TryRead(out var notification))
{
    var hasAutoUnloadRule = notification.CompletePath && _rules.Contains(notification.Path);
    if (!hasAutoUnloadRule && IsIgnored(notification.Path))
        continue;

    _log.Write($"{(notification.Loaded ? "加载通知" : "卸载通知")} | 0x{notification.Address:X} | {notification.Name} | {notification.Path}");
    string? result = null;
    if (notification.Loaded && hasAutoUnloadRule && !_closed)
        result = ReleaseModule(notification.Path, notification.Address, "自动释放");

    _display.Enqueue((notification, result));
}
```

内层循环是把队列一次抽干，外层再回去睡一会儿等新通知。`IsIgnored` 用来跳过应用目录、`RuntimeEnvironment.GetRuntimeDirectory()` 得到的运行时目录、以及 WPF 自身所在目录这三个目录的通知，因为它们都是应用自己加载的，既不需要占界面，也不该进日志。但这里有一个顺序上的讲究：判断忽略之前先看有没有自动释放规则，`!hasAutoUnloadRule && IsIgnored(...)` 才是跳过，否则规则优先。这样写是为了避免出现"用户明明加了规则，却因为路径在上面的目录里而被跳过"的情况

最关键的一行是自动释放的调用时机：一旦匹配规则，就在收到通知的这一瞬间直接调用 `ReleaseModule`，不排队也不等下一次刷新。为什么要这么急？因为注入方可能还会注册更多的回调，注入得越多、拖得越久，就越可能在回调里崩掉，只有足够快地把 DLL 弹出去，才能真正避开注入的影响

## 弹出模块是怎么做的

弹出逻辑都在 `ModuleRelease` 里。先看查询部分

```csharp
internal static string CheckLoadState(string path, nint address)
{
    if (GetModuleHandleExW(UnchangedRefCount, path, out var current))
        return current == address ? "仍在原基址" : "已加载，基址不同";

    var error = Marshal.GetLastPInvokeError();
    return error == ErrorModNotFound ? "未加载" : $"查询失败（Win32 {error}）";
}
```

这里用的是 `GetModuleHandleExW` 配合 `UNCHANGED_REFCOUNT`（值为 2）标志。普通的 `GetModuleHandleEx` 会让模块的引用计数加一，加完之后即使把 DLL 卸载了，计数也不为 0，模块其实还留在进程里，那就白做了，所以必须用不增加引用计数的这个标志

返回值也分成三种，不能简单地当成"在/不在"。基址不同说明这个路径虽然被加载了，但已经不是当初通知里的那个模块了，这两者的处理完全不一样

真正释放的是一个循环

```csharp
internal static string Release(string path, nint address)
{
    var completed = 0;
    while (true)
    {
        if (!GetModuleHandleExW(UnchangedRefCount, path, out var current))
        {
            var error = Marshal.GetLastPInvokeError();
            return error == ErrorModNotFound ? $"释放 {completed} 次：未找到模块" :
                $"释放 {completed} 次：查询失败（Win32 {error}）";
        }

        if (current != address)
            return $"释放 {completed} 次：模块基址已变化";

        if (completed == MaxReleaseAttempts)
            return $"已达 {MaxReleaseAttempts} 次上限，仍在原基址";

        // The handle is borrowed; this intentionally decrements references the application may not own.
        var status = LdrUnloadDll(current);
        if (status < 0)
            return $"第 {completed + 1} 次释放失败（NTSTATUS 0x{status:X8}）";

        completed++;
    }
}
```

为什么释放一个 DLL 要写成循环？因为 `LdrUnloadDll` 只是把引用计数减一，而注入方或者它的依赖方完全可能拿着多个引用计数，调用一次并不足以让模块真正退出进程。而一次都没有卸载成功的话，`GetModuleHandleExW` 还能查到同一个基址，循环会继续下去。这里每次循环都重新查一次基址，是为了避免中途模块被换掉：如果基址已经变化，说明中间发生过卸载又加载另一个模块，这时候再对 `current` 调 `LdrUnloadDll`，卸掉的就是别人的模块了

`MaxReleaseAttempts` 设置为 100 是一个安全兜底，防止引用计数永远减不完的时候死循环

这一整段代码最需要警惕的其实是那句注释：拿到的句柄是借用的，`LdrUnloadDll` 有意减去的可能是应用并不拥有的引用。这意味着这套做法本身带有风险，只适合用来做实验，release 之前要确认业务上能不能接受

## 黑名单规则

自动释放规则保存在本机应用数据目录下的一个 json 文件里，内容是完整路径组成的数组。读取时把各种文件异常都接住，因为它们都不该让程序起不来

```csharp
catch (FileNotFoundException) { }
catch (DirectoryNotFoundException) { }
catch (SystemException ex) when (ex is IOException or UnauthorizedAccessException)
{
    _settingsError = $"读取自动释放规则失败：{ex.Message}";
}
catch (JsonException ex)
{
    _settingsError = $"自动释放规则格式无效：{ex.Message}";
}
```

文件不存在就当作没有规则，其它异常则只记录到 `_settingsError`，由状态栏显示出来，其余功能照常。规则的内容是从服务端下发的，服务端下发的文件可能被各种原因写坏，不能让一个坏文件把整个程序的启动搞崩

保存规则用的是先写临时文件再替换的方式

```csharp
var tempPath = _rulesPath + ".tmp";
File.WriteAllText(tempPath, JsonSerializer.Serialize(next));
File.Move(tempPath, _rulesPath, overwrite: true);
```

先把新内容完整写入 `.tmp`，再用 `File.Move` 覆盖目标文件，这样即使在写入过程中进程被结束或者断电，规则文件要么是旧的完整内容，要么是新的完整内容，不会出现写了一半的半个 json。写失败的时候会把复选框的状态回滚

```csharp
catch (SystemException ex) when (ex is IOException or UnauthorizedAccessException)
{
    row.SetAutoUnload(!enabled);
    _settingsError = $"保存自动释放规则失败：{ex.Message}";
}
```

界面上的勾选状态是用户刚点的，如果文件其实没保存成功，界面必须跟着回退，不然就会出现界面显示"已配置"、重启后实际上没有规则的情况。另外规则只对之后的加载生效，已经加载的模块需要点手动释放，状态栏里也写了这一点

## 还没有做对的部分：线程的等待方式

现在的等待方式其实是不够正确的，工作线程用的是 `WaitForWork` 里的超时等待

```csharp
internal void WaitForWork() => _ready.WaitOne(PollIntervalMilliseconds);
```

也就是最多睡 10 毫秒就醒一次，去看有没有新通知。这样虽然能用，但存在两个问题：一是 10 毫秒的轮询延迟，对于上面说的"要足够快"这个目标来说就是平白多出来的延迟；二是它靠轮询而不是靠唤醒，线程空转的时间还不算少

正确的策略应该是独立一条线程，走 Alertable 等待，由内核来唤醒。具体是调用 `SleepEx` 并让 `bAlertable` 传递 true，线程进入可警报状态，另外把这条线程的优先级设置为实时优先级，最后由对应的 `NtAlertThread` 唤起

```csharp
DWORD SleepEx(
  [in] DWORD dwMilliseconds,
  [in] BOOL  bAlertable
);
```

这样线程可以一直睡下去，不消耗 CPU，一旦原生侧有新通知就由内核把它叫醒，延迟从"最多 10 毫秒"变成"内核一次调度"。为什么要追求这么快？前面已经说过了，就是为了足够快才能尽可能避免注入的影响，否则如果被注入方多注册了一些回调，那就可能在回调里面崩溃

## 还有哪些注入是通知覆盖不到的

是否存在绕过了 `LdrRegisterDllNotification` 的注入？有的。点一下界面上的刷新按钮就知道了，刷新是直接取当前进程的模块快照

```csharp
private static Dictionary<nint, ModuleNotification> ReadModuleSnapshot()
{
    using var process = Process.GetCurrentProcess();
    ...
    foreach (ProcessModule module in process.Modules)
```

`Process.Modules` 走的是另一条路径，它会把进程里实际存在的全部模块都列出来。把快照和通知得到的记录放一起对比，就可以看到有很多模块都不在 `LdrRegisterDllNotification` 的通知范围内。这说明光靠通知是不够的，还需要定期拿快照对着看，快照里多出来的那些模块就是通知漏掉的。界面里给这些行单独标了"已加载（快照）"的状态，并且给每一行都提供了可以主动去查"是否仍在原基址"的按钮

还有另一个常见的情况：为什么有些 DLL 是注册到资源管理器（Shell）里面的，还会被我的进程加载进来？试试点一下界面上的 Pick 按钮就知道了，此时会加载打开文件对话框，而对话框会加载大量的 Shell 扩展 DLL 进来，这里也是一个常见的崩溃点。所以 Pick 按钮是故意留在那里的，用来复现这个场景。这类 DLL 的解决办法基本只有两个方向，要么走跨进程调用的方式，把对话框放到另一个进程里显示，要么自己编写文件挑选界面

界面代码里还有一个应对措施值得一提，就是打开文件对话框被放到了独立的 STA 线程上

```csharp
var thread = new Thread(() => { ... }) { IsBackground = true, Name = "File picker" };
thread.SetApartmentState(ApartmentState.STA);
```

这样对话框弹出的那一堆 Shell 扩展 DLL 的加载过程就不会拖住界面，也不会和工作线程抢着写日志。这里捕获的异常也都是 `COMException`、`Win32Exception`、`IOException`、`InvalidOperationException` 这几种，穷举它们是为了不让某个对话框的异常把整个应用结束掉

全部代码放在 [github](https://github.com/lindexi/lindexi_gd/tree/0cb00a6b23b9177b04631c4d357a715f38cf4f61/WPFDemo/DllNotificationDemo) 和 [gitee](https://gitee.com/lindexi/lindexi_gd/tree/0cb00a6b23b9177b04631c4d357a715f38cf4f61/WPFDemo/DllNotificationDemo) 上，可以使用如下命令行拉取代码。我整个代码仓库比较庞大，使用以下命令行可以进行部分拉取，拉取速度比较快

先创建一个空文件夹，接着使用命令行 cd 命令进入此空文件夹，在命令行里面输入以下代码，即可获取到本文的代码

```
git init
git remote add origin https://gitee.com/lindexi/lindexi_gd.git
git pull origin 0cb00a6b23b9177b04631c4d357a715f38cf4f61
```

以上使用的是国内的 gitee 的源，如果 gitee 不能访问，请替换为 github 的源。请在命令行继续输入以下代码，将 gitee 源换成 github 源进行拉取代码。如果依然拉取不到代码，可以发邮件向我要代码

```
git remote remove origin
git remote add origin https://github.com/lindexi/lindexi_gd.git
git pull origin 0cb00a6b23b9177b04631c4d357a715f38cf4f61
```

获取代码之后，进入 WPFDemo/DllNotificationDemo 文件夹，即可获取到源代码

更多技术博客，请参阅 [博客导航](https://blog.lindexi.com/post/%E5%8D%9A%E5%AE%A2%E5%AF%BC%E8%88%AA.html )
