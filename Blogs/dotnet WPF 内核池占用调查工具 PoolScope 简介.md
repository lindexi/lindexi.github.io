---
title: dotnet WPF 内核池占用调查工具 PoolScope 简介
description: 本文介绍我编写的 WPF 工具 PoolScope 这个工具可以实时显示 Windows 内核池里每个标签的占用大小并把字节数换算成 GB 和 MB 等人类友好的格式还可以根据标签自动猜测可能对应的驱动文件
tags: WPF,dotnet
category: 
---

<!-- CreateTime:2026/12/08 07:07:38 -->

<!-- 发布 -->
<!-- 博客 -->

本文内容由人类主导 AI 辅助编写

## 背景

调查一台机器的内存被消耗到哪些地方并不困难，真正难以定位的是内核池里的内存。任务管理器只能看到进程的工作集，内核池占用的内存并不体现在进程列表里。一旦某个驱动在非分页池中不断分配内存，你只会看到可用内存持续下降，却无法从进程列表里找出占用的进程

一个非常常见的现象是这样的：任务管理器里显示物理内存告急，占用已经到 90% 以上，但是把任务管理器进程列表里所有进程占用的内存加起来，却远远对不上这个数字。这时候去性能监视器里看“分页池”和“非分页池”两个计数器，往往能发现非分页池被吃掉了一大块。于是问题变成，这一大块内存到底在谁手上，怎么把它定位到具体的某个驱动

这里稍微科普一下分页池和非分页池。Windows 内核里的池是一片由内核统一管理的内存，任何驱动都可以向里面申请内存，申请的时候需要带一个四字节的标签（Pool Tag），用来标记这块内存是谁要的。池分成两种：

- 分页池（Paged Pool）的内存可以被换出到页面文件里，在物理内存紧张的时候让位出去

- 非分页池（Non-Paged Pool）的内存必须常驻物理内存，因为访问它的代码可能正处在不能触发缺页中断的时机，例如中断处理里。常见于驱动，但驱动在内核态里面跑，任务管理器进程列表是看不到的

所以上面那个“进程加起来对不上、整体占用却很高”的现象，多半就是非分页池里有一大块内存，而这块内存不属于任何一个用户态进程，在任务管理器里自然看不到。要定位它，得换一套按标签看占用的视角

说到按标签看池内存，绕不开的工具是 PoolMon，它现在也仍然能用，只是用起来比较麻烦：它是控制台程序，输出的是原始字节数，几千行数据必须一直盯着看，还要自己把字节数估算成 GB。标签到驱动的对应关系只能靠经验和猜测。我就想要一个能一直放在屏幕角落里、每秒自动刷新、打开就能看到哪个标签在持续增长，并且能告诉我这个标签可能属于哪几个驱动的工具，于是有了这个 WPF 小工具

## 这个工具能做什么

打开之后就是一个可自动刷新的表格，每一行是一个内核池标签，包含当前占用、窗口增量、分配增量和释放增量。其中当前占用会被格式化成人类友好的单位，例如不会让你看到 3 672 827 904 这样的数字，而会直接显示 `3.42 GiB`

只看当前占用，能知道谁最大，但不能知道现在谁在变坏。内核池里的高占用本身往往就已经是问题，哪怕它不是典型的内存泄漏，一个标签长期吃掉几个 GiB 也是要处理的。而且我们的目的从来不只是判断有没有问题，而是定位到具体是哪个标签、哪个驱动在吃内存。要在一堆高占用里挑出正在快速变差的那一个，就得看增量。一个标签占用 3 GiB 可能已经稳定了很久，但如果最近 30 秒增加了 86 MiB、分配次数增加了 232 次、释放次数一次都没变，那基本就可以锁定这个标签了。因此表格里同时给出了三列增量，列名会跟着你选择的窗口变化，例如显示为“窗口增量（近 30 秒）”

顶部工具条提供实时采样开关、采样间隔、标签搜索和池类型筛选，可以只看非分页池或只看分页池。选中某个标签之后，下半部分会显示这个标签在这段时间内的占用曲线，支持 30 秒、5 分钟、30 分钟三个窗口，鼠标移上去还能看到某个具体采样点的字节数

<!-- ![](image/dotnet WPF 内核池占用调查工具 PoolScope 简介/dotnet WPF 内核池占用调查工具 PoolScope 简介0.png) -->
![](https://img2024.cnblogs.com/blog/1080237/202612/1080237-20261209071517552-276716556.png)

表格和曲线之间是用 `GridSplitter` 分隔的，如果觉得表格太小，可以把分割条往下拖

另一个标签页是“候选驱动”。这是这个工具最有价值的地方，因为池标签最疼的地方不是看到某个标签占了 3 GiB，而是这四个字节的标签根本不知道属于哪个驱动。看到 `aicu` 之后，除了上网搜一下，几乎没有别的线索，而一个标签停在高位的时候，人最想知道的就是该去怀疑谁。这个工具做的事情就是拿这四个字节，去系统里所有驱动文件中搜一遍，把可能使用了这个标签的驱动列出来，同时给出驱动服务当前是正在运行还是已停止，以及驱动的完整路径，把“四个字节”变成一个可以继续查的文件名。下图就是猜测 `aicu` 是 `aicusbwifid80.sys` 驱动文件的界面

<!-- ![](image/dotnet WPF 内核池占用调查工具 PoolScope 简介/dotnet WPF 内核池占用调查工具 PoolScope 简介1.png) -->
![](https://img2024.cnblogs.com/blog/1080237/202612/1080237-20261209071518323-188130473.png)

例如在查询某个非分页池标签之后，你可能会看到一行写着某个 USB WiFi 驱动正在运行，那么这个驱动就值得优先怀疑

## 原理 用 NtQuerySystemInformation 读取池标签

工具的核心只有一个 API，就是 `ntdll.dll` 导出的 `NtQuerySystemInformation`。调用它不需要管理员权限，用普通用户身份运行就能拿到全系统的池标签统计，因为这个信息类给出的只是统计数据，不涉及任何进程的私有信息。当然，用管理员身份运行会更顺一些，读取部分驱动文件和查询服务状态时不容易被拒绝

```csharp
[DllImport("ntdll.dll", ExactSpelling = true)]
private static extern int NtQuerySystemInformation(int informationClass, nint buffer, int capacity, out int length);
```

第一个参数是查询类型，不是系统调用号。传入 `22` 表示请求“按池标签汇总的系统内核池统计”，这个类别的名字是 `SystemPoolTagInformation`

```csharp
private const int SystemPoolTagInformation = 22;
```

这就是它比 `GetPerformanceInfo` 好用的地方。`GetPerformanceInfo` 只能告诉你整个系统的非分页池一共用了多少，无法说明这 10 GiB 内存分布在哪些标签上。传入 22 之后，系统会按标签逐个返回当前占用的字节数、累计分配次数、累计释放次数

### 缓冲区不够就扩容

这个 API 的调用约定是，调用方先给一块缓冲区，大小不够时返回一个表示长度不匹配的状态码，同时在 `length` 里告诉你需要多大。返回的是 `NTSTATUS`，不是 Win32 的错误码，所以不能调用 `GetLastError`

```csharp
var status = NtQuerySystemInformation(SystemPoolTagInformation, buffer, capacity, out var length);
if (status is StatusInfoLengthMismatch or StatusBufferTooSmall)
{
    if (length > MaxPoolBuffer || capacity == MaxPoolBuffer)
        throw new InvalidOperationException(...);

    capacity = Math.Min(MaxPoolBuffer, Math.Max(capacity * 2, length));
    continue;
}

if (status < 0)
    throw new InvalidOperationException(...);
```

扩容策略是取“当前容量翻倍”和“系统返回的所需长度”里较大的那个。为什么不能直接用返回长度？因为两次查询之间内核里的池分配可能在变化，按最小需要申请刚好够用的缓冲区，很容易立刻又不够，然后进入反复重试。翻倍可以让它少走几轮

`capacity == MaxPoolBuffer` 这个判断属于过度防御，正常写的时候不用这么写。系统返回的长度是可信的，实际跑起来基本走不到这个分支，我只是顺手加了一道上限，写得比较保守而已

另外注意 `continue` 写在 `try` 里面，`finally` 里的 `Marshal.FreeHGlobal(buffer)` 仍然会执行，每一轮申请的缓冲区都能正常释放，不会因为重试泄漏非托管内存

### 返回的是二进制结构

成功返回之后拿到的不是文本，而是一块带对齐填充的二进制数据。开头四字节是条目数，之后是若干个定长条目，第一个条目的起始偏移要按指针宽度对齐

```csharp
// 首个原生条目在计数之后按指针大小对齐。
var offset = IntPtr.Size;
if (length < offset || length > capacity)
    throw new InvalidDataException(...);

var size = Marshal.SizeOf<NativePoolTag>();
var count = Marshal.ReadInt32(buffer);
```

条目结构用 `StructLayout` 表达字段顺序，字节数用 `nuint` 表示，这样指针宽度不同的机器上都正确，不用为 32 位和 64 位写两套

```csharp
[StructLayout(LayoutKind.Sequential)]
private struct NativePoolTag
{
    internal uint Tag, PagedAllocs, PagedFrees;
    internal nuint PagedBytes;
    internal uint NonPagedAllocs, NonPagedFrees;
    internal nuint NonPagedBytes;
}
```

读标签的时候要注意，标签本质上是四个字节，不能当成字符串去解析。做法是把 `uint` 按内存里的原始字节顺序写回 `Span<byte>`，再用 Latin1 解码。池标签的四个字节都是可打印的 ASCII 字符，Latin1 解码和字节一一对应，不会像 `Encoding.ASCII` 那样遇到非 ASCII 字节就换成问号

```csharp
Span<byte> tagBytes = stackalloc byte[sizeof(uint)];
for (var index = 0; index < count; index++)
{
    var row = Marshal.PtrToStructure<NativePoolTag>(buffer + offset + index * size);
    BitConverter.TryWriteBytes(tagBytes, row.Tag);
    var tag = Encoding.Latin1.GetString(tagBytes);
    AddPoolValue(result, new PoolKey(tag, true), row.PagedBytes, row.PagedAllocs, row.PagedFrees);
    AddPoolValue(result, new PoolKey(tag, false), row.NonPagedBytes, row.NonPagedAllocs, row.NonPagedFrees);
}
```

这样 `61 69 63 75` 就显示成 `aicu`。因为写回 `Span<byte>` 的时候已经按内存原始顺序落了字节，所以无需做字节反转，解码时也不应忽略大小写，池标签是大小写敏感的，`Aicu` 和 `aicu` 是两个不同的标签

一个标签在分页池和非分页池里是两条独立的记录，所以字典的键是 `(Tag, Paged)` 这样的组合。分页池的内存可以被换到磁盘，非分页池的内存必须常驻物理内存，调查物理内存被大量消耗时主要应检查非分页池

## 自动猜测标签对应的驱动

这是整个工具里最像“侦探工作”的部分。池标签只有四个字节，系统不会告诉你它是谁分配的，能拿到的只有这个四字节序列。所以能做的只是猜测，思路是去所有驱动的二进制文件里搜索这四个字节。这也决定了界面上这一列叫“候选驱动”而不是“对应的驱动”，命中只是线索

### 先枚举驱动服务

驱动服务都注册在 `HKLM\SYSTEM\CurrentControlSet\Services` 下面，每一项的 `Type` 字段能区分这是普通服务还是内核驱动，低两位有值的才是驱动相关

```csharp
using var services = Registry.LocalMachine.OpenSubKey(@"SYSTEM\CurrentControlSet\Services", writable: false);
foreach (var name in services.GetSubKeyNames())
{
    using var driver = services.OpenSubKey(name, writable: false);
    if (driver is null || driver.GetValue("Type") is not int type || (type & DriverServiceTypes) == 0)
        continue;

    var image = driver.GetValue("ImagePath") as string;
    var path = ResolveImagePath(string.IsNullOrWhiteSpace(image) ? $@"System32\drivers\{name}.sys" : image, windows);
```

`DriverServiceTypes` 是 `0x3`，同时覆盖内核驱动和文件系统驱动

### 解析 ImagePath

`ImagePath` 不是普通的文件路径，可能长成 `\??\C:\Windows\...`，也可能是 `\SystemRoot\system32\drivers\xxx.sys`，还可能带着引号和环境变量。所以要一步步剥掉这些前缀，最后拼成绝对路径

这里的 Image 不是图片、图像的意思，而是“映像”，指的是驱动被加载到内存里的那个映像文件，也就是磁盘上的 `.sys` 文件本身，所以 `ImagePath` 就是驱动映像文件的路径

```csharp
const string ntPrefix = @"\??\";
const string systemRootPrefix = @"\SystemRoot\";
```

### 分块扫描驱动文件

拿到路径之后，把标签按 Latin1 转成四个字节，然后在文件里查找。这里不能用 `File.ReadAllBytes`，因为驱动的 `.sys` 文件动辄几十 MiB，全部读进内存会带来明显的 GC 压力

```csharp
using var stream = new FileStream(path, FileMode.Open, FileAccess.Read,
    FileShare.ReadWrite | FileShare.Delete, bufferSize: 1, options: FileOptions.SequentialScan);
var overlap = 0;
int read;
while ((read = stream.Read(buffer.AsSpan(overlap))) != 0)
{
    var data = buffer.AsSpan(0, overlap + read);
    if (data.IndexOf(needle) >= 0)
        return true;

    overlap = Math.Min(needle.Length - 1, data.Length);
    data[^overlap..].CopyTo(buffer);
}
```

`FileShare.ReadWrite | FileShare.Delete` 是必须的，驱动文件可能正被系统加载着，用默认的独占方式打开会直接失败

`overlap` 处理的是跨块命中问题。要找的是四个字节，如果一个标签恰好被拆在两次读取的边界上，各自单独看都找不到。所以每次读完把尾部三个字节挪到缓冲区开头，下次从第四个位置开始读入，这样任意四个连续字节一定会完整落在某一次数据里

`bufferSize: 1` 是把 `FileStream` 自带的缓冲关掉，我自己已经在管缓冲区了，再套一层就是白白复制一次数据。`SequentialScan` 则是告诉系统我只会顺序读完，让它放心预读

### 再查一下服务状态

只列出文件名不够，还要知道这个驱动现在是不是正在跑。已安装但已停止的驱动同样可能在之前分配过内存，所以不能简单排除，但状态信息对判断优先级非常有用

```csharp
var ok = EnumServicesStatusExW(manager, processInfo, DriverServiceTypes, allStates,
    buffer, capacity, out _, out var count, ref resume, 0);
var error = ok ? 0 : Marshal.GetLastPInvokeError();
if (error is not (0 or moreData) || count > capacity / size)
{
    Trace.TraceWarning(...);
    break;
}
```

这里的坑在于 `EnumServicesStatusExW` 返回 false 并不一定是失败，缓冲区装不下时会返回 false 并设置 `ERROR_MORE_DATA`，也就是 234，此时缓冲区里其实装满了这一页的数据，需要按 `resume` 继续取下一页。所以判断条件是 `error is not (0 or moreData)`

最后把服务的状态码翻译成中文，`4` 是运行中，`1` 是已停止

```csharp
private static string FormatState(uint state) => state switch
{
    1 => "已停止",
    2 => "正在启动",
    3 => "正在停止",
    4 => "运行中",
    5 => "正在继续",
    6 => "正在暂停",
    7 => "已暂停",
    _ => UnknownState
};
```

## 把字节变成好读的单位

格式化函数是这一整套代码里很不起眼但很影响体验的部分

```csharp
private static string FormatBytes(long bytes) => Math.Abs((double)bytes) switch
{
    >= 1L << 30 => $"{bytes / (double)(1L << 30):N2} GiB",
    >= 1L << 20 => $"{bytes / (double)(1L << 20):N2} MiB",
    >= 1L << 10 => $"{bytes / 1024d:N2} KiB",
    _ => $"{bytes:N0} B"
};
```

几个细节。一是判断量级的时候用 `Math.Abs`，因为窗口增量可能是负数，负的分配量也要落到正确的量级上。二是做除法的时候用原始 `bytes`，不能用绝对值，这样负号才能带出来。三是除的是 1024 而不是 1000，所以单位写 GiB 而不是 GB，避免和磁盘厂商的口径混淆

曲线的 Y 轴用的是一份更宽的版本，除了 GiB 和 MiB 还补充了 TiB、PiB、EiB。内核池能消耗到 TiB 级别的情况虽然极少，但一旦真的出现，纵轴显示成一长串 GiB 就完全没法阅读了。这是免得在一百年之后被嘲讽古代的程序猿以为 GB 就足够了

## 增量是怎么算出来的

表格里每一行的增量都是和窗口起点比较算出来的，不是在两次采样之间直接相减

```csharp
var current = _history[^1];
var cutoff = current.Time - _window;
var baseline = _history.FindLast(sample => sample.Time <= cutoff) ?? _history[0];
```

`FindLast` 找的是窗口起点之前最近的一次采样，如果历史还不够长就退回最早的那次采样。这样做的原因是采样间隔可能被改成 5 秒，也可能因为某次读取慢了造成抖动，拿相邻两个点和拿固定窗口的起点相比，语义完全不同。用户选择“30 秒”的时候，想看的就是这 30 秒里涨了多少

计算差值时有两处需要特别注意

```csharp
var old = baseline.Values.GetValueOrDefault(key);
rows.Add(new(key, value.Bytes, value.Bytes - old.Bytes,
    unchecked(value.Allocs - old.Allocs), unchecked(value.Frees - old.Frees)));
```

`GetValueOrDefault` 是因为有些标签是刚出现的，基线里根本没有这条记录，这时把基线当成全零即可，不能直接索引

`unchecked` 是因为分配和释放次数是 32 位无符号数，长时间运行的机器上可能发生回绕，一旦回绕，相减会得到一个荒唐的负数，包在 `unchecked` 里至少不会抛异常，虽然结果不准但不会让界面崩掉。这也是我只建议看短期窗口的原因

## 界面是怎么搭的

界面没有使用第三方 UI 库，就是普通的 WPF，只是把样式集中写在 `Window.Resources` 里。上下两块区域的高度使用比例分配，让表格和曲线都能随窗口缩放，同时给出最小高度，避免窗口缩小时内容被挤成一个无法使用的小条

```xml
<Grid x:Name="Root" Margin="8">
    <Grid.RowDefinitions>
        <RowDefinition Height="46"/>
        <RowDefinition Height="5*" MinHeight="180"/>
        <RowDefinition Height="6"/>
        <RowDefinition Height="3*" MinHeight="220"/>
    </Grid.RowDefinitions>
```

数据表格里的数字列全部右对齐，并使用等宽字体，这样每一行的字节数按照小数点对齐，纵向扫一眼就能比较大小。如果使用默认比例字体，`1.09 GiB` 和 `998 MiB` 的宽度不一致，看久了会很难受

```xml
<Style x:Key="Number" TargetType="TextBlock">
    <Setter Property="TextAlignment" Value="Right"/>
    <Setter Property="FontFamily" Value="Consolas, Microsoft YaHei UI"/>
</Style>
```

表格行会每秒重建，重建之后用户刚选中的那一行就消失了。因此在刷新时先把选中项的 `Key` 记下来，重建完再按 `Key` 找回来，`Key` 被定义成 `readonly record struct`，可以直接按值比较

```csharp
_refreshing = true;
var selected = (Tags.SelectedItem as PoolRow)?.Key;
Tags.ItemsSource = rows;
Tags.SelectedItem = rows.Find(row => row.Key == selected) ?? rows.FirstOrDefault();
_refreshing = false;
```

这里的 `_refreshing` 用来抑制 `SelectionChanged` 事件，否则赋值选中项的时候会再触发一次详情刷新，相当于多做一遍无用计算

排序也由自己处理。因为每次刷新的 `ItemsSource` 都是新的 `List`，如果交给 WPF 的默认排序，排好的结果下一次刷新就丢了。做法是把列头点击改为标记 `e.Handled = true`，只记录当前排序列和方向，然后在生成行的时候用同样的规则排序

### 趋势图的刻度怎么算

曲线没有使用第三方图表库，直接继承 `FrameworkElement` 在 `OnRender` 里画。这样做的理由很简单，我要画的东西只有网格、一条折线、一个填充区域和一个悬浮标签，引入图表库反而要处理它自己的主题和刷新时机

纵轴刻度要看上去像是人手工挑选的，也就是 1、2、5 这样整齐的台阶，不能出现 `1.37 GiB` 这种刻度

```csharp
var rawStep = Math.Max(1, peak / 4d);
var magnitude = Math.Pow(10, Math.Floor(Math.Log10(rawStep)));
var normalized = rawStep / magnitude;
_capacityStep = magnitude * (normalized <= 1 ? 1 : normalized <= 2 ? 2 : normalized <= 5 ? 5 : 10);
_capacityIntervals = Math.Max(1, (int)Math.Ceiling(peak / _capacityStep));
```

先把峰值分成四份，再取这个数量级的幂，最后把归一化后的值提升到最近的 1、2、5、10。这样 3.42 GiB 的峰值会得到 1 GiB 一档的刻度，纵轴上就是 0、1、2、3、4 GiB，看起来很清爽

纵轴右上角还限制了横轴标签的密度，按照每个时间标签的实际宽度去算能放下几个，放不下就不画，否则时间文字会挤成一团黑块

```csharp
var intervals = (int)Math.Clamp(Math.Floor(plot.Width / (labelWidth + 24)), 1, 6);
```

## 一些工程细节

采样是放在后台线程做的，因为 `NtQuerySystemInformation` 和文件扫描都是阻塞操作，放在 UI 线程上会导致界面卡顿

```csharp
var values = await Task.Run(PoolData.Read);
```

定时器每 1 秒触发一次，如果某次读取因为缓冲区扩容重试花了更长时间，第二次触发就会叠上来，于是用一个标志位挡住重入

```csharp
if (_sampling)    return;
```

历史数据会被裁剪，30 分钟窗口内如果保持 1 秒一个点，那就是 1800 个点，曲线的意义不大还占内存。所以短窗口内保留原始精度，超出部分按 5 秒一个点做降采样，并且从后往前删，避免删元素导致索引错乱

```csharp
var recentCutoff = now.AddSeconds(-35);
for (var i = _history.Count - 2; i >= 2; i--)
{
    if (_history[i].Time > recentCutoff) continue;
    if (_history[i - 1].Time.Ticks / (5 * TimeSpan.TicksPerSecond) == _history[i].Time.Ticks / (5 * TimeSpan.TicksPerSecond)) 
       _history.RemoveAt(i);
}
```

读取过程中任何一处异常都只会让状态栏显示“采样失败：xxx”，定时器继续跑，下一次采样继续尝试。诊断工具本身不应该因为某个注册表项没有权限就整个退出

整个程序没有最外层框架的依赖，项目文件里只有 `UseWPF` 和 `net10.0-windows` 这几项，直接用 `dotnet run` 就能跑起来

整个工具做的事情其实很朴素，就是把 `NtQuerySystemInformation(22)` 返回的二进制数据摊开成一个可以看的表格，配上增量和曲线，让你在一分钟内判断出该怀疑哪个标签，最后拿这个四字节标签去驱动文件里搜一遍，给出几个值得进一步验证的候选驱动。它只能给出线索，不能给出结论，但从“不知道内存去哪了”到“我知道该查哪个驱动”，这一步往往是最耗时间的。本文的全部代码可以在文末获取

本文代码放在 [github](https://github.com/lindexi/lindexi_gd/tree/89e96780540a4f57e1d964047b3efac10fc940cd/App/PoolScope ) 和 [gitee](https://gitee.com/lindexi/lindexi_gd/tree/89e96780540a4f57e1d964047b3efac10fc940cd/App/PoolScope ) 上，可以使用如下命令行拉取代码。我整个代码仓库比较庞大，使用以下命令行可以进行部分拉取，拉取速度比较快

先创建一个空文件夹，接着使用命令行 cd 命令进入此空文件夹，在命令行里面输入以下代码，即可获取到本文的代码

```
git init
git remote add origin https://gitee.com/lindexi/lindexi_gd.git
git pull origin 89e96780540a4f57e1d964047b3efac10fc940cd
```

以上使用的是国内的 gitee 的源，如果 gitee 不能访问，请替换为 github 的源。请在命令行继续输入以下代码，将 gitee 源换成 github 源进行拉取代码。如果依然拉取不到代码，可以发邮件向我要代码

```
git remote remove origin
git remote add origin https://github.com/lindexi/lindexi_gd.git
git pull origin 89e96780540a4f57e1d964047b3efac10fc940cd
```

获取代码之后，进入 App\PoolScope 文件夹，即可获取到源代码

更多技术博客，请参阅 [博客导航](https://blog.lindexi.com/post/%E5%8D%9A%E5%AE%A2%E5%AF%BC%E8%88%AA.html )
